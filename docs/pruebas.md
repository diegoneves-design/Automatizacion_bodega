# Plan de pruebas y registro de fallas · Avance 9

Este plan se ejecuta sobre la versión publicada, **antes** de las sesiones con usuarios. Lo hace el equipo, no los participantes. Su objetivo es comprobar que el flujo principal cumple los criterios de aceptación de [docs/historias.md](historias.md) y que ninguna falla impide terminarlo.

| Dato | Valor |
|---|---|
| Versión probada | https://bodega-poc.vercel.app (commit de `main`: `________`) |
| Fecha de ejecución | ____ de diciembre de 2026 |
| Quién la ejecutó | ________ |
| Equipo y navegador | ________ (ventana de incógnito) |
| Antes de empezar | Presionar **Reiniciar demo** y comprobar que aparecen las órdenes 3001 y 3002 sin cambios |

Datos de partida (los carga `supabase/seed_poc.sql`, son ficticios):

- **Orden 3001** (Constructora Andes, despacho): 4 productos, todos existen y están disponibles.
- **Orden 3002** (Minera Cordillera, retiro): incluye `SD-63A20-9999`, que no existe en el inventario. El equipo correcto es `SD-63A20-0315`.

## 1. Plan de pruebas

Tres filas por criterio de aceptación: flujo completo, camino alternativo o de error, y caso límite. La columna Estado se llena al ejecutar: **Pasó**, **Falló (Issue #N)** o **No se pudo probar (motivo)**.

| ID | Elemento evaluado | Situación inicial y acción | Resultado esperado observable | Estado |
|---|---|---|---|---|
| P01 | HU-01 · Validar el pedido · flujo completo | Orden 3001 cargada, con todos sus productos existentes y disponibles. Presionar **Validar** | Los 4 productos aparecen en verde como «ok» y el botón **Preparar guía** queda habilitado | |
| P02 | HU-01 · Validar el pedido · error | Orden 3002 cargada, con `SD-63A20-9999`. Presionar **Validar** | `SD-63A20-9999` aparece en rojo con el motivo «no existe», se ve «Corrige 1 producto para continuar» y **Preparar guía** queda bloqueado | |
| P03 | HU-01 · Validar el pedido · caso límite (proceso interrumpido) | Orden 3001 cargada. Cortar internet (modo avión o DevTools → Network → Offline) y presionar **Validar** | Aparece «No hay conexión con la base de datos. Lo que escribiste sigue aquí. Revisa tu internet y vuelve a intentar.» Ningún producto queda marcado como validado. Al volver internet, **Validar** funciona | |
| P04 | HU-02 · Cargar el pedido · flujo completo | Pantalla de carga de la orden 3001. Pegar su listado (4 SKU, uno por línea) y presionar **Cargar pedido** | Se ve «4 productos detectados» y la pantalla pasa a la validación | |
| P05 | HU-02 · Cargar el pedido · error | Pantalla de carga con el listado vacío (o solo espacios y saltos de línea). Presionar **Cargar pedido** | Junto al campo aparece «Pega al menos un SKU, uno por línea. Ejemplo: SD-63A20-0314» y no avanza | |
| P06 | HU-02 · Cargar el pedido · caso límite (valor en el borde) | Pegar 61 SKU y presionar **Cargar pedido**. Después quitar uno y volver a presionar | Con 61: «Hay 61 productos y el máximo es 60. Quita 1 para continuar.» y no avanza. Con 60: se acepta | |
| P07 | HU-03 · Registrar un cambio · flujo completo | Orden 3002 validada. Presionar **Registrar cambio**, elegir sale `SD-63A20-9999`, entra `SD-63A20-0315`, un motivo y presionar **Guardar cambio** | Vuelve a la validación con la línea nueva destacada, con quién hizo el cambio y a qué hora (hora de Chile) | |
| P08 | HU-03 · Registrar un cambio · error | Orden 3002 validada. Elegir como equipo que entra el mismo que sale y presionar **Guardar cambio**. Repetir dejando el motivo vacío | Primer intento: «El equipo que entra debe ser distinto del que sale.» Segundo: «Elige el motivo del cambio.» Cada error aparece junto a su campo y no se guarda nada | |
| P09 | HU-03 · Registrar un cambio · caso límite (acción repetida) | Formulario del cambio completo. Presionar **Guardar cambio** dos veces seguidas, rápido | Se registra un solo cambio. El botón se desactiva mientras guarda | |
| P10 | HU-04 · Ver los cambios · flujo completo | Después de P07, mirar la validación de la orden 3002 | La línea cambiada sale destacada con «Cambiado por X a las HH:MM» y la línea anterior se conserva como no vigente | |
| P11 | HU-04 · Ver los cambios · camino alternativo | Orden 3001, que no tiene cambios. Mirar la validación | Ninguna línea sale destacada | |
| P12 | HU-04 · Ver los cambios · caso límite (proceso interrumpido) | Después de P07, recargar la página (F5) y volver a la orden 3002 | El cambio sigue ahí, destacado, con el mismo responsable y la misma hora | |
| P13 | HU-05 · Preparar la guía · flujo completo | Orden 3001 con todos los productos en verde. Presionar **Preparar guía** | Aparece la guía solo con las líneas vigentes, su N.º interno y «Lista para pasar al ERP» | |
| P14 | HU-05 · Preparar la guía · error | Orden 3002 con `SD-63A20-9999` todavía en rojo | **Preparar guía** está bloqueado y no se llega a la guía | |
| P15 | HU-05 · Preparar la guía · caso límite (acción repetida) | Orden 3001 con la guía ya preparada. Volver a intentar prepararla (otra pestaña o recargando) | Aparece «Esta orden ya tiene la guía preparada. Presiona Reiniciar demo para volver a empezar.» y no se crea una segunda guía | |

Al terminar, presionar **Reiniciar demo** para dejar las órdenes como estaban.

## 2. Registro de fallas

Cada falla se registra como Issue en GitHub con la plantilla **Falla encontrada**, que pide los seis datos de la ficha: título, dónde, pasos, resultado esperado y obtenido, evidencia y estado. Aquí solo se resume.

| Issue | Fila del plan | Qué falla | Severidad (bloquea, entorpece o estético) | Categoría | Estado |
|---|---|---|---|---|---|
| | | | | | |

**Categoría** (clase 7.2):

- **Corrección inmediata:** impide terminar el flujo principal. Se corrige antes de la primera sesión y se vuelve a ejecutar su fila.
- **Pendiente:** no impide terminar el flujo. Queda en el tablero de mejoras.
- **Limitación conocida:** no se va a corregir en esta versión. Se declara en el README con su motivo.

## 3. Definición de terminado

| Condición | Cumple | Evidencia |
|---|---|---|
| Cumple los criterios de aceptación de HU-01 a HU-05 | | Filas P01 a P15 |
| Plan de pruebas ejecutado sobre la versión publicada | | Este documento, con fecha y commit |
| Estados de carga y error resueltos | Sí | «Cargando las órdenes…», avisos junto a cada campo y aviso sin conexión ([docs/poc-supabase.md](poc-supabase.md), sección 2) |
| Control de permisos | **No** | No hay inicio de sesión ni permisos por rol. La matriz de [docs/permisos.md](permisos.md) es una especificación. Se declara como limitación conocida en el README |
| Despliegue operativo | | https://bodega-poc.vercel.app abre en incógnito y en un equipo ajeno |
| Sin fallas que impidan completar el flujo principal | | Registro de fallas: ninguna con categoría «corrección inmediata» abierta |
