# Backups programables (Mono / Multi) — contexto base

> **Delta vigente 2026-10-22:** consultar [SPEC-001-13-update — Backups Windows y RDS](../../../05-open-spec/updates/001-Generalidades/SPEC-001-13-update-backups-windows-rds.md). Ese delta prevalece sobre la matriz histórica de este documento: `BACKUP_DATABASE` es único, MONO/MULTI y Windows/RDS son ejes independientes, y RDS sobreescribe siempre.

| Campo | Valor |
|-------|--------|
| **Ámbito** | PaqSuite — proceso programable sobre **Tareas Programables** (ya desarrollado) |
| **Tipo** | Contexto base / contrato funcional-técnico |
| **Estado** | Borrador normativo (delta alcance empresas + prioridad Mono: 2026-09-10) |
| **Fecha** | 2026-07-12 · **delta** 2026-09-10 |
| **Dependencia** | Motor GEN-13 (`paqsuite/laravel-core` Tasks) |
| **Prioridad** | **MONO primero**; MULTI diferido (p. ej. TANGO ya tiene backup de producto) |

---

## 1. Objetivo

Definir el contrato de un **proceso programable de backup de base de datos** enchufado al motor GEN-13, contemplando dos perfiles de despliegue:

| Modo | Dónde vive la BD | Mecanismo de backup |
|------|------------------|---------------------|
| **a) Mono** | Microsoft SQL Server en **AWS RDS** | `msdb.dbo.rds_backup_database` → archivo `.bak` en **S3** |
| **b) Multi** | SQL Server en infraestructura **del cliente** | Backup tradicional (`BACKUP DATABASE … TO DISK`) |

El proceso debe ser **predecible, trazable y parametrizable** (días, hora, política de sobrescritura), alineado al playbook de tareas programadas.

### 1.1 Alcance por empresa (norma 2026-09-10)

| Perfil | Qué se respalda | Selección |
|--------|-----------------|-----------|
| **MONO** | Solo la **empresa vigente** (BD/tenant de la corrida) | Sin picker (N = 1) |
| **MULTI** | A partir del **diccionario** | Ofrecer (a) empresa vigente **y** (b) **selección** de empresas de **`PQ_EMPRESA`** |

En MULTI, cada empresa elegida debe dejar traza de ejecución propia (`worksByCompany`).

### 1.2 Prioridad de entrega

| Perfil | Prioridad | Motivo |
|--------|-----------|--------|
| **MONO** | **Must / primero** | Caso a cerrar en Framework (RDS→S3). |
| **MULTI** | **Should / diferido** | El Multi productivo actual (TANGO) **ya tiene** backup de producto; no bloquear GEN por paridad Multi. |

---

## 2. Premisas

1. El motor **GEN-13** vive en Framework; este documento define el **handler de backup** de plataforma (`TaskProcessInterface`).
2. En **MONO**, la base a respaldar es la de la **empresa vigente**; no hardcodear el nombre salvo override opcional.
3. En **MULTI**, el alcance de empresas sigue §1.1 (vigente y/o selección desde `PQ_EMPRESA`).
4. Toda ejecución deja **traza** en el log de la tarea (inicio, destino, resultado, mensaje nativo si falla).
5. Agenda (días + hora) o disparo manual; mismas validaciones salvo flags de forzado documentados.

---

## 3. Parámetros del proceso (comunes Mono y Multi)

Configurables en la definición de la tarea programable (payload / parámetros del proceso). Nombres sugeridos en camelCase:

| Parámetro | Tipo | Obligatorio | Descripción |
|-----------|------|-------------|-------------|
| `modoBackup` | enum `mono` \| `multi` | Sí | Selecciona el mecanismo según el tipo de instalación. Puede inferirse del perfil de producto/tenant si el runtime ya conoce Mono vs Multi. |
| `diasSemana` | lista de días | Sí | Días en que la agenda debe disparar el backup. Valores canónicos: `lunes`, `martes`, `miercoles`, `jueves`, `viernes`, `sabado`, `domingo` (sin tilde en clave técnica; UI puede mostrar tildes). |
| `horaEjecucion` | hora `HH:mm` (zona del servidor de tareas) | Sí | Hora de disparo diario en los días habilitados. |
| `sobreescribe` | boolean | Sí | Política ante archivo/backup ya existente (ver §5). Default sugerido: `true` en Mono (alineado a `@overwrite_s3_backup_file = 1`); configurable en ambos modos. |
| `nombreBaseDatos` | string | No | Override opcional. Si ausente → usar la BD de la conexión activa (`DB_DATABASE` / contexto tenant). |
| `rutaDestinoMulti` | string | Condicional | Solo **Multi**: carpeta o path completo destino del `.bak` en el servidor SQL del cliente. |
| `prefijoArchivo` | string | No | Prefijo opcional del nombre de archivo. Default: nombre de la base. |
| `arnBucketS3` | string | Condicional | Solo **Mono**: ARN base del bucket (default de producto: `arn:aws:s3:::sql-amazon-basico/backups/`). |
| `companyIds` (o equiv.) | lista | Condicional **Multi** | Subconjunto de empresas desde `PQ_EMPRESA`. Si ausente / modo “vigente”: solo empresa vigente. No aplica en Mono. |

### 3.1 Resolución de tokens en el nombre de archivo

| Token | Origen | Ejemplo |
|-------|--------|---------|
| `{baseDatos}` | `nombreBaseDatos` o BD activa | `Ankas_del_sur` |
| `{diaSemana}` | Día calendario de la ejecución (texto canónico) | `sabado` |
| `{horaEjecucion}` | Hora real de inicio de la ejecución, formato compacto sugerido `HHmm` o el valor configurado `HH:mm` normalizado a `HHmm` | `0200` |

**Nombre de archivo sugerido:** `{baseDatos}{diaSemana}{horaEjecucion}.bak`  
Ejemplo: `Ankas_del_sursabado0200.bak`

> Nota: si se prefiere legibilidad, una variante permitida es `{baseDatos}_{diaSemana}_{horaEjecucion}.bak`; debe documentarse en la TR del producto cuál se adopta. Este contexto base usa el patrón **sin separadores** indicado para Mono/S3.

---

## 4. Modo a) Mono — AWS RDS → S3

### 4.1 Contexto

Las instalaciones **Mono** usan SQL Server en **Amazon RDS**. El backup nativo a disco del host **no** aplica; el mecanismo oficial es el procedimiento almacenado de RDS hacia S3.

**Alcance:** únicamente la **empresa vigente** (§1.1). No hay selección multi-empresa.

### 4.2 Comando

```sql
EXEC msdb.dbo.rds_backup_database
  @source_db_name = '{baseDatos}',
  @s3_arn_to_backup_to =
    'arn:aws:s3:::sql-amazon-basico/backups/{baseDatos}{diaSemana}{horaEjecucion}.bak',
  @overwrite_s3_backup_file = {0|1};
```

- `@overwrite_s3_backup_file = 1` cuando `sobreescribe = true`.
- `@overwrite_s3_backup_file = 0` cuando `sobreescribe = false`.

El ARN completo se arma con `arnBucketS3` + nombre de archivo (§3.1). El ejemplo de bucket por defecto es el de producto; cada entorno puede parametrizarlo.

### 4.3 Conflictos (archivo ya existente en S3)

| `sobreescribe` | Comportamiento esperado |
|----------------|-------------------------|
| `true` | Se permite sobrescribir el objeto S3 (`@overwrite_s3_backup_file = 1`). No tratar la existencia previa como error. |
| `false` | **Antes** de lanzar el backup (o ante el error de RDS por archivo existente): detectar conflicto, **no** sobrescribir, marcar la ejecución como **fallida** o **omitida con error de negocio**, y registrar mensaje claro: backup ya existe en el ARN destino. |

Si el runtime no puede consultar S3 de forma previa, se acepta como estrategia mínima: ejecutar con `@overwrite_s3_backup_file = 0` y mapear el error de RDS de “file already exists” / equivalente a resultado de conflicto controlado.

### 4.4 Finalización y errores (Mono)

RDS inicia un **task asíncrono**. El proceso programable **no** debe dar por exitosa la ejecución solo por haber llamado a `rds_backup_database`.

Obligatorio:

1. Obtener el identificador / fila de tarea de backup que expone RDS (p. ej. consulta a `msdb.dbo.rds_task_status` u API documentada vigente).
2. **Esperar** (polling con timeout configurable) hasta estado terminal: éxito o error.
3. Si éxito → `TaskResult` exitoso + log con ARN destino y duración.
4. Si error o timeout → `TaskResult` fallido + **mensaje de error** completo (texto RDS / SQL) en el log de la tarea programable.

Parámetros operativos sugeridos (opcionales en v1):

| Parámetro | Default sugerido | Uso |
|-----------|------------------|-----|
| `timeoutMinutos` | `120` | Máximo de espera del task RDS |
| `intervaloPollingSegundos` | `30` | Frecuencia de consulta de estado |

---

## 5. Modo b) Multi — SQL del cliente (backup tradicional)

### 5.1 Contexto

En **Multi**, la base reside en el SQL Server del cliente (on-prem o cloud propia). El backup es el comando T-SQL estándar a disco (o ruta UNC permitida por el servicio SQL).

**Alcance (§1.1):** ofrecer backup de la **empresa vigente** y, además, **selección** de empresas desde **`PQ_EMPRESA`** (diccionario). Entrega **diferida** respecto de Mono (§1.2): hosts Multi como TANGO ya operan con backup de producto.

### 5.2 Comando (referencia)

```sql
BACKUP DATABASE [{baseDatos}]
TO DISK = N'{rutaDestinoCompleta}'
WITH
  {INIT | NOINIT},
  NAME = N'PaqSuite backup {baseDatos} {diaSemana} {horaEjecucion}',
  STATS = 10;
```

| `sobreescribe` | Cláusula | Efecto |
|----------------|----------|--------|
| `true` | `INIT` | Sobrescribe el set de backup en el archivo destino (o crea uno nuevo). |
| `false` | `NOINIT` | Agrega un backup al archivo existente; si la política de producto es “un archivo por slot día+hora” y el archivo ya existe, preferir **fallar por conflicto** en lugar de apilar (ver §5.3). |

`rutaDestinoCompleta` = `rutaDestinoMulti` (carpeta) + nombre de archivo §3.1, o path absoluto si el parámetro ya incluye el archivo.

### 5.3 Conflictos (archivo ya existente en disco)

| `sobreescribe` | Comportamiento esperado |
|----------------|-------------------------|
| `true` | Permitir sobrescritura (`INIT` / reemplazo del `.bak` del slot). |
| `false` | Si el archivo destino **ya existe**, no ejecutar `BACKUP`; registrar error de conflicto y fallar la tarea. Si el producto opta por `NOINIT` (agregar), documentarlo explícitamente en la TR; el default de este contexto base para “no sobrescribe” en Multi es **rechazar si existe** (más seguro y alineado a Mono). |

### 5.4 Finalización y errores (Multi)

1. Ejecutar `BACKUP DATABASE` de forma síncrona en la conexión (o job SQL si la TR lo define; en ese caso igual hay que esperar resultado).
2. Éxito SQL → resultado exitoso + path del `.bak` en el log.
3. Error SQL → capturar número, severidad y mensaje; persistir en log de la tarea; marcar ejecución fallida.
4. Validación previa recomendada: existencia de carpeta destino, permisos del servicio SQL, espacio en disco (si es trivial obtenerlo; si no, al menos capturar el error nativo).

---

## 6. Agenda: días y hora

La **programación** (cuándo corre) la resuelve el motor de **Tareas Programables** ya existente:

1. La definición de la tarea incluye `diasSemana` + `horaEjecucion`.
2. El scheduler solo dispara el proceso en esos días a esa hora (zona horaria del servidor de tareas; documentar TZ en TR/deploy).
3. El proceso, al iniciar, **revalida** que el día actual esté en `diasSemana` (defensa ante disparo manual fuera de agenda o reloj desfasado). Si es disparo manual forzado, puede omitirse esta revalidación con flag `forzarEjecucion = true` (opcional).

El token `{diaSemana}` / `{horaEjecucion}` del **nombre de archivo** se toma del **momento real de ejecución**, no solo de la configuración (así un disparo manual a otra hora no pisa el slot semanal equivocado, salvo que `sobreescribe` lo permita sobre el mismo path).

---

## 7. Flujo resumido

```text
[Scheduler Tareas Programables]
        │
        ▼
 Validar parámetros (modo, días, hora, sobreescribe, rutas/ARN)
        │
        ▼
 Resolver {baseDatos}, {diaSemana}, {horaEjecucion}, path/ARN destino
        │
        ├── modo = mono ──► ¿conflicto S3 y !sobreescribe? ──sí──► FAIL log
        │                         │ no
        │                         ▼
        │                  rds_backup_database
        │                         │
        │                         ▼
        │                  Polling rds_task_status hasta OK/ERROR/timeout
        │                         │
        │                         ▼
        │                  TaskResult + log
        │
        └── modo = multi ─► ¿conflicto disco y !sobreescribe? ──sí──► FAIL log
                                  │ no
                                  ▼
                           BACKUP DATABASE TO DISK
                                  │
                                  ▼
                           TaskResult + log
```

---

## 8. Resultados y logging (contrato mínimo)

Cada ejecución debe registrar al menos:

| Evento | Contenido |
|--------|-----------|
| Inicio | `modoBackup`, BD, destino (ARN o path), `sobreescribe`, día/hora |
| Conflicto | Destino existente + política aplicada |
| Éxito | Destino final, duración, id de task RDS si aplica |
| Error | Mensaje completo del motor (SQL/RDS), código si existe, etapa (validación / backup / polling) |

Estados alineados al motor de tareas: `EXITOSA` | `FALLIDA` | (opcional) `OMITIDA` solo si el producto define omisión explícita (p. ej. día no habilitado en disparo automático).

---

## 9. Seguridad y operación

- No exponer secretos AWS en logs (usar rol/instancia RDS ya configurada; el proceso no embebe keys).
- En Multi, la cuenta de servicio SQL debe tener permiso `BACKUP DATABASE` y escritura en `rutaDestinoMulti`.
- Retención: este proceso **no** implementa borrado de backups viejos; la retención en S3 o en disco del cliente es política de infraestructura (lifecycle S3 / jobs de limpieza aparte).
- Idempotencia del slot día+hora: con `sobreescribe = true`, reejecutar el mismo slot reemplaza el artefacto; con `false`, la segunda corrida falla por conflicto (comportamiento deseable para evitar pisar sin intención).

---

## 10. Fuera de alcance (este documento)

- Implementación del scheduler (ya existe).
- UI de ABM de la tarea (usa la UI de Tareas Programables).
- Restore automatizado.
- Backup de múltiples bases en un solo disparo (una ejecución = una BD).
- Cifrado adicional del `.bak` más allá de lo que ofrezca S3/SQL.
- Notificación por mail/Teams (puede ser extensión posterior vía otro proceso o hook del motor).

---

## 11. Entregables de implementación (orientativos)

Cuando se abra SPEC/HU/TR de producto:

1. Proceso registrable: p. ej. `BackupBaseDatosProcess` (nombre final en TR).
2. Parámetros persistidos en la definición de tarea (§3).
3. Tests: unitarios de armado de ARN/path y política `sobreescribe`; integración Mono (mock status RDS) y Multi (SQL test o simulación).
4. Runbook deploy: permisos IAM/S3 (Mono), carpeta y cuenta SQL (Multi), TZ del scheduler.

---

## 12. Referencias

- Carpeta contexto: `docs/00-contexto/_mono/Tareas-programadas/`
- `tareas_programadas.md` — visión del subsistema
- `template_proyecto_tasks.md` — contrato `TaskProcessInterface`
- `playbook_equipo.md` — trazabilidad y simulación
- OpenSpec portal: `docs/05-open-spec/001-Generaliddes/SPEC-001-09-tareas-programadas.md`
- AWS RDS: procedimiento `msdb.dbo.rds_backup_database` y seguimiento de tareas RDS (`rds_task_status`)

---

## 13. Glosario rápido

| Término | Significado |
|---------|-------------|
| Mono | Un cliente / una BD PaqSuite en RDS AWS |
| Multi | Varios clientes; BD en SQL del cliente |
| Slot | Combinación lógica día+hora (+ BD) que identifica el archivo `.bak` |
| Sobreescribe | Reemplaza el artefacto del slot si ya existe |
| Agrega | (Multi, variante) apilar backups con `NOINIT`; no es el default de este contexto cuando `sobreescribe = false` |

## 14. Precedencia del delta Windows/RDS

Las secciones históricas de este documento que asocian MONO exclusivamente con RDS, MULTI exclusivamente con Windows, o que hacen MULTI diferido, quedan superseded por el update GEN-13.

El contrato vigente es:

- Un único proceso `BACKUP_DATABASE` para todos los hosts.
- MONO no muestra selector ni nombre de base.
- MULTI incluye empresas y diccionario, con selección masiva.
- Windows permite `Sobreescribir` (`INIT`) o `Adicionar` (`NOINIT`).
- RDS oculta esa selección y sobreescribe siempre.
- La fecha-hora del nombre es opcional y se toma al inicio real.
- Los backups RDS se serializan globalmente por instalación.
