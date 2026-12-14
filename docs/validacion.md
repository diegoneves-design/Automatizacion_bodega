# Validación del MVP con usuarios · Avance 9

> [!IMPORTANT]
> **Estado al 13 de diciembre de 2026, 22:00.** El MVP, el plan de pruebas y el diseño de las sesiones están listos. **Las sesiones con usuarios y la reunión con quien decide todavía no se han hecho.** Las secciones 3 a 8 se llenan solo con lo que se observe en sesiones reales, grabadas y con consentimiento firmado. Si se hacen menos de cinco sesiones, se informa el número real.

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

Solo el perfil y el código. Nada que permita reconocer a la persona.

| Participante | Perfil | Empresa | Fecha | Modalidad | Facilita | Registra | Consentimiento | Grabación |
|---|---|---|---|---|---|---|---|---|
| Participante 1 | | Del caso / otra | | Presencial / videollamada | | | | |
| Participante 2 | | | | | | | | |
| Participante 3 | | | | | | | | |
| Participante 4 | | | | | | | | |
| Participante 5 | | | | | | | | |

### Resultado de cada tarea frente al umbral

| Tarea | Medida | Resultado (conteo, «N de 5») | Umbral | ¿Se cumple? |
|---|---|---|---|---|
| T1 | Terminan sin ayuda, en menos de 3 min y con 1 desvío como máximo | | 4 o 5 de 5 | |
| T2 | Se dan cuenta solas del código que no existe | | 4 o 5 de 5 | |
| T2 | Terminan sin ayuda, en menos de 5 min y con 2 desvíos como máximo | | 3 o más de 5 | |

## 4. Reunión con quien decide

| Dato | Valor |
|---|---|
| Cargo (sin nombre) | |
| Fecha y duración | |
| Qué se mostró | El sistema funcionando en https://bodega-poc.vercel.app, recorriendo T1 y T2, comparado con los criterios de aceptación de [docs/historias.md](historias.md) |

Cada pedido de cambio se clasifica (clase 7.2):

- **Información nueva:** algo que el equipo no tenía y que ninguna sesión mostró. Se suma a los hallazgos.
- **Preferencia:** un gusto sin evidencia detrás. Se clasifica y espera su turno.
- **Deshacer una decisión:** toca algo que el equipo eligió por un motivo técnico o de alcance. Se responde con el motivo, el costo y lo que se dejaría fuera.

| Pedido de cambio | Clasificación | Respuesta del equipo (motivo, costo y qué se deja fuera) |
|---|---|---|
| | | |

## 5. Hallazgos

Cómo se llega a un hallazgo:

1. Se separa lo que cada participante **hizo** de lo que **dijo**.
2. Se juntan las notas parecidas de participantes distintos.
3. Solo es hallazgo lo que se observa en **3 o más participantes**. Lo que le pasa a uno o dos queda como observación suelta.
4. Cada hallazgo lleva sus cuatro datos. El número de afectados se escribe como conteo («3 de 5»), nunca como porcentaje.

| ID | Qué falla (lo que hizo la persona) | Afectados | Severidad | Minuto en la grabación |
|---|---|---|---|---|
| H1 | | _ de 5 | Bloquea / entorpece / estético | Participante N, mm:ss |

**Insights** (cada uno explica el porqué de un hallazgo y se escribe como afirmación):

- H1:

**Observaciones sueltas** (menos de 3 participantes; no justifican trabajo por ahora):

| Observación | Participantes | Minuto |
|---|---|---|
| | | |

## 6. Mejoras priorizadas

Las mejoras viven en el tablero **Avance 9 · Mejoras** de GitHub Projects (https://github.com/users/diegoneves-design/projects/1), con dos vistas: **Tablero MoSCoW** y **Registro** (tabla, una fila por hallazgo), clasificadas con MoSCoW y cada una enlazada al hallazgo que la originó. La clasificación la decide el equipo completo según la evidencia, no según el cargo de quien pidió el cambio.

| Mejora | Hallazgo | MoSCoW | Por qué esa categoría |
|---|---|---|---|
| | H_ | MUST / SHOULD / COULD / WON'T | |

**Lo que queda en WON'T** se declara como limitación conocida, con su motivo:

| Limitación | Motivo |
|---|---|
| | |

Las fallas del plan de pruebas se clasifican aparte, en [docs/pruebas.md](pruebas.md), sección 2: corrección inmediata, pendiente o limitación conocida.

## 7. Iteración

Solo se implementan las mejoras MUST. Después de cada una se repite la prueba que detectó el problema.

| Mejora MUST | Hallazgo | Commit o PR | Prueba repetida | Resultado |
|---|---|---|---|---|
| | | | | |

## 8. Retroalimentación a los participantes

A cada participante se le cuenta qué cambió gracias a su sesión.

| Participante | Fecha | Medio | Qué se le informó |
|---|---|---|---|
| | | | |
