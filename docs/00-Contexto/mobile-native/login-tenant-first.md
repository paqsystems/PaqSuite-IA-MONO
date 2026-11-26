# Login tenant-first — Flutter (MONO)

Paridad funcional con Capacitor: [`docs/_base/01-mobile/04-patron-login-tenant-mobile-mono.md`](../../../_base/01-mobile/04-patron-login-tenant-mobile-mono.md) (vía `docs/_base` en el producto).

## UI

1. Campo **empresa / cliente** (tenant) — primero.
2. Usuario.
3. Contraseña.

## Backend

1. Resolver instalación/conexión con **`X-Paq-Cliente`**.
2. Luego validar credenciales Sanctum.

## Config avanzada (engranaje)

- Solo **URL API** + test health.
- **No** configurar tenant en engranaje (solo en login).

## Cambio de cliente

Cierre de sesión completo y nuevo login con otro tenant, salvo TR que defina migración explícita.

## Flutter

- Persistir tenant en sesión segura tras login exitoso.
- Incluir header en interceptor HTTP de `core/api`.