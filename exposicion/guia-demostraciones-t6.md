# Guía de demostraciones T6

Guía paso a paso para presentar y, cuando corresponda, repetir las evidencias T6. No incluir contraseñas, tokens ni datos reales. La evidencia histórica y los resultados de una nueva ejecución son cosas distintas.

## 1. Preparación segura

1. Tener Node.js, Python, las dependencias del backend y, para cobertura, `coverage`. Comprobar que se dispone de Postman; Newman es opcional. Si falta algo, registrar el bloqueo en lugar de afirmar que pasó.
2. Abrir la evidencia publicada en la rama `docs/t6-evidencia-20261121`: [matriz de 27 casos](https://github.com/Cr4ckJu4nF3/FOCCUS/blob/docs/t6-evidencia-20261121/README.md#matriz-de-casos-ejecutados) y [9 casos API y reporte](https://github.com/Cr4ckJu4nF3/FOCCUS/blob/docs/t6-evidencia-20261121/docs/agentes/T6_EVIDENCIA.md#matriz-complementaria-de-api-integrada).
3. Para reproducir con la versión documentada sin alterar el árbol actual, desde la raíz de FOCCUS escoger una ruta **nueva, inexistente** y crear un checkout temporal separado. No hacer checkout, restore ni reset en el árbol de trabajo habitual:

   ```powershell
   $tempT6 = Join-Path $env:TEMP 'foccus-t6-demo-evidencia'
   if (Test-Path $tempT6) { throw 'Elige otra ruta temporal que no exista' }
   git worktree add --detach $tempT6 docs/t6-evidencia-20261121
   ```

   Si falla, detenerse. En otra terminal, entrar a `"$tempT6\backend\api_usuarios"`. Usar un Python con las dependencias necesarias instaladas; por ejemplo, si existe el entorno del checkout habitual, puede invocarse con la ruta absoluta a su `.venv\Scripts\python.exe` sin activar ni modificar ese checkout. Comprobar `python -m coverage --version` si se quiere medir cobertura. No preparar ni usar `.env` para estas pruebas aisladas.
4. Los tests preparan automáticamente usuarios, proyectos, JWT y archivos ficticios. La API integrada usa SQLite temporal; la colección usa BD simulada. No seleccionar datos de Aiven, correos reales, fotos reales ni credenciales. Para casos nuevos, elegir identificadores y textos inventados en un ambiente aislado y registrar su preparación; nunca apuntar estas pruebas a producción.

## 2. Demostrar la matriz de al menos 20 casos

La matriz pública enumera **27 casos unitarios** `test_01` a `test_27`, con sus datos, esperado y resultado histórico. Los pasos concretos y aserciones están en `tests/test_t6_seguridad_aislada.py`; no es una lista de 27 recorridos completos de usuario.

| Casos | Datos y acción ficticios | Resultado esperado |
|---|---|---|
| 01–08 | Generar o validar JWT válido, ausente, incorrecto, expirado o sin 2FA. | Aceptar el válido; rechazar los demás con 401. |
| 09–11 | Simular roles vigentes, claims antiguos y cuenta inexistente. | Aplicar el rol vigente; rechazar autorización indebida o cuenta inexistente. |
| 12–15 | Validar login con identificador de dispositivo válido, ausente, vacío o demasiado largo. | Aceptar el válido y rechazar los otros. Es validación de datos, no login completo. |
| 16–18 | Validar contraseñas de recuperación de 72 y más de 72 bytes, incluida una con Unicode. | Aceptar 72 bytes y rechazar las que superan el límite. |
| 19–27 | Validar invitaciones con nombres, fechas y contraseñas ficticios válidos o inválidos. | Normalizar el nombre válido y rechazar los datos inválidos indicados en la matriz. |

1. En `backend\api_usuarios` del checkout temporal, ejecutar:

   ```powershell
   python -B -m unittest -v tests.test_t6_seguridad_aislada
   ```

2. Para explicar un solo caso en vivo, ejecutar por ejemplo:

   ```powershell
   python -B -m unittest -v tests.test_t6_seguridad_aislada.SeguridadT6Tests.test_02_sin_cabecera
   ```

   **Dato:** solicitud sin cabecera; **esperado:** excepción HTTP 401; **obtenido histórico:** aprobado. Mostrar `ok` solo si aparece en la ejecución actual; si falla, mostrar `FAIL` o `ERROR` y registrar el detalle.
3. Para ampliar a los **9 casos de API**, ejecutar:

   ```powershell
   python -B -m unittest -v tests.test_project_resource_ownership tests.test_projects_client_permissions
   ```

   Por ejemplo, la lista de proyectos debe limitarse a los vinculados al usuario y el intento de modificación entre proyectos debe denegarse sin alterar las filas. Los nueve pasos, datos y resultados históricos están en la matriz API enlazada.
4. Para repetir el conjunto y la cobertura registrada:

   ```powershell
   python -m coverage run --source=app.utils.auth -m unittest -v tests.test_t6_seguridad_aislada tests.test_project_resource_ownership tests.test_projects_client_permissions
   python -m coverage report -m
   ```

5. Exhibir la matriz pública junto a la terminal: explicar caso, dato ficticio, acción, esperado y obtenido. Registrar fecha, commit, entorno, conteos y estado para **cada ejecución**. Históricamente se registraron 27 + 9 aprobados y 93 % de sentencias de `auth.py` (108/116), sin cobertura de ramas. No adjudicar esos valores a la nueva ejecución sin leer su salida. Un caso sin ejecutar queda pendiente; uno bloqueado queda bloqueado, no aprobado. La cantidad no demuestra cobertura integral de galería, MySQL, móvil ni del flujo completo.

## 3. Postman: ejecución pendiente por el equipo

La ejecución histórica de **Newman** registró siete solicitudes y siete aserciones aprobadas sobre una API parcial. **No es una ejecución de Postman por el equipo ni un recorrido completo de API.** La colección tiene cuatro rutas reales seleccionadas en `tests/postman_app_aislada.py`, BD simulada y no lee `.env`.

1. Desde `backend\api_usuarios` del checkout temporal, comprobar que el puerto local 8765 esté libre. Iniciar en una terminal:

   ```powershell
   python -m uvicorn tests.postman_app_aislada:app --host 127.0.0.1 --port 8765 --no-access-log
   ```

   Esperar el mensaje de arranque; si falla o el puerto está ocupado, registrar el bloqueo o elegir otro puerto libre y cambiar `baseUrl` en el paso 3. No ejecutar `app.main` para esta colección ni conectarla a servicios reales.
2. En Postman elegir **Import** y seleccionar `tests\FOCCUS_T6.postman_collection.json` del checkout temporal. Abrir la colección «FOCCUS T6 - API aislada».
3. En **Variables** de la colección, comprobar `baseUrl` = `http://127.0.0.1:8765` o el puerto local elegido. La variable `correo` usa un correo ficticio `persona@example.test`. Evitar un entorno Postman que sobrescriba esas variables con valores distintos: comprobar la URL resuelta antes de ejecutar. No introducir cuenta real ni JWT real.
4. Abrir **Run collection**, seleccionar las siete solicitudes y ejecutar. También se puede abrir cada solicitud, pulsar **Send** y revisar su pestaña de resultados de pruebas. No cambiar el cuerpo ni las aserciones si se quiere comparar con la evidencia.
5. Explicar los casos:

   | Solicitudes | Ruta y resultado esperado |
   |---|---|
   | Login inexistente | `POST /users/login`: 200 con `success=false` y `USER_NOT_FOUND`. |
   | Login sin dispositivo y con dispositivo vacío | `POST /users/login`: 422 en cada caso. |
   | Usuarios sin autenticación y con Bearer malformado | `GET /users`: 401 en cada caso. |
   | Recuperación con contraseña demasiado larga | `POST /users/reset-password`: 422. |
   | 2FA sin intento pendiente | `POST /users/2fa/check`: 401. |

6. Mostrar el resumen del Runner y los resultados de las pruebas por solicitud; registrar la fecha, versión, conteos, respuestas y fallos reales. Si no se ejecutan las siete, indicarlo. Al terminar, detener **solo ese servidor** con `Ctrl+C` en su terminal.
7. Opcionalmente comparar con Newman, desde otra terminal en la misma carpeta y con Newman disponible:

   ```powershell
   newman run tests/FOCCUS_T6.postman_collection.json --env-var baseUrl=http://127.0.0.1:8765 --reporters cli
   ```

   Ajustar únicamente el puerto si se eligió otro. El resumen de Newman no sustituye la ejecución pendiente en Postman. Esta app no expone `/users/2fa/send`, `/users/2fa/verify` ni la consulta protegida de proyectos: no inventar resultados de esas rutas ni presentar esto como login completo, SMTP, MySQL o API integral. El flujo real está explicado en `sustentacion t6/backend-y-recorrido.md`.

## 4. Demostrar dos ciclos detectar → corregir → verificar

Ambas correcciones tienen ramas y commits distintos y **no están integradas en `main`**. Sus pruebas usan Node y datos ficticios, sin backend ni BD. Usar un checkout temporal distinto por ciclo, desde la base, para no mezclar correcciones:

```powershell
$rfRepo = git rev-parse --show-toplevel
$foccusRepo = Join-Path (Split-Path -Parent $rfRepo) 'FOCCUS'
if (-not (Test-Path $foccusRepo)) { throw 'No se encontró el repositorio FOCCUS junto a FOCCUS-RF' }
Set-Location $foccusRepo
$cicloA = Join-Path $env:TEMP 'foccus-t6-demo-ciclo-a'
$cicloB = Join-Path $env:TEMP 'foccus-t6-demo-ciclo-b'
if ((Test-Path $cicloA) -or (Test-Path $cicloB)) { throw 'Elige rutas temporales nuevas' }
git worktree add --detach $cicloA 9126d8f0ab691ee7b6fd5c33c76e725ae3d8e85a
if ($LASTEXITCODE -ne 0) { throw 'No se creó el checkout A' }
git worktree add --detach $cicloB 9126d8f0ab691ee7b6fd5c33c76e725ae3d8e85a
if ($LASTEXITCODE -ne 0) { throw 'No se creó el checkout B' }
```

### Ciclo A — T6-D02, `I/E. CASA`

1. Mostrar que el caso espera modo `Int/Ext` y ubicación `CASA`. El resultado anterior registrado fue modo vacío y ubicación `I/E. CASA`.
2. Desde `$cicloA` traer **solo la prueba** y ejecutarla contra el código de la base:

   ```powershell
   Set-Location $cicloA
   git restore --source fix/t6-ciclo-a -- frontend/src/utils/guionPrefijoMixto.test.js
   node --test frontend/src/utils/guionPrefijoMixto.test.js
   ```

   El fallo esperado demuestra el defecto; comprobarlo en pantalla. El registro histórico fue 1 fallo.
3. Explicar la corrección del commit `fef8a86010d09ea00c4dd0eb82b4c1b6ddd19ac0`: reconocer el prefijo mixto. Traer únicamente la implementación de esa rama y repetir:

   ```powershell
   git restore --source fix/t6-ciclo-a -- frontend/src/utils/guionEscenas.js
   node --test frontend/src/utils/guionPrefijoMixto.test.js
   ```

   Históricamente pasó 1/1; mostrar el resultado actual sin asumirlo.

### Ciclo B — T6-D03, lugares con INT o EXT

1. Mostrar que `INTERNADO - DÍA` debe conservar `INTERNADO` como ubicación. Antes se interpretaba `Int` y `ERNADO`.
2. Desde `$cicloB` traer solo la prueba y ejecutarla sobre la base:

   ```powershell
   Set-Location $cicloB
   git restore --source fix/t6-ciclo-b -- frontend/src/utils/guionPrefijoPalabra.test.js
   node --test frontend/src/utils/guionPrefijoPalabra.test.js
   ```

   Debe observarse el fallo antes de aplicar la corrección; el registro histórico indica 1 fallo.
3. Explicar la corrección del commit `3a73e33c77b05cb37973e89d4ae27530d0c222e6`: distinguir la abreviatura del comienzo de una palabra. Traer la implementación y repetir:

   ```powershell
   git restore --source fix/t6-ciclo-b -- frontend/src/utils/guionEscenas.js
   node --test frontend/src/utils/guionPrefijoPalabra.test.js
   ```

   Históricamente pasó 2/2; la prueba de compatibilidad adicional explica el cambio de cantidad. Mostrar el resultado actual.

Si un comando de preparación falla, detener el ciclo. Comparar salida y estado con `sustentacion t6/seguimiento-defectos.md` y los documentos de cada rama. Los `git restore` anteriores modifican únicamente los worktrees temporales; no ejecutar allí trabajo propio. No borrar worktrees ni archivos ajenos: conservarlos para revisión y solicitar autorización antes de limpiar los temporales modificados.
