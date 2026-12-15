# Plan de pruebas y registro de fallas · Avance 9

Este plan se ejecuta sobre la versión publicada, **antes** de las sesiones con usuarios. Lo hace el equipo, no los participantes. Su objetivo es comprobar que el flujo principal cumple los criterios de aceptación de [docs/historias.md](historias.md) y que ninguna falla impide terminarlo.

| Dato | Valor |
|---|---|
| Versión probada | https://bodega-poc.vercel.app (commit de `main`: `c733441`) |
| Fecha de ejecución | 13 de diciembre de 2026 (entre las 20:40 y las 21:00, hora de Chile) |
| Quién la ejecutó | Bastián Vargas |
| Equipo y navegador | Windows 11, Google Chrome (versión no registrada) controlado con la extensión Claude in Chrome, en una **pestaña normal, no en ventana de incógnito** (la extensión no permite abrir una; ver «Notas de la ejecución») |
| Antes de empezar | Presionar **Reiniciar demo** y comprobar que aparecen las órdenes 3001 y 3002 sin cambios |

Datos de partida (los carga `supabase/seed_poc.sql`, son ficticios):

- **Orden 3001** (Constructora Andes, despacho): 4 productos, todos existen y están disponibles.
- **Orden 3002** (Minera Cordillera, retiro): incluye `SD-63A20-9999`, que no existe en el inventario. El equipo correcto es `SD-63A20-0315`.

## 1. Plan de pruebas

Tres filas por criterio de aceptación: flujo completo, camino alternativo o de error, y caso límite. La columna Estado se llena al ejecutar: **Pasó**, **Falló (Issue #N)** o **No se pudo probar (motivo)**.

| ID | Elemento evaluado | Situación inicial y acción | Resultado esperado observable | Estado |
|---|---|---|---|---|
| P01 | HU-01 · Validar el pedido · flujo completo | Orden 3001 cargada, con todos sus productos existentes y disponibles. Presionar **Validar** | Los 4 productos aparecen en verde como «ok» y el botón **Preparar guía** queda habilitado | Pasó |
| P02 | HU-01 · Validar el pedido · error | Orden 3002 cargada, con `SD-63A20-9999`. Presionar **Validar** | `SD-63A20-9999` aparece en rojo con el motivo «no existe», se ve «Corrige 1 producto para continuar» y **Preparar guía** queda bloqueado | Pasó |
| P03 | HU-01 · Validar el pedido · caso límite (proceso interrumpido) | Orden 3001 cargada. Cortar internet (modo avión o DevTools → Network → Offline) y presionar **Validar** | Aparece «No hay conexión con la base de datos. Lo que escribiste sigue aquí. Revisa tu internet y vuelve a intentar.» Ningún producto queda marcado como validado. Al volver internet, **Validar** funciona | Pasó (corte de internet **simulado**, ver notas) |
| P04 | HU-02 · Cargar el pedido · flujo completo | Pantalla de carga de la orden 3001. Pegar su listado (4 SKU, uno por línea) y presionar **Cargar pedido** | Se ve «4 productos detectados» y la pantalla pasa a la validación | Pasó |
| P05 | HU-02 · Cargar el pedido · error | Pantalla de carga con el listado vacío (o solo espacios y saltos de línea). Presionar **Cargar pedido** | Junto al campo aparece «Pega al menos un SKU, uno por línea. Ejemplo: SD-63A20-0314» y no avanza | Pasó |
| P06 | HU-02 · Cargar el pedido · caso límite (valor en el borde) | Pegar 61 SKU y presionar **Cargar pedido**. Después quitar uno y volver a presionar | Con 61: «Hay 61 productos y el máximo es 60. Quita 1 para continuar.» y no avanza. Con 60: se acepta | Pasó |
| P07 | HU-03 · Registrar un cambio · flujo completo | Orden 3002 validada. Presionar **Registrar cambio**, elegir sale `SD-63A20-9999`, entra `SD-63A20-0315`, un motivo y presionar **Guardar cambio** | Vuelve a la validación con la línea nueva destacada, con quién hizo el cambio y a qué hora (hora de Chile) | Pasó |
| P08 | HU-03 · Registrar un cambio · error | Orden 3002 validada. Elegir como equipo que entra el mismo que sale y presionar **Guardar cambio**. Repetir dejando el motivo vacío | Primer intento: «El equipo que entra debe ser distinto del que sale.» Segundo: «Elige el motivo del cambio.» Cada error aparece junto a su campo y no se guarda nada | Pasó |
| P09 | HU-03 · Registrar un cambio · caso límite (acción repetida) | Formulario del cambio completo. Presionar **Guardar cambio** dos veces seguidas, rápido | Se registra un solo cambio. El botón se desactiva mientras guarda | Pasó (ver notas) |
| P10 | HU-04 · Ver los cambios · flujo completo | Después de P07, mirar la validación de la orden 3002 | La línea cambiada sale destacada con «Cambiado por X a las HH:MM» y la línea anterior se conserva como no vigente | Pasó (ver notas) |
| P11 | HU-04 · Ver los cambios · camino alternativo | Orden 3001, que no tiene cambios. Mirar la validación | Ninguna línea sale destacada | Pasó |
| P12 | HU-04 · Ver los cambios · caso límite (proceso interrumpido) | Después de P07, recargar la página (F5) y volver a la orden 3002 | El cambio sigue ahí, destacado, con el mismo responsable y la misma hora | **Falló (Issue #40)** |
| P13 | HU-05 · Preparar la guía · flujo completo | Orden 3001 con todos los productos en verde. Presionar **Preparar guía** | Aparece la guía solo con las líneas vigentes, su N.º interno y «Lista para pasar al ERP» | Pasó |
| P14 | HU-05 · Preparar la guía · error | Orden 3002 con `SD-63A20-9999` todavía en rojo | **Preparar guía** está bloqueado y no se llega a la guía | Pasó |
| P15 | HU-05 · Preparar la guía · caso límite (acción repetida) | Orden 3001 con la guía ya preparada. Volver a intentar prepararla (otra pestaña o recargando) | Aparece «Esta orden ya tiene la guía preparada. Presiona Reiniciar demo para volver a empezar.» y no se crea una segunda guía | Pasó (ver notas) |

Al terminar, presionar **Reiniciar demo** para dejar las órdenes como estaban.

## 2. Registro de fallas

Cada falla se registra como Issue en GitHub con la plantilla **Falla encontrada**, que pide los seis datos de la ficha: título, dónde, pasos, resultado esperado y obtenido, evidencia y estado. Aquí solo se resume.

| Issue | Fila del plan | Qué falla | Severidad (bloquea, entorpece o estético) | Categoría | Estado |
|---|---|---|---|---|---|
| [#40](https://github.com/diegoneves-design/Automatizacion_bodega/issues/40) | P12 | Al volver a una orden con **Cargar pedido** (única forma de volver tras recargar) se borra el registro de cambios y la validación | Entorpece | Pendiente → corregido antes de las sesiones | Cerrado y verificado (PR #44, `c9210d3`) |
| [#41](https://github.com/diegoneves-design/Automatizacion_bodega/issues/41) | Observada en P15 | El aviso «Esta orden ya tiene la guía preparada» sigue visible al cambiar a la orden 3002, que no tiene guía | Entorpece | Pendiente | Corregido en PR #44 (`c9210d3`); **sin verificar** en el sitio publicado, sigue abierto |
| [#42](https://github.com/diegoneves-design/Automatizacion_bodega/issues/42) | Observada en P02 | La orden 3002 muestra «(no se encuentra)» en `SD-63A20-9999` antes de validar | Entorpece (para la sesión) | Pendiente → corregido antes de las sesiones | Cerrado y verificado (PR #44, `c9210d3`) |
| [#37](https://github.com/diegoneves-design/Automatizacion_bodega/issues/37) | Antes de la ejecución | El texto de ayuda de P1 explicaba cómo provocar el error | Entorpece | Corrección inmediata | Cerrado (PR #38, ya incluido en `c733441`) |

**Categoría** (clase 7.2):

- **Corrección inmediata:** impide terminar el flujo principal. Se corrige antes de la primera sesión y se vuelve a ejecutar su fila.
- **Pendiente:** no impide terminar el flujo. Queda en el tablero de mejoras.
- **Limitación conocida:** no se va a corregir en esta versión. Se declara en el README con su motivo.

## Notas de la ejecución

Resultados reales del 13 de diciembre de 2026 sobre `c733441`. La evidencia (capturas) está fuera del repositorio. Antes de empezar y al terminar se presionó **Reiniciar demo**; se comprobó con la clave pública (solo lectura) que las órdenes 3001 y 3002 quedaron en `pendiente`, con 0 guías y 0 cambios.

- **Commit probado.** Se deduce de que `main` está en `c733441` y de que Vercel informó «Deployment has completed» para ese commit. No se vio el panel de Vercel; el sitio ya no trae la frase del Issue #37.
- **Incógnito.** No se pudo usar una ventana de incógnito con la extensión de automatización. Las órdenes viven en la base compartida, no en el navegador, así que no afecta los resultados de datos; sí queda pendiente repetir una pasada rápida en incógnito y en un equipo ajeno (condición «Despliegue operativo» de la sección 3).
- **P03.** No se pudo apagar internet del navegador. El corte se **simuló** reemplazando `fetch` por una función que falla. Apareció el mensaje esperado, ningún producto quedó validado y, al restaurar `fetch`, **Validar** funcionó. Falta repetirla con modo avión real.
- **P05.** Se probó con el listado vacío; no con solo espacios y saltos de línea.
- **P06.** Con 61 aparece el mensaje esperado; con 60 se acepta. Aceptar 60 cargó SKU de prueba en la orden 3001; se reinició la demo antes de seguir.
- **P09.** Con doble clic rápido la base pasó de 1 a 2 cambios, es decir, se registró uno solo. No se observó el estado «desactivado» del botón (la pantalla cambió antes).
- **P10.** La línea cambiada sale destacada con «Cambiado por Camila Rojas (mantenimiento) a las 20:46 · reemplaza a SD-63A20-9999 · Código mal digitado». La línea anterior queda guardada como no vigente en la base (`vigente = false`), pero **la pantalla no la muestra** como línea aparte; solo la nombra en «reemplaza a».
- **P12 (falló).** Tras F5 la app vuelve a «Cargar pedido». Al volver a la 3002 con **Cargar pedido**, los cambios desaparecen y el registro de cambios queda en 0 (detalle en el Issue #40).
- **P14.** Se intentó presionar el botón bloqueado: no hizo nada y la orden quedó `bloqueada` sin guía.
- **P15.** El aviso exacto aparece ya al presionar **Cargar pedido** sobre la 3001 con guía, antes de llegar al botón de preparar; la base siguió con una sola guía.
- **Orden de ejecución.** Para no contaminar estados no se siguió el orden numérico: P05, P06, P04, P03, P01, P11, P13, P15, P02, P14, P08, P07, P10, P09, P12.
- **No ejecutado:** la sección 3 (Definición de terminado) no se modificó en esa ejecución; la completó el equipo después (ver abajo).

### Verificación posterior en un segundo equipo (Diego, 13 de diciembre de 2026)

Notebook con Windows, Chrome en **ventana de incógnito**, sobre el sitio publicado. No es una segunda ejecución completa de P01 a P15: solo se repitieron las tareas de las sesiones y las filas afectadas por los arreglos.

- **Sobre `c733441` (21:05 a 21:13):** T2 (orden 3002) completa hasta «Lista para pasar al ERP»; en la 3002, el cambio de `SD-63A20-9999` por `SD-63A20-0315` quedó registrado a las 21:10, hora de Chile (N.º interno 15231). **P03 repetida con el wifi apagado de verdad:** apareció el aviso de sin conexión, ningún producto quedó validado y al reconectar **Validar** funcionó.
- **Sobre `c9210d3`, después del PR #44 (21:25 a 21:32):** T1 y T2 completas hasta «Lista para pasar al ERP» (cambio registrado a las 21:28; N.º interno 15230). **#42:** antes de validar, `SD-63A20-9999` muestra «— (aún sin validar)». **#40 / P12:** tras registrar el cambio, **Volver** muestra la lista vigente con `SD-63A20-0315`, y **Cargar pedido** conserva el cambio destacado con responsable, hora y motivo (21:29). Al terminar se presionó **Reiniciar demo**.
- **Pendiente:** repetir P01 a P15 completas sobre `c9210d3` y verificar el #41 en el sitio publicado.

## 3. Definición de terminado

| Condición | Cumple | Evidencia |
|---|---|---|
| Cumple los criterios de aceptación de HU-01 a HU-05 | Sí, con nota | En `c733441` pasaron 14 de 15; P12 falló (#40). En `c9210d3` P12 pasa (verificación posterior). Las otras 14 filas no se repitieron completas sobre `c9210d3` |
| Plan de pruebas ejecutado sobre la versión publicada | Sí | 13 de diciembre de 2026 sobre `c733441` (Bastián), más la verificación posterior sobre `c9210d3` (Diego) |
| Estados de carga y error resueltos | Sí | «Cargando las órdenes…», avisos junto a cada campo y aviso sin conexión ([docs/poc-supabase.md](poc-supabase.md), sección 2) |
| Control de permisos | **No** | No hay inicio de sesión ni permisos por rol. La matriz de [docs/permisos.md](permisos.md) es una especificación. Se declara como limitación conocida en el README |
| Despliegue operativo | Sí | https://bodega-poc.vercel.app abre en incógnito en un equipo distinto al de quien ejecutó el plan. La pestaña Dashboard no carga (fuera del flujo validado; ver README) |
| Sin fallas que impidan completar el flujo principal | Sí | Ninguna falla abierta impide llegar a «Lista para pasar al ERP». #41 entorpece y sigue abierto |
