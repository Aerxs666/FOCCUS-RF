# Criterio 09: evidencia de pruebas automatizadas con Postman

Ejecución del 03-12-2026 contra `app.main` real en `127.0.0.1:8000`, en Postman (extensión de VS Code),
con la colección "FOCCUS - Pruebas API local". El token sale del flujo real: login, código 2FA enviado al
correo y verificación (carpeta 3). Complementa la ejecución del 01-12-2026 descrita en el [criterio 09](../README.md).

**Alcance:** solo acceso a rutas protegidas con y sin token. No se capturaron los CRUD de las carpetas 4 y 5.

## Sin token: no debe dar acceso (401)

| Ruta | Resultado | Captura |
|------|-----------|---------|
| `GET /users` | 401 "No autenticado. Falta el token de acceso." | [01](01_users_sin_token.png) |
| `GET /projects` | 401 | [02](02_projects_sin_token.png) |
| `GET /roles` | 401 | [03](03_roles_sin_token.png) |
| `GET /guiones` | 401 | [04](04_guiones_sin_token.png) |

## Con token: sí da acceso (200)

| Ruta | Resultado | Captura |
|------|-----------|---------|
| `GET /roles` | 200 | [05](05_roles_con_token.png) |
| `GET /users/{id}/projects` | 200, proyectos del usuario | [06](06_users_projects_con_token.png) |
| `GET /projects` (administrador) | 200 | [07](07_projects_admin_con_token.png) |
| `GET /guiones` con `Authorization: Bearer` y `X-Project-Id: proj0004` | 200, lista de guiones | [09](09_guiones_con_token_200.png) |

## Caso que confundió en la presentación

Las rutas de un proyecto, como `/guiones`, piden dos cosas: el token y el proyecto activo
(`X-Project-Id` o `?id_project=`). Con token válido pero sin proyecto, la respuesta es **400
"Falta indicar el proyecto activo"**, no 401: el token sí se aceptó. Ver [08](08_guiones_token_sin_proyecto.png).
Si el proyecto no pertenece al usuario, responde 403.

## Otras evidencias

- [Runner de Postman](postman_extension_resultado.jpg): 5 pruebas de "Seguridad sin sesión", 5 aprobadas, todas 401.
- [Ejecución con Newman](postman_acceso_token.png) de [FOCCUS_acceso_token.postman_collection.json](FOCCUS_acceso_token.postman_collection.json):
  7 solicitudes, 8 aserciones, 0 fallidas (401, 200, 400 y 403). Esa ejecución usó un token firmado localmente,
  porque el código 2FA llega por correo.
- La colección `FOCCUS_acceso_token` se guarda aquí con las variables vacías. No está en el repositorio del
  proyecto: allí ya existe `FOCCUS_API_local.postman_collection.json` del equipo y el mismo nombre habría chocado.

## Cómo obtener el token en Postman

1. Carpeta **3. Flujo con sesión real**: ejecutar 3.1 (login) y 3.2 (envía el código 2FA al correo).
2. Poner el código recibido en el body de 3.3 y ejecutarla: el `access_token` se guarda solo.
3. Las peticiones protegidas usan `Authorization: Bearer {{access_token}}`.
