# Validación del MVP con usuarios · Avance 9

> [!IMPORTANT]
> **Actualizado el 14 de diciembre de 2026, después del plazo de las 18:00.** Se hicieron **5 sesiones**, todas con consentimiento firmado y grabación, guardados en la carpeta del curso. **La reunión con quien decide no se realizó** (sección 4). En una sesión (P05) la tarea T2 no fue válida por una falla de protocolo del equipo (sección 3). Ningún problema se observó en 3 o más participantes (sección 5).

## 1. Qué se valida

El flujo principal del MVP, sobre la versión publicada en https://bodega-poc.vercel.app. Las historias que lo forman y lo que queda fuera están en el [README](../README.md#avance-9-mvp-del-flujo-principal). Antes de las sesiones, el equipo ejecuta el plan de [docs/pruebas.md](pruebas.md).

La pregunta de esta ronda es si un jefe o subjefe de bodega, sin explicación previa, puede revisar un pedido, darse cuenta de que un código no existe, corregirlo y dejar la guía lista para el ERP.

## 2. Tareas, umbrales y forma de las sesiones

Las tareas y los umbrales se fijaron en el Avance 6, antes de ver a ningún participante, y no se cambian después de ver los resultados. El detalle está en [docs/prueba-usuarios.md](prueba-usuarios.md), sección 2, y el guion de cada sesión en [docs/pauta-validacion.md](pauta-validacion.md).

| Tarea | Escenario que se lee al participante | Se cumple si |
|---|---|---|
| **T1 · Un despacho sin problemas** | «Le llegó por correo el pedido de despacho de la Constructora Andes, orden 3001. Antes de armar la guía, revise que todo lo pedido se pueda despachar y déjela lista para pasarla al ERP.» | 4 o 5 de 5 la terminan sin ayuda, en menos de 3 minutos y equivocándose de camino 1 vez como máximo |
| **T2 · Un retiro con un código que no corresponde** | «Ahora le toca el retiro de la Minera Cordillera, orden 3002. Mantenimiento le confirmó que la extensión que corresponde retirar es la de 63 amperes y 20 metros número 0315. Deje la guía de ese retiro lista para el ERP.» | 4 o 5 de 5 se dan cuenta solas del código que no existe, y 3 o más la terminan sin ayuda en menos de 5 minutos |

Reglas de cada sesión:

- Unos 20 minutos, una persona a la vez, sobre la versión publicada y con datos ficticios.
- Antes de cada sesión se presiona **Reiniciar demo** y se comprueba que las órdenes 3001 y 3002 están sin cambios.
- Quien facilita solo lee el escenario. No explica cómo hacer la tarea ni responde dudas sobre la pantalla.
- Entre una sesión y otra no se publica ningún cambio.
- Consentimiento firmado por el participante y por un representante del equipo, en dos ejemplares: uno queda con el participante y otro con el equipo. Se usa la plantilla de consentimiento del curso, adaptada al Equipo N.º 6 (nombre del prototipo, tareas con datos ficticios y grabación solo de pantalla y voz). Sin consentimiento firmado no hay sesión.
- La grabación y el consentimiento se guardan en la subcarpeta «Grupo 6» de la carpeta de grabaciones y consentimientos del curso en Google Drive, con acceso restringido a cuentas institucionales de la USACH, nombrados solo con el código (por ejemplo, P01_grabacion y P01_consentimiento). **No se suben al repositorio ni se enlazan desde él.** Aquí cada persona es «Participante N».
- El integrante del equipo que trabaja en la bodega del caso no facilita las sesiones con sus compañeros de trabajo.

## 3. Participantes

Cinco sesiones el 14 de diciembre de 2026, sobre `c9210d3` (versión congelada después del PR #44). Solo el perfil; nada que permita reconocer a la persona.

| Participante | Perfil | Empresa | Modalidad | Facilita y registra | Consentimiento | Grabación |
|---|---|---|---|---|---|---|
| Participante 1 | Encargado de bodega (U1) | Otra empresa | Presencial | Diego | Sí, ambas firmas | Sí, 4 min 21 s |
| Participante 2 | Bodeguero (U2) | Otra empresa | Presencial | Diego | Sí, ambas firmas | Sí, 4 min 4 s |
| Participante 3 | Bodeguero (U2) | Otra empresa | Videollamada | Bastián | Sí, ambas firmas | Sí, 12 min 58 s |
| Participante 4 | Bodega, cargo no especificado | Otra empresa (no la declaró) | Videollamada | Bastián | Sí, ambas firmas | Sí, 12 min 53 s |
| Participante 5 | Bodeguero (U2) | Otra empresa | Videollamada | Bastián | Sí, ambas firmas | Sí, 15 min 27 s |

**Diferencias con el diseño del Avance 6, declaradas:**

- **Perfil.** Solo un participante es del perfil principal (U1: quien arma las guías). Los otros cuatro son de bodega de terreno (U2). Ninguno es de la empresa del caso.
- **Una persona por sesión.** Quien facilitó también registró; no hubo un segundo observador.
- **Cuestionario SUS y preguntas de cierre.** Previstos en la pauta del Avance 6, no se aplicaron de forma pareja en las cinco sesiones, por lo que no se informa puntaje. Los resultados se basan en lo observado en T1 y T2.
- **P05, tarea T2 no válida.** Antes de su sesión no se presionó **Reiniciar demo**. La orden 3002 ya traía el cambio de una sesión anterior («Cambiado por Pedro Soto (jefe de bodega) a las 14:45 · reemplaza a SD-63A20-9999»), así que el participante nunca vio el código inexistente. Su T1 sí vale. La T2 se cuenta sobre 4 participantes.

### Resultados por participante

Tiempo: duración aproximada de cada tarea, medida por quien facilitó al revisar la grabación.

| Participante | T1 resultado | T1 tiempo | T2 ¿detectó solo el código? | T2 resultado | T2 tiempo | T2 desvíos |
|---|---|---|---|---|---|---|
| 1 | Sola | 1:30 | Sí (min 0:40) | Sola | 2:51 | 0 |
| 2 | Sola | 1:23 | No (min 2:13) | Sola | Sin dato exacto (registro ilegible) | 0 |
| 3 | Sola | 2:07 | Sí (min 4:50) | Sola | 10:51 | 2 |
| 4 | Sola | 5:39 | Sí (min 6:34) | Sola | 7:14 | 0 |
| 5 | Sola | 10:42 | No válida | No válida | No válida | No válida |

### Resultado de cada tarea frente al umbral

| Tarea | Medida | Resultado | Umbral | ¿Se cumple? |
|---|---|---|---|---|
| T1 | Terminan sin ayuda, en menos de 3 min y con 1 desvío como máximo | 3 de 5 (P1, P2 y P3) | 4 o 5 de 5 | **No** |
| T2 | Se dan cuenta solas del código que no existe | 3 de 4 válidas (P1, P3 y P4) | 4 o 5 de 5 | **No** |
| T2 | Terminan sin ayuda, en menos de 5 min y con 2 desvíos como máximo | 1 de 4 confirmada (P1); P2 sin tiempo exacto | 3 o más de 5 | **No** |

**Lectura.** Las cinco personas terminaron las tareas sin ayuda: nadie quedó bloqueado. Lo que no se cumple es el **tiempo**. Las tres sesiones que superan el umbral (P3, P4 y P5) son justamente las tres por videollamada; con estos datos no se puede separar cuánto se debe al sistema y cuánto a la modalidad (compartir pantalla, conexión, pensar en voz alta a distancia).

## 4. Reunión con quien decide

**No se realizó.**

| Dato | Valor |
|---|---|
| A quién se le pidió | Jefatura de bodega de la empresa del caso |
| Cuándo | Miércoles 9 de diciembre de 2026 |
| Por qué no se hizo | No se consiguió su disponibilidad |
| Qué sigue | Se intentará antes de la demo del viernes 18 de diciembre |

En consecuencia, en esta ronda no hay pedidos de cambio de quien decide para clasificar (información nueva, preferencia o deshacer una decisión), y la priorización de la sección 6 se apoya solo en las sesiones y en el plan de pruebas.

## 5. Hallazgos

Regla: solo es hallazgo lo que se observa en **3 o más participantes**, con su descripción, el conteo, la severidad y el minuto de la grabación.

**En esta ronda ningún problema concreto se repitió en 3 o más participantes**, por lo que no se registran hallazgos ni insights. El único patrón numérico es el tiempo de la sección 3 (3 de 5 superan el umbral en alguna tarea), pero las fichas no registran en qué pantalla se pierde ese tiempo. Queda pendiente revisar en las grabaciones de P3, P4 y P5 dónde se concentra: si es el mismo punto en las tres, ese es el hallazgo.

**Observaciones sueltas** (menos de 3 participantes; no justifican trabajo por sí solas):

| Observación | Tipo | Participantes | Minuto |
|---|---|---|---|
| En **Registrar cambio** eligió como equipo que entra `ST-0042`, que ya estaba en el pedido. La app lo rechazó con «Ese equipo ya está en el pedido. Elige otro.»; luego eligió `SD-32A10-0108` y al final `SD-63A20-0315` | Lo que hizo | 1 de 4 (P3) | 8:05 |
| Terminó la T2 sin decir en voz alta cuál código no existía | Lo que hizo | 1 de 4 (P2) | 2:13 |
| Pidió ver la **cantidad** disponible de cada artículo, no solo la palabra «disponible» | Lo que dijo | 1 de 5 (P3) | 8:22 |
| Preguntó si existen **niveles de usuario** | Lo que dijo | 1 de 5 (P4) | 10:47 |
| Pidió que la pantalla principal muestre la **fecha y hora** del pedido y que haya **inicio de sesión** | Lo que dijo | 1 de 5 (P5) | A lo largo de la sesión, sin minuto único |

Inicio de sesión y niveles de usuario aparecen en 2 de 5 (P4 y P5). La versión publicada no tiene inicio de sesión ni roles: es la condición «Control de permisos» que la definición de terminado marca como no cumplida ([docs/pruebas.md](pruebas.md), sección 3).

## 6. Mejoras priorizadas

Las mejoras viven en el tablero **Avance 9 · Mejoras** de GitHub Projects (https://github.com/users/diegoneves-design/projects/1), con dos vistas: **Tablero MoSCoW** y **Registro** (tabla). La clasificación la decidió el equipo según la evidencia.

| Mejora | De dónde sale | MoSCoW | Por qué esa categoría |
|---|---|---|---|
| Inicio de sesión y permisos por rol, según la matriz de [docs/permisos.md](permisos.md) | P4 (10:47), P5; definición de terminado | SHOULD | Lo pidieron 2 de 5, no llega a patrón, y no impidió terminar ninguna tarea. Pero es la única condición de terminado que no se cumple. Se planifica subdividido: inicio de sesión, roles y políticas RLS |
| Mostrar la cantidad disponible de cada equipo | P3 (8:22) | COULD | 1 de 5; no se observó que su falta trabara la tarea |
| Mostrar fecha y hora del pedido en la pantalla principal | P5 | COULD | 1 de 5, sin minuto en la grabación |
| Pestaña Dashboard: hoy no carga en la versión publicada | Revisión del equipo, 14 de diciembre | WON'T (en esta versión) | No es parte del flujo validado y no aparece en las fichas. Se declara como limitación conocida en el README |
| Conexión directa con el ERP | Alcance del MVP | WON'T (en esta versión) | Fuera del alcance acordado: la guía queda «lista para pasar al ERP» |

**MUST:** ninguna mejora que salga de las sesiones llega a MUST, porque nada de lo observado impidió terminar el flujo ni se repitió en 3 o más. Las correcciones MUST de esta ronda salieron del plan de pruebas y se hicieron antes de la primera sesión (sección 7).

**Limitaciones conocidas** (lo que queda en WON'T):

| Limitación | Motivo |
|---|---|
| La pestaña Dashboard no carga en https://bodega-poc.vercel.app | Necesita cargar el inventario en esa base; no es parte del flujo validado |
| No hay conexión con el ERP | Fuera del alcance del MVP |

Las fallas del plan de pruebas se clasifican aparte, en [docs/pruebas.md](pruebas.md), sección 2.

## 7. Iteración

Las correcciones salieron del plan de pruebas y se implementaron **antes** de la primera sesión, con la prueba repetida sobre el sitio publicado. Después de las sesiones no se implementó nada, porque no hubo mejoras MUST.

| Corrección | De dónde sale | PR y commit | Prueba repetida | Resultado |
|---|---|---|---|---|
| Quitar del texto de ayuda la pista que explicaba cómo provocar el error de T2 | Issue #37 | PR #38 · `c733441` | Revisión de la pantalla Cargar pedido en incógnito | Dice solo «Datos de ejemplo.» |
| Volver y Cargar pedido ya no borran el registro de cambios | P12 · Issue #40 | PR #44 · `c9210d3` | P12 y T2 en incógnito, en un segundo equipo | Pasa: el cambio se conserva con responsable, hora y motivo |
| La línea sin validar dice «(aún sin validar)» en vez de «(no se encuentra)» | Issue #42 | PR #44 · `c9210d3` | P02 y T2 en incógnito | Pasa |
| El aviso de guía preparada ya no queda pegado al cambiar de orden | Issue #41 | PR #44 · `c9210d3` | Pendiente | Sin verificar en el sitio publicado |

**Lección de protocolo:** en P05 no se cumplió el paso «Reiniciar demo y comprobar las órdenes» antes de la sesión. Para la próxima ronda, quien facilita lo comprueba en voz alta al empezar la grabación.

## 8. Retroalimentación a los participantes

**Pendiente.** Antes de la demo del viernes 18 de diciembre se le escribirá a cada participante para agradecerle y contarle qué se hizo con lo que dijo (por ejemplo, el inicio de sesión quedó planificado como SHOULD). Cuando se envíe, se registra aquí.

| Participante | Fecha | Medio | Qué se le informó |
|---|---|---|---|
| 1 a 5 | Pendiente | | |
