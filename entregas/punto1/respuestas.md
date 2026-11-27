# Punto 1 — Conclusión

Escribir una conclusión a partir de los diagramas elaborados (BPMN, UML y ArchiMate): qué aporta cada notación, en qué se complementan y qué se decidió o descubrió al modelar InvestigaPB.

> Penalizar si se detecta exceso de uso de IA.

## Diagramas

| Notación | Archivo |
|----------|---------|
| BPMN | [`Equipo_bpmn.png`](../diagramas/bpmn/Equipo_bpmn.png) |
| UML (secuencia) | [`Equipo_uml.png`](../diagramas/uml/Equipo_uml.png) |
| ArchiMate (vista por capas) | [`Equipo_archimate.png`](../diagramas/archimate/Equipo_archimate.png) |

Los `.drawio` editables están en las mismas carpetas.

## Conclusión

Empezamos por el BPMN porque era lo más parecido a como está descrito el caso: quién hace qué y en qué orden. Ahí fue donde apareció la primera duda. El caso dice que el director puede "avalar o devolver", pero en la lista de estados no existe ninguno para una propuesta devuelta. Tuvimos que decidir algo, y lo que decidimos fue que al devolverla vuelve a `BORRADOR`, el investigador la ajusta y la envía otra vez. Nos pareció mejor que inventar un estado que el caso no trae. También en el BPMN se ve clara la regla principal: no hay ningún camino que llegue al carril del comité sin pasar por el "Sí" del director.

Otra cosa que salió del BPMN es que el rechazo del comité es definitivo. No dibujamos un regreso desde ahí porque el caso no lo menciona y porque el alcance termina en la decisión. Si en la vida real se permite volver a presentar la propuesta, eso sería un proceso nuevo.

Para UML escogimos el diagrama de secuencia. Lo pensamos frente al de componentes, pero los componentes ya iban a quedar en el ArchiMate y habríamos repetido casi lo mismo. La secuencia nos obligó a bajar a un detalle que el BPMN esconde: una tarea como "pasar a EN_AVAL y notificar" en realidad son tres mensajes distintos (el portal llama a la API, la API actualiza la base de datos y después le pide al correo que avise). Ahí nos dimos cuenta de que el que manda las notificaciones no es el portal sino la API, y que el correo es asíncrono: la API no se queda esperando a que el director lea el mensaje.

El ArchiMate fue el que más nos costó, porque no muestra ni orden ni tiempo, solo qué depende de qué. Lo útil fue seguir una línea de abajo hacia arriba: el servidor de la universidad aloja el portal y la API, y estos son los que sostienen el proceso de negocio. Con eso se nota algo que en los otros dos no se ve: el correo institucional es el único elemento que no está en nuestro servidor, y aun así todos los cambios de estado dependen de él para avisar. Si el correo se cae, el proceso sigue funcionando pero nadie se entera.

En resumen, cada diagrama respondió una pregunta distinta. El BPMN, cómo fluye el trámite entre las personas. La secuencia, cómo se hablan las piezas de software para cumplir cada paso. El ArchiMate, dónde vive todo eso y de qué depende. Ninguno alcanza solo: las tareas del carril "InvestigaPB" del BPMN son los mensajes de la secuencia, y los participantes de la secuencia son los componentes y nodos del ArchiMate. De hecho, al cruzar los tres tuvimos que corregir nombres para que el portal, la API y los estados se llamaran igual en todos.
