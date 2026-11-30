# Robustecimiento: reglas y operaciones de guías

Este documento separa lo que la prueba de concepto valida hoy de las operaciones que siguen pendientes. Las reglas y mensajes se contrastan con [docs/poc-supabase.md](poc-supabase.md) y [supabase/funciones.sql](../supabase/funciones.sql). «No verificado» significa que esas fuentes no respaldan un límite o resultado.

## Reglas por campo

| Campo | Obligatorio | Tipo | Largo o rango | Mensaje exacto | Capa donde se aplica |
|---|---|---|---|---|---|
| Orden (`id_orden`) | Sí; debe existir | Entero | Rango numérico: No verificado | `Esa orden no existe. Elige otra.` | Funciones PostgreSQL: `cargar_pedido`, `validar_pedido`, `registrar_cambio` y `preparar_guia`. |
| Tipo de movimiento | Sí | Texto; `despacho` o `retiro` | No verificado | `Elige el tipo de movimiento.` | Función PostgreSQL `cargar_pedido`; el navegador también valida según la PoC. |
| Modalidad | Sí, para despacho | Texto; `convencional` o `alternativo` | No verificado | `Elige la modalidad del despacho.` | Función PostgreSQL `cargar_pedido`; el navegador también valida según la PoC. |
| Motivo del retiro | Sí, para retiro | Texto; `mantencion_preventiva` o `falla` | No verificado | `Elige el motivo del retiro.` | Función PostgreSQL `cargar_pedido`; el navegador también valida según la PoC. |
| Productos (`p_skus`) | Sí | Arreglo de textos; un SKU por línea en la pantalla | De 1 a 60 SKU después de limpiar vacíos y duplicados. Largo máximo por SKU: No verificado. | Vacío: `Pega al menos un SKU, uno por línea. Ejemplo: SD-63A20-0314`. Sobre el máximo: `Hay N productos y el máximo es 60. Quita M para continuar.` | Navegador y función PostgreSQL `cargar_pedido`; la función vuelve a validar. |
| Equipo que sale (`p_sku_sale`) | Sí | Texto, normalizado a mayúsculas y sin espacios extremos | No verificado | Vacío: `Elige el equipo que sale.` No pertenece al pedido: `Ese equipo no está en el pedido. Elige otro.` | Función PostgreSQL `registrar_cambio`; el navegador también valida según la PoC. |
| Equipo que entra (`p_sku_entra`) | Sí | Texto; debe existir en el inventario | No verificado | Vacío: `Elige el equipo que entra.` Igual al equipo que sale: `El equipo que entra debe ser distinto del que sale.` SKU inexistente: `Ese SKU no existe en el inventario. Elige uno de la lista.` Ya está en el pedido: `Ese equipo ya está en el pedido. Elige otro.` | Función PostgreSQL `registrar_cambio`; el navegador también valida según la PoC. |
| Motivo del cambio (`p_motivo`) | Sí; no puede quedar vacío al limpiar espacios, tabulaciones o saltos de línea | Texto | Máximo 200 caracteres; mínimo un carácter no blanco | Vacío: `Elige el motivo del cambio.` Sobre el máximo: `El motivo es muy largo: máximo 200 caracteres.` | Navegador y función PostgreSQL `registrar_cambio`; además, una restricción de la base exige texto no blanco. |
| Quién registra el cambio (`p_id_usuario`) | Sí; debe ser un usuario activo | Entero que identifica un usuario | No verificado | `Elige quién registra el cambio.` | Función PostgreSQL `registrar_cambio`; la lista del navegador muestra usuarios activos según la PoC. |
| Quién prepara la guía (`p_id_usuario`) | Sí; debe ser un usuario activo con rol `jefe_bodega` | Entero que identifica un usuario | No verificado | `Solo el jefe de bodega puede preparar la guía.` | Función PostgreSQL `preparar_guia`. Sin inicio de sesión, el identificador lo entrega la pantalla y no autentica a la persona. |
| Productos para preparar la guía | Sí; debe haber productos vigentes, validados y aún disponibles | Estado de las líneas e inventario | Todos los productos vigentes deben estar validados y disponibles | Sin productos: `El pedido no tiene productos. Cárgalo primero.` Pendientes: `Valida el pedido antes de preparar la guía.` Productos no disponibles o inexistentes: `Corrige N productos para continuar.` | Función PostgreSQL `preparar_guia`; vuelve a consultar el inventario antes de guardar. |
| Orden con guía ya preparada | Sí; no admite una segunda guía ni cambios | Relación de orden y guía | Una guía por orden, según la función | `Esta orden ya tiene la guía preparada. Presiona Reiniciar demo para volver a empezar.` | Funciones PostgreSQL `cargar_pedido`, `validar_pedido`, `registrar_cambio` y `preparar_guia`. |

Los mensajes dinámicos conservan las variables que reemplaza el SQL (`N` es la cantidad y `M` cuánto excede el máximo). No se asigna un largo o rango cuando las fuentes no lo especifican.

## Estado de las operaciones

| Operación sobre la guía | Estado | Alcance comprobable |
|---|---|---|
| Creación/preparación | Implementada | `preparar_guia` inserta la guía si el pedido tiene líneas vigentes validadas y disponibles. La PoC documenta la prueba del flujo. |
| Consulta | Pendiente como operación protegida por cargo | `acceso.sql` permite lectura abierta desde la API; no hay consulta autenticada ni filtrada por rol. |
| Cambio de estado de la guía | Pendiente | No hay una operación dedicada para cambiar el estado de una guía. Las funciones existentes actualizan el estado de la orden como parte de sus flujos. |
| Baja lógica de la guía | Pendiente | No hay una operación de baja lógica. `reiniciar_demo` elimina guías de las dos órdenes de demostración como parte del reinicio; eso no es una baja lógica de negocio. |

## Intentos y resultados respaldados

| Intento | Resultado |
|---|---|
| Campo obligatorio vacío | SKU vacío: la función rechaza la carga con `Pega al menos un SKU, uno por línea. Ejemplo: SD-63A20-0314`. Motivo de cambio vacío: rechaza con `Elige el motivo del cambio.` La PoC documenta ambas reglas. Otros campos vacíos: No verificado. |
| Doble envío | La PoC respalda tres pulsaciones seguidas de «Guardar cambio»: quedó un solo cambio en la base y el botón se desactivó. Un doble envío concurrente o un reintento de red: No verificado. |
| Texto muy largo | Motivo de cambio de más de 200 caracteres: se rechaza con `El motivo es muy largo: máximo 200 caracteres.` Una carga de 61 productos excede el máximo y usa el mensaje dinámico de la tabla anterior. Otros largos de texto: No verificado. |
| Sin conexión | La PoC documenta el corte simulado interceptando la red del navegador, tanto al validar como al guardar: `No hay conexión con la base de datos. Lo que escribiste sigue aquí. Revisa tu internet y vuelve a intentar.` El texto se conserva. Una caída real de Supabase: No verificado. |
| Registro inexistente | Para una orden inexistente, las funciones contienen la comprobación y el mensaje `Esa orden no existe. Elige otra.` La PoC no documenta una ejecución de este caso contra Supabase: resultado en ejecución, No verificado. Otros registros inexistentes: No verificado. |
