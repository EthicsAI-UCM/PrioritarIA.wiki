# Sprint Planning - 3º Sprint.

## Objetivo del Sprint (Sprint Goal)

En este Sprint abordaremos en profundidad las implicaciones sociales del sistema PrioritarIA para el reordenamiento de listas de espera en servicios públicos. A partir de las críticas recibidas en el debate del Sprint 2, blindaremos el proyecto respondiendo a todas las objeciones y justificando los cambios en la especificación. Analizaremos los riesgos y límites del sistema mediante una matriz de riesgos (mínimo 8), evaluación de plausibilidad técnica (horizonte 2030), definición de líneas rojas, protocolos de parada de emergencia y un canal integral de rendición de cuentas y reclamaciones. Asimismo, especificaremos los perfiles de usuarios y afectados, identificando colectivos vulnerables, situaciones de interseccionalidad y posibles fuentes de sesgo (en datos, modelo, producto y equipo), estableciendo compromisos de diseño claros y métricas de equidad para minimizar el impacto en colectivos en situación de desigualdad.

El objetivo final es asegurar una especificación socialmente justa, técnicamente viable para 2030 y plenamente alineada con la gobernanza ética de algoritmos públicos.

## Participantes

* **Marcos Poza Calvo** - Product Owner *(NSEO: Norte)*
* **Claudia Herce Sánchez** - Scrum Master *(NSEO: Este)*
* **Maria del Carmen Granados Villa** - Team Advocate *(NSEO: Sur)*
* **Carla López Priego** - Experta en Git *(NSEO: Norte)*
* **Lucía Gimenez García** - Research Lead *(NSEO: Oeste)*
* **Isaura Silva** - Creative Director *(NSEO: Este)*

## Decisiones clave tomadas

- Mantener un seguimiento estricto en el tablero Kanban con revisiones cada 3 días supervisadas por Carla y Claudia para asegurar entregas graduales y evitar embotellamientos al final del ciclo.
- Crear un borrador compartido de notas diarias para aplicar directamente las acciones de mejora acordadas en la retrospectiva del Sprint 2.
- Tener un número más elevado de reuniones grupales para que todos los miembros del equipo sigan de forma lineal el desarrollo del proyecto.

## Entregable esperado

Documento principal de síntesis del proyecto PrioritarIA ("Sprint 3: Implicaciones Sociales de la IA", máximo 2 páginas), en formato PDF subido al repositorio de GitHub y enlazado al Foro de Entregas. El resto de especificaciones detalladas se organizarán en los apéndices PDF adjuntos: A (Definición del proyecto 2030 v3.0), B (Tabla de Riesgos), C (Plausibilidad), D (Líneas Rojas), E (Emergencias), F (Rendición de cuentas y reparación) y G (Usuarios, Sesgos y Colectivos Afectados), además de los anexos actualizados a v2.0 (riesgos a gran escala, explicabilidad en capas, personalización y robustez y casos límite).

## Riesgos para el sprint

- Vamos a tener que tratar con teoria bastante compleja ya que tendremos que analizar la interseccionalidad y definir métricas de equidad cuantitativas/cualitativas en dos semanas.


# Sprint Review - 3º Sprint.

## Qué se entregó

- Documento principal de resumen: “Especificación v3.0” (máx. 2 páginas).
- Apéndice A: “Anexo - Definición del proyecto 2030 v3.0” (especificación revisada tras el debate del Sprint 2).
- Apéndice B: “Anexo - Tabla de Riesgos v1.0”.
- Apéndice C: “Anexo - Plausibilidad v1.0”.
- Apéndice D: “Anexo - Líneas Rojas v1.0”.
- Apéndice E: “Anexo - Emergencias v1.0”.
- Apéndice F: “Anexo - Rendición de cuentas y reparación v1.0”.
- Apéndice G: “Anexo - Usuarios, Sesgos y Colectivos Afectados v1.0”.
- Anexos actualizados a v2.0: “Anexo - Análisis de riesgos a gran escala”, “Anexo - Explicabilidad en capas”, “Anexo - Personalización” y “Anexo - Robustez y casos límite”.

## Feedback recibido (pitch y debate)

### 1. Feedback sobre la Presentación y Exposición oral (Pitch)
- **Claridad Estructurada:** Al repartir la articulación en tres bloques principales (supervisión humana, modelo transparente/determinista y protección ante el *gaming*) comunicamos de forma clara las garantías del sistema.
- **Técnica de Exposición e Integración Multilingüe:** La intervención en inglés por parte de Isaura (*Creative Director*) al abordar colectivos vulnerables aportó un valor diferencial a la presentación. 

### 2. Feedback del Debate (Ataque y Defensa)
- **Manipulación interna y abuso de poder por trabajadores públicos:**
  - *Pregunta:* ¿Cómo se evita que un trabajador beneficie a su círculo manipulando el orden de la lista?
  - *Respuesta:* Es altamente improbable debido al protocolo de doble firma obligatoria. Cualquier modificación del orden exige la selección de un motivo de catálogo cerrado (más texto libre) y el aval firmado de un segundo trabajador o coordinador. Toda la acción queda registrada de forma inmutable en el *audit log*.

- **Alcance del despliegue y personalización municipal:**
  - *Pregunta:* ¿Quién implementa el sistema en la web municipal y si existen versiones distintas por ayuntamiento?
  - *Respuesta:* PrioritarIA se distribuye como un software estandarizado que se integra mediante API en la sede electrónica o como aplicación independiente de los Servicios Sociales municipales. Se mantiene el núcleo determinista del producto para todos los ayuntamientos.

- **Sesgo de automatización (*Automation Bias*) y sobrecarga laboral:**
  - *Incoherencia:* Al exigir justificantes y segunda firma para *corregir* la IA, pero no exigir nada para *aceptar* la propuesta, se pone una traba al cambio que puede incentivar la aceptación masiva sin revisión por parte de trabajadores sobrecargados.
  - *Punto a corregir para Sprint 4:* La responsabilidad jurídica recae íntegramente en el trabajador que firma. No obstante, para mitigar la aceptación pasiva, el sistema bloquea la firma sin visualización previa del vector SHAP y programa auditorías aleatorias mensuales con métricas sobre la tasa de modificación de cada empleado.

- **Frecuencia de supervisión humana caso por caso:**
  - *Pregunta:* ¿Hay un trabajador comprobando caso por caso o solo se revisa periódicamente?
  - *Respuesta:* La propuesta del algoritmo es un dictamen no vinculante. Todas las resoluciones son firmadas por una persona. Los expedientes estándar sin dudas ni alertas reciben la conformidad técnica, mientras que las situaciones graves, saltos de posición o "casos dudosos" requieren una revisión humana completa e individualizada.

- **Reparación patrimonial y reincorporación tras errores algorítmicos:**
  - *Incoherencia:* Si un error provoca que una familia no reciba una ayuda (ej. vivienda) y se detecta meses después, ¿cómo se revierte sin perjudicar a los demás?
  - *Punto a corregir en Sprint 4:* No se promete la alteración retroactiva arbitraria de colas ya cerradas. Se activa la vía de **Responsabilidad Patrimonial de la Administración (Ley 40/2015)** mediante compensación económica o administrativa externa y la asignación prioritaria de oficio en la siguiente convocatoria, respetando la normativa de la prestación.

- **Asignación de costes y responsabilidad jurídica por fallos del sistema:**
  - *Pregunta:* Cuando el sistema comete un error grave con una familia, ¿quién asume la responsabilidad y los costes, el proveedor o el ayuntamiento?
  - *Respuesta:* Los costes y la responsabilidad jurídica corresponden al Ayuntamiento como órgano responsable de la actuación administrativa automatizada (Ley 40/2015). El proveedor tecnológico es responsable del correcto funcionamiento del software según las especificaciones y de subsanar los defectos técnicos identificados.

- **Sensibilidad de las métricas de equidad en municipios pequeños:**
  - *Limitación identificada:* La alerta automática de desviación de equidad se basa en muestras de al menos 30 expedientes. En ayuntamientos pequeños de menor población este umbral no se alcanza por convocatoria.
  - *Punto a corregir para Sprint 4:* Para municipios con bajo volumen de datos, las métricas de equidad no operarán aisladas por convocatoria local, sino agregando histórico o aplicando pruebas de equidad adaptadas a muestras pequeñas para evitar falsos positivos o falta de detección.

- **Control de variables proxy indirectas (Estilo, lenguaje y apellidos):**
  - *Pregunta:* Si se ocultan nacionalidad y zona, ¿qué ocurre con sesgos indirectos procedentes de la forma de hablar, escribir o los apellidos?
  - *Respuesta:* La seudonimización mediante *hash* no reversible elimina nombres y apellidos del motor de priorización. La forma de hablar no se captura en el formulario, y los campos de texto libre u observaciones **no entran en el cálculo del algoritmo**, utilizándose únicamente para la lectura visual del trabajador social.


# Sprint Retrospective - 3º Sprint.

## Qué funcionó bien

- Al crear el documento compartido de notas diarias aprobada en la retrospectiva del Sprint 2 evitamos pérdidas de información y pudimos trabajar todos de forma alineada.
- Al tener la estructura de la carpeta `/sprint3/` y la plantilla de 2 páginas desde el primer día, la integración continua fue más fácil y no tuvimos prisas de última hora.
- Las reuniones diarias cortas nos permitieron hacer un seguimiento lineal del proyecto sin dejar colgados a roles individuales.

## Qué se puede mejorar

- Estudiar al comienzo del sprint la complejidad de los temas a estudiar para evitar pérdidas de tiempo en las reuniones conjuntas.
- Tener en cuenta desde el primer momento la longitud de la que disopnemos para redactar los distintos puntos y no superar el límite marcado.

## Acciones concretas para el Sprint 4

- **Time-boxing estricto para debates teóricos:** Limitar los debates conceptuales en reuniones a un máximo de 20 minutos; si no llegamos a un consenso, Lucia y Carmen (Research Lead / Team Advocate) tomarán la decisión ejecutiva.
- **Congelación de formato 48 horas antes:** Dejar cerradas las tareas 2 días antes de la entrega final para dedicar las últimas 48 horas exclusivamente a la revisión cruzada de estilo y consistencia.
- **Ensayo general:** Realizar un ensayo del pitch con cronómetro.

# Declaración de Contribuciones - 3º Sprint

- **Lucía (Research Lead):** Análisis de usuarios, colectivos vulnerables e interseccionalidad, identificación de sesgos y definición de compromisos de diseño, y elaboración de la tabla de riesgos de distintos tipos (Apéndices B y G).
- **Isaura (Creative Director):** Diseño del marco de rendición de cuentas (canales de reclamación, revisión humana y mecanismos de reparación) (Apéndice F) y revisión de la entrega final del sprint.
- **Carmen (Team Advocate):** Definición de las líneas rojas del sistema (límites y prohibiciones estrictas) (Apéndice D), configuración de los roles del equipo para el Sprint 3.
- **Marcos (Product Owner):** Apoyo en la redacción de la especificación v3.0 (Apéndice A), gestión y priorización del backlog del sprint y revisión de coherencia entre anexos.
- **Claudia (Scrum Master):** Definición del protocolo de vía rápida y parada de emergencias (Apéndice E), diseño y preparación de la presentación (Pitch) para la exposición del Sprint 3, redacción de la especificación V3.0 del proyecto (Apéndice A), y supervisión de la metodología ágil del equipo.
- **Carla (Experta Git):** Redacción del estudio de plausibilidad y fragilidades del sistema, gestión de la carpeta `/sprint3/` y sus anexos en GitHub y actualización de la Wiki (Planning, Review y Retrospective).

**Trabajo colaborativo del equipo:**
Asimismo, la totalidad del equipo participará conjuntamente en la redacción y síntesis del documento principal del resumen del Sprint 3 y la preparación del debate correspondiente.


# AI Log - 3º Sprint

### Entrada 1
- **Fecha:** 24/10/2026
- **Herramienta:** ChatGPT
- **Usado por:** Lucía
- **Prompt:** "Hola, quiero que me crees una tabla que sea visual y que quepa en una hoja vertical A4, con los siguientes riesgos:" (aquí le pegué el texto que había escrito en el apartado 3 del Anexo - Tabla de Riesgos)
"Quiero que cada fila sea un riesgo y las columnas sean: nombre, descripción (tiene q ser muy breve), gravedad (baja, media, alta, critica) , probabilidad (baja, media, alta), prevención y contingencia.
Los conceptos en la tabla tienen que estar muy resumidos, ya que ya los explicamos bien en texto en el siguiente apartado."
- **Output:** La imagen de la tabla.
- **¿Cómo se usó? / ¿qué se cambió?:** La usé para el apartado 2 del Anexo - Tabla de Riesgos. Le pasé lo que yo había escrito en el apartado 3 (los riesgos especificados uno a uno con texto y con las columnas que quería que saliessen) y a raíz de esto me hizo una tabla más visual de los riesgos.
- **Crítica al output:** Tuve que mandarle varias correciones para que hiciese la tabla como yo la tenía pensada en mente. Al cuarto intento ya devolvió la imagen de la tabla que quería. Es útil esta herramienta para generación de imágenes ya que queda visualmente estético pero tiene la desventaja de que los fallos no se pueden corregir manualmente sino que hay que volver a pedirle al agente que genere la tabla desde el principio.
- **Enlace al log:** https://chatgpt.com/share/6adcdd40-1540-83ed-be0b-332c04e034b9