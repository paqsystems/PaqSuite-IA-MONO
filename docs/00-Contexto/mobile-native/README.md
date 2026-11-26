# Mobile nativo — particularidades MONO

Arquitectura Flutter común: **BASE** `docs/_base/01-mobile/native/` (symlink desde el producto).

Este overlay cubre solo **tenancy MONO** (sin selector de empresa operativa típico).

## Índice

| Documento | Contenido |
|-----------|-----------|
| [login-tenant-first.md](./login-tenant-first.md) | Tenant en login, orden backend |
| [contexto-api-y-headers.md](./contexto-api-y-headers.md) | `X-Paq-Cliente`, sin `X-Company-Id` en flujo típico |
| [almacenamiento-y-aislamiento.md](./almacenamiento-y-aislamiento.md) | Secure storage, caché por cliente |

Instalación: [../00-instalacion-scaffold-mobile-native.md](../00-instalacion-scaffold-mobile-native.md)

Regla Cursor (en producto MONO): `.cursor/rules/mono/16-mobile-native-mono.mdc`