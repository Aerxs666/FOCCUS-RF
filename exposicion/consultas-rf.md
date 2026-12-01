> Los IDs son los de la cuenta `re4nieto@gmail.com` (`id_user` 6, empresa 3) y el proyecto «DEMO FOCCUS - La última escena» (`proj0004`; guion 22 con versión 27, escena `esc0048`, rodaje `rod0016` con proceso 1, galería 37 con versión 10 y foto 2). Las consultas de borrado (RF-07, RF-08, RF-09, RF-11, RF-16 y RF-20) también usan estos IDs: ejecutarlas **antes** y **después** de la acción solo muestra el cambio; si la acción elimina el recurso, los datos de la demostración se pierden. Las tablas sin filas todavía (notas, versiones de escena, fotos de continuidad, desglose) se consultan por su recurso padre y devuelven vacío hasta que se creen.

## RF-01 — Registro de empresa y administrador

```sql
SELECT id_cliente, razon_social FROM clients WHERE id_cliente = 3;
SELECT id_user, id_client, id_rol FROM users WHERE id_user = 6;
```

## RF-02 — Inicio de sesión

```sql
-- No se comprueba mediante SQL.
```

## RF-03 — Verificación por correo

```sql
-- No se comprueba mediante SQL.
```

## RF-04 — Recuperación de acceso

```sql
-- No se comprueba mediante SQL.
```

## RF-05 — Invitar miembro

```sql
SELECT id_user, id_project, id_rol FROM user_projects WHERE id_project = 'proj0004' AND id_user = 6;
```

## RF-06 — Permisos de escritura y consulta

```sql
-- No se comprueba mediante SQL.
```

## RF-07 — Retirar miembro

```sql
-- Antes y después de retirar al miembro.
SELECT id_user FROM users WHERE id_user = 6;
SELECT id_user, id_project, id_rol FROM user_projects WHERE id_user = 6 AND id_project = 'proj0004';
```

## RF-08 — Eliminar cuenta

```sql
-- Antes y después de eliminar la cuenta.
SELECT id_user FROM users WHERE id_user = 6;
SELECT id_user, id_project FROM user_projects WHERE id_user = 6;
```

## RF-09 — Gestionar empresas

```sql
-- Antes y después de gestionar la empresa.
SELECT id_cliente, razon_social FROM clients WHERE id_cliente = 3;
SELECT id_project, id_client FROM projects WHERE id_client = 3;
```

## RF-10 — Gestionar proyectos

```sql
-- Antes y después de editar el proyecto.
SELECT id_project, project_name, id_client, sinopsis FROM projects WHERE id_project = 'proj0004';
```

## RF-11 — Eliminar proyecto y dependencias

```sql
-- Antes y después de eliminar el proyecto.
SELECT id_project FROM projects WHERE id_project = 'proj0004';
SELECT id_user, id_project FROM user_projects WHERE id_project = 'proj0004';
SELECT id_guion, id_project FROM guion WHERE id_project = 'proj0004';
SELECT id_guion_version, id_guion FROM guion_version WHERE id_guion = 22;
SELECT id_escena, id_guion FROM escenas WHERE id_guion = 22;
SELECT id_rodaje, id_project FROM rodaje WHERE id_project = 'proj0004';
SELECT id_proceso, id_rodaje FROM proceso_rodaje WHERE id_rodaje = 'rod0016';
SELECT id_galeria, id_project FROM galeria_items WHERE id_project = 'proj0004';
SELECT id_version, id_galeria FROM galeria_versiones WHERE id_galeria = 37;
SELECT * FROM codigos_entidad WHERE id_project = 'proj0004';
```

## RF-12 — Roles fijos

```sql
SELECT id_user, id_project, id_rol FROM user_projects WHERE id_project = 'proj0004' AND id_user = 6;
```

## RF-13 — Crear guion

```sql
SELECT id_guion, nombre, id_guion_version_actual FROM guion WHERE id_project = 'proj0004' AND id_guion = 22;
SELECT id_guion_version, id_guion, numero_de_version FROM guion_version WHERE id_guion = 22;
```

## RF-14 — Versiones del guion

```sql
SELECT id_guion, id_guion_version_actual FROM guion WHERE id_guion = 22;
SELECT id_guion_version, id_guion, numero_de_version FROM guion_version WHERE id_guion = 22;
```

## RF-15 — Notas de versión

```sql
SELECT id_nota, id_guion_version, id_user FROM guion_nota WHERE id_guion_version = 27;
```

## RF-16 — Eliminar guion

```sql
-- Antes y después de eliminar el guion.
SELECT id_guion FROM guion WHERE id_guion = 22;
SELECT id_guion_version, id_guion FROM guion_version WHERE id_guion = 22;
SELECT id_nota, id_guion_version FROM guion_nota WHERE id_guion_version = 27;
SELECT id_escena, id_guion FROM escenas WHERE id_guion = 22;
SELECT id_escena_version, id_escena FROM escena_version WHERE id_escena = 'esc0048';
SELECT id_galeria, id_guion, id_escena FROM galeria_items WHERE id_galeria = 37;
```

## RF-17 — Escenas

```sql
SELECT id_escena, id_guion, numero_de_escena, encabezado FROM escenas WHERE id_guion = 22;
```

## RF-18 — Continuidad visual

```sql
SELECT id_escena_version, id_escena, numero_version FROM escena_version WHERE id_escena = 'esc0048';
SELECT id_foto, id_escena_version, tipo FROM continuidad_foto WHERE id_escena_version IN (SELECT id_escena_version FROM escena_version WHERE id_escena = 'esc0048');
```

## RF-19 — Cronograma

```sql
SELECT id_rodaje, id_project, nombre, fecha_inicio, estado FROM rodaje WHERE id_project = 'proj0004';
```

## RF-20 — Procesos del rodaje

```sql
-- Antes y después de crear, editar o borrar un proceso.
SELECT id_proceso, id_rodaje, nombre, fecha, estado FROM proceso_rodaje WHERE id_rodaje = 'rod0016' AND id_proceso = 1;
```

## RF-21 — Contacto público

```sql
-- No se comprueba mediante SQL.
```

## RF-22 — Galería

```sql
SELECT id_galeria, tipo, categoria FROM galeria_items WHERE id_project = 'proj0004' AND id_galeria = 37;
SELECT id_version, id_galeria, numero_version FROM galeria_versiones WHERE id_galeria = 37;
SELECT id_foto, id_version FROM galeria_version_fotos WHERE id_version IN (SELECT id_version FROM galeria_versiones WHERE id_galeria = 37);
```

## RF-23 — Vincular galería a escena

```sql
SELECT id_escena, id_galeria FROM escena_galeria_items WHERE id_escena = 'esc0048' AND id_galeria = 37;
SELECT id_version, id_galeria, id_escena FROM galeria_versiones WHERE id_escena = 'esc0048' AND id_galeria = 37;
```

## RF-24 — Desglose e importación

```sql
SELECT id_escena, id_desglose FROM escenas WHERE id_escena = 'esc0048';
SELECT id_requerimiento, id_desglose, departamento, etiqueta, cantidad FROM desglose_requerimientos WHERE id_desglose IN (SELECT id_desglose FROM escenas WHERE id_escena = 'esc0048');
```

## RF-25 — Escenas en jornadas

```sql
SELECT id_escena, id_guion, id_rodaje FROM escenas WHERE id_escena = 'esc0048' AND id_guion = 22;
```

## RF-26 — Bloques tipados

```sql
-- No se comprueba mediante SQL.
```

## RF-27 — Exportar PDF

```sql
-- No se comprueba mediante SQL.
```

## RF-28 — Códigos únicos

```sql
SELECT * FROM codigos_entidad WHERE id_project = 'proj0004';
```

## RF-29 — Códigos solo para administrador

```sql
-- No se comprueba mediante SQL.
```

## RF-30 — Buscar por código

```sql
SELECT tipo, entidad_id, codigo FROM codigos_entidad WHERE id_project = 'proj0004' AND codigo = 'ESC-003';
```
