# Matriz de permisos sobre la guía

## Especificación y alcance

La matriz siguiente es una **decisión de diseño** aprobada por Diego, no una política implementada. Hoy la lectura es abierta y aún no hay inicio de sesión; el SQL no aplica estos permisos por cargo.

Acciones consideradas: consultar una guía, crear/preparar una guía, actualizarla (cambiar su estado) y darla de baja lógicamente. Cada cruce indica alcance y justificación.

| Rol | Consultar guía | Crear/preparar guía | Actualizar (cambiar estado) | Baja lógica |
|---|---|---|---|---|
| Supervisor de mantenimiento (quien registra) | **Ninguna.** Registra el cambio de equipo (HU-03); no consulta ni resuelve la guía. | **Ninguna.** La guía solo la emite bodega (entrevista, D5). | **Ninguna.** No resuelve la guía; esa tarea corresponde a bodega. | **Ninguna.** No administra ni resuelve guías. |
| Jefe o subjefe de bodega (quien resuelve) | **Todas.** Necesita consultar las guías para resolver el trabajo de bodega. | **Todas.** Son quienes emiten las guías (entrevista, D5). | **Solo las propias.** Quien prepara la guía es quien la pasa al ERP y resuelve su estado. | **Solo las propias, con motivo obligatorio.** Mantiene la responsabilidad de quien preparó la guía y deja justificación de la baja. |
| Gerente de administración (quien supervisa) | **Todas.** Recibe los reportes de anulación (entrevista, pregunta 10). | **Ninguna.** Su función es supervisar, no emitir guías. | **Ninguna.** Su función es supervisar, no resolver guías. | **Ninguna.** Su función es supervisar; no tramita la baja. |
| Responsable del sistema (quien administra) | **Todas.** Necesita consultar para administrar y dar soporte al sistema. | **Ninguna.** La emisión es una tarea de bodega, no de administración técnica. | **Ninguna.** La resolución de guías es una tarea de bodega, no de administración técnica. | **Todas, con motivo obligatorio.** Permite administrar bajas con trazabilidad y una justificación registrada. |

Esta especificación aún no se ha implementado: la lectura abierta que existe hoy es distinta de estos permisos funcionales.

## SQL actual de `supabase/acceso.sql`

- Activa RLS en las tablas del flujo y crea políticas de lectura con `using (true)` para `anon` y `authenticated`: la lectura es abierta, no depende del cargo.
- Concede lectura de equipos, órdenes, detalle, guías y cambios. De clientes solo expone `id_cliente` y `razon_social`; de usuarios, `id_usuario`, `nombre`, `rol` y `activo`.
- Revoca permisos directos sobre las tablas y concede `SELECT`; las escrituras directas por la API quedan bloqueadas.
- `supabase/funciones.sql` concede ejecución de sus cinco funciones a `anon` y `authenticated`. Las funciones comprueban reglas de negocio, pero aún no identifican una sesión real.
- No hay inicio de sesión todavía. En particular, el rol `jefe_bodega` comprobado por `preparar_guia` proviene de un `p_id_usuario` enviado por la pantalla; no prueba que quien llama sea esa persona.

## Pruebas de rotura y revisión del historial

| Intento de rotura o revisión | Resultado real hoy |
|---|---|
| Acceder a una dirección interna sin haber iniciado sesión | No hay inicio de sesión ni control de sesión en SQL. La PoC documenta que entrar directamente a la pantalla de la guía sin haberla preparado devuelve a validación. El resultado de otras direcciones internas: **No verificado**. |
| Pedir el registro de otro usuario cambiando el identificador en la dirección | Las políticas SQL permiten a `anon` leer las columnas autorizadas de usuarios sin filtrar por identidad; cambiar un identificador en una dirección concreta del navegador: **No verificado**. |
| Ejecutar una acción no permitida para el rol sin usar la interfaz, llamando a la función directamente | La función `preparar_guia` es ejecutable por `anon` y rechaza el `p_id_usuario` de alguien que no sea jefe de bodega con `Solo el jefe de bodega puede preparar la guía.` La PoC informa que esa comprobación pasó. Sin sesión, quien llama puede enviar el identificador de un jefe; la identidad no se autentica. El resultado para otras acciones o roles: **No verificado**. |
| Revisar el repositorio, incluido su historial, en busca de credenciales | **0 credenciales reales en el historial.** Diego revisó manualmente las seis líneas con forma de URL PostgreSQL: eran plantillas con `<referencia-del-proyecto>` y `<servidor-del-pooler>`, o direcciones locales sin contraseña. Los patrones `sb_secret_`, clave privada PEM, `AKIA` y `eyJ` dieron 0. La búsqueda de nombres de variable con valor largo (`SERVICE_ROLE_KEY`, `SECRET_KEY`, `PRIVATE_KEY`, `PASSWORD`) se ejecutó con `grep -c` y dio 0 coincidencias; no se imprimieron valores. |

La búsqueda del historial fue de solo lectura; todos los filtros mostraron solo conteos y no imprimieron coincidencias.
