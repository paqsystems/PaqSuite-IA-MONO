# Almacenamiento y aislamiento — Flutter (MONO)

## Sesión

- Token y refresh (si aplica): almacenamiento seguro.
- Tras logout: borrar token, menú cacheado, borradores del tenant activo.

## Caché y borradores

Prefijo de claves: `{codigoCliente}::` (ej. `DEMO::borrador_pedido_12`).

Al cambiar tenant (nuevo login): no reutilizar claves del tenant anterior.

## Datos sensibles

No loguear contraseñas ni tokens en release. Evitar `SharedPreferences` sin cifrado para secretos.