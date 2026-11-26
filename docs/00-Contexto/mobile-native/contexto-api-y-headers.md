# Contexto API y headers — Flutter (MONO)

| Header | Obligatorio | Nota |
|--------|-------------|------|
| `X-Paq-Cliente` | Sí | Código tenant de login |
| `X-Company-Id` | No en flujo típico MONO | Reservado; no enviar valor ficticio |
| `Authorization` | Sí (autenticado) | `Bearer` Sanctum |

## Descubrimiento de host

- Producción: URL acordada por instalación.
- Desarrollo: pantalla config; emulador Android `10.0.2.2`; dispositivo físico IP LAN del PC.

Envelope: ver [`../00-arquitectura-api/envelope-respuestas.md`](../00-arquitectura-api/envelope-respuestas.md).

API agnóstica de superficie: el backend no distingue Flutter vs web en el contrato, solo headers válidos.