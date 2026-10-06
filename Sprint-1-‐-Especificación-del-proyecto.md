# Sprint Planning - 1º Sprint.

## Objetivo del Sprint (Sprint Goal)

En este _Sprint_ queremos establecer la organización del equipo asignando los roles y canales de comunicación, y redactar la especificación completa del proyecto 2030. 

El objetivo final de esto esto es alcanzar con éxito la primera entrega evaluable.

## Participantes

- Isaura Silva -> Rol: Creative Director (Sur)
- Marcos Poza Calvo -> Rol: Product Owner (Norte)
- Carla López Priego -> Rol: Experta en Git (Este)
- Claudia Herce Sánchez -> Rol: Scrum Master (Este)
- Lucía Gimenez García -> Rol: Research Lead (Oeste)
- Maria del Carmen Granados Villa -> Rol: Team Advocate (Sur)

## Decisiones clave tomadas

- Repartidos los roles Scrum obligatorios (Scrum Master, Product Owner, Team Advocate , Experta en Git) y dos adicionales (Creative Director, Research Lead) para que la carga del sprint quede bien repartida. Varias personas del grupo podrían haber asumido más de un rol, pero se optó por asignar a cada persona aquel con el que más iba a aprender. 
- Canal de comunicación: WhatsApp para comunicación instantánea y dudas urgentes, Discrod para realizar las reuniones Scrum (Sprint Planning, Review y Retrospective) y reuniones presenciales semanales para la toma de decisión en el desarrollo del proyecto.
- Reparto de tareas del sprint entre los 6 integrantes (se puede observar en el tablero del proyecto).

## Entregable esperado

Documento de especificación del proyecto PrioritarIA ("Sprint 2: Entrega Desafíos Éticos de la IA", máximo 2 páginas sin contar imágenes ni referencias), en PDF subido al repositorio de GitHub y enlazado al Foro de Entregas. Al superar el límite de espacio, el resto de apartados se presentan en los apéndices en PDF adjuntos ("Anexo - Definición del proyecto 2030 v2.0", "Anexo: Mock-ups", "Anexo - Explicabilidad" y "Anexo - Personalización"), junto a la grabación de la mini-deliberación democrática en formato de audio.

## Riesgos para el sprint

- Poco margen de tiempo, ya que el sprint comenzó antes de que repartiérmos las tareas entre el equipo.
- Al especificar el sistema de triaje/priorización, pueden surgir desacuerdos éticos dentro del propio grupo sobre qué casos deberían considerarse más urgentes (tendremos que dejar claro cómo resolveremos esos desacuerdos si surgen durante el sprint).

# Sprint Review - 1º Sprint.

## Qué se entregó

- Documento principal de especificación: "Sprint 1 - PrioritarIA".
- Apéndice A: "Definición del proyecto 2030 de PrioritarIA" (especificación
  completa: foco, uso de IA, actores, originalidad, riesgos y 6 referencias).
- Apéndice B: "Lluvia de Ideas y Selección del Proyecto 2030" (registro de las 12 ideas generadas y justificación de la elección final).

## Feedback recibido (pitch y debate)

### 1. Feedback sobre la Presentación y Exposición oral (Pitch)
* **Formato de las Diapositivas:** Simplificar las diapositivas reduciendo la cantidad de texto. Las diapositivas deben funcionar como un apoyo visual claro e intuitivo para el público y la audiencia, y no como un guion de lectura para nosotros mismos.
* **Técnica de Exposición:**
  * **Carla (Experta Git):** Mantener un ritmo de habla más pausado y controlado para facilitar la comprensión de los conceptos técnicos y regulatorios complejos.
  * **Carmen (Team Advocate):** Mantener un mayor contacto visual directo con el público, evitando mirar fijamente las diapositivas o la pantalla.

---

### 2. Feedback del Debate (Ataque y Defensa)

* **Métricas de evaluación y Limpieza de datos:**
  * *Incoherencia cometida:* Se justificó el buen funcionamiento basándonos únicamente en que "el humano es el responsable final".
  * *Punto a corregir en Sprint 2:* Debemos definir métricas algorítmicas objetivas como por ejemplo una precisión en el ranking de urgencia frente a auditorías, recall de vulnerabilidad extrema y ausencia de sesgos demográficos. Junto con implementar protocolos estrictos de limpieza y desesgado de los datos históricos para evitar replicar sesgos pasados.

* **Reordenación dinámica y Tiempo de espera:**
  * *Pregunta:* Riesgo de que una persona quede indefinidamente relegada si entran continuamente casos más urgentes.
  * *Respuesta/Corrección:* La fecha de solicitud debe actuar como un factor de envejecimiento en el algoritmo de scoring, de modo que el tiempo de espera incremente la puntuación de urgencia acumulada y evite la postergación indefinida de expedientes.

* **Función de la Supervisión Humana y Comparación entre Colas:**
  * *Incoherencia cometida:* Se afirmó que la persona supervisora no revisaría todos los casos y que comparar becas escolares con desahucios era un "error".
  * *Clarificación:* PrioritarIA **mantiene colas separadas y aisladas por cada programa de ayuda** (vivienda, becas comedor, etc.) justamente para no comparar directamente necesidades heterogéneas. La supervisión humana actúa mediante explicabilidad visual de la puntuación en cada cola individual, aplicando la regla de *abstención algorítmica* (revisión humana obligatoria) cuando el modelo presente un alto margen de incertidumbre.

* **Transparencia, Reclamaciones y Asistencia a la Ciudadanía:**
  * *Incoherencias en el debate:* Se dijo erróneamente que "la ciudadanía no verá cómo funciona el sistema" y que solo se daría explicación "bajo reclamación".
  * *Punto a corregir bajo la Ley de IA (AI Act):* Al ser un sistema de **Alto Riesgo**, la transparencia es un requisito legal explícito. Las familias afectadas tienen **derecho legal a recibir una explicación comprensible** del motivo de su posición en la lista.
  * *Brecha digital y "Gaming":* Se adoptará la sugerencia de ofrecer servicios de mediación y soporte presencial en los Servicios Sociales para la cumplimentación de solicitudes, garantizando la equidad para familias sin recursos o conocimientos técnicos.


# Sprint Retrospective - 1º Sprint.

## Qué funcionó bien

- La lluvia de ideas se documentó de forma estructurada, dando una base sólida y bien justificada para elegir PrioritarIA frente a otras propuestas.
- El reparto de roles Scrum y los dos roles adicionales permitió avanzar en paralelo en varias secciones de la especificación.
- Buen nivel de referencias (7 en total).

## Qué se puede mejorar

- Falta de organización de cara a la fecha de entrega.
- La comunicación a la hora de realizar tareas de forma paralela para no solaparse y tomar decisiones sobre el proyecto de forma grupal.

## Acciones concretas para el Sprint 2

1. Antes de dar por cerrado un documento de entrega, hacer una revisión de los puntos a completar del marco (una persona distinta debe mirar lo redactado para cada sección).
2. Mantener la wiki y los PDFs sincronizados en los datos que aparecen en ambos sitios.
3. Dejar el último día antes de la entrega como repaso general de los documentos a entregar.
4. Fijar checkpoints cortos cada 2-3 días en el grupo para que las decisiones importantes del proyecto se tomen de forma conjunta y no de forma aislada.

# Declaración de Contribuciones - 1º Sprint

- Lucía (Research Lead): búsqueda de referencias, casos de uso (BOSCO, SyRI) e investigación.
- Isaura (Creative Director): redacción de la sección de integrantes del grupo y y apoyo en la revisión y organización de los apéndices.
- Carmen (Team Advocate): aportación principal en la redacción de la especificación del proyecto y líderazgo en la sesión de lluvia de ideas.
- Marcos (Product Owner): definición central del producto y aportación en la redacción de la especificación del proyecto.
- Claudia (Scrum Master): participación en la redacción del documento entregable, realización de la presentación y revisión del marco de trabajo.
- Carla (Experta Git): creación del respositorio, estructura de carpetas, gestión de la Wiki y el tablero.


# AI Log - 1º Sprint

### Entrada 1
- Fecha: 27/09/2026
- Herramienta: Claude
- Usado por: Carmen Granados
- Prompt: Le expliqué el contexto del proyecto y después de mencionar algunos riesgos éticos le pregunté si nos podíamos haber dejado alguno.
- Output: El me propuso más riegos éticos.
- ¿Cómo se usó? / ¿qué se cambió?: Me ayudó a ver algunos riegos que yo no había tenido en cuenta y a mejorar o replantearme otros que si había sabido ver yo.
- Crítica al output: Me ha dado un output muy completo y ha entendido bastante bien de lo que iba el proyecto, por lo que me ha servido bastante para completar el trabajo. 
- Enlace al log: https://claude.ai/share/9cdfcf54-9e02-4fb1-ae7a-cc2ca9efc552


