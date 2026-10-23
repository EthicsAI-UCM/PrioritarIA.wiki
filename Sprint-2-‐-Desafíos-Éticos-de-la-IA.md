# Sprint Planning - 2º Sprint.

## Objetivo del Sprint (Sprint Goal)

En este _Sprint_ queremos mejorar la especificación de PrioritarIA para cerrar las críticas recibidas en el debate del Sprint 1. Además, abordaremos en profundidad los desafíos éticos requeridos en la asignatura: analizar el impacto del sistema en escenarios a gran escala, reflexionar sobre las posturas "macro" frente a la IA (aceleracionistas, safetyistas y escépticos), fijar los límites de la personalización y evaluar la robustez del modelo mediante 10 casos límite y pruebas de jailbreak. Finalmente, bajaremos a la tierra el diseño del sistema mediante esquemas de arquitectura, prototipos de interfaz (GUI low-fi) y diagramas de explicabilidad en capas dirigidos tanto a la ciudadanía como a los reguladores.

El objetivo final es asegurar que todo quede bien documentado y justificado con el rigor ético y técnico que exige el proyecto.

## Participantes

* **Marcos Poza Calvo** - Product Owner *(NSEO: Norte)*
* **Claudia Herce Sánchez** - Scrum Master *(NSEO: Este)*
* **Maria del Carmen Granados Villa** - Team Advocate *(NSEO: Sur)*
* **Carla López Priego** - Experta en Git *(NSEO: Este)*
* **Lucía Gimenez García** - Research Lead *(NSEO: Oeste)*
* **Isaura Silva** - Creative Director *(NSEO: Sur)*

## Decisiones clave tomadas

- Establecer un protocolo de seguimiento activo mediante revisiones periódicas cada 3 días en el tablero Kanban, supervisado por Carla y Claudia (Este), para garantizar un avance progresivo y evitar cuellos de botella en la entrega final.
- Mantener los mismos roles Scrum respecto al Sprint 1 ya que nos llevaron a un buen desempeño en la primera entrega.

## Entregable esperado

Documento de especificación del proyecto PrioritarIA ("Sprint 2: Entrega Desafíos Éticos de la IA", máximo 2 páginas), en PDF subido al repositorio de GitHub y enlazado al Foro de Entregas. El resto de apartados se presentan en los apéndices en PDF adjuntos (Apéndices A a G: Definición del proyecto 2030 v2.0, Mock-ups y Arquitectura, Personalización, Explicabilidad en capas, Reflexión posturas macro, Robustez y casos límite, y Análisis de riesgos a gran escala).

## Riesgos para el sprint

- Elevado volumen de material complementario y diagramas visuales a desarrollar en dos semanas.


# Sprint Review - 2º Sprint.

## Qué se entregó

- Documento principal: "Sprint 2 - Desafíos Éticos de la IA v1.0" (máx. 2 páginas).
- Apéndice A: "Anexo - Definición del proyecto 2030 v2.0" (revisada tras el debate del Sprint 1).
- Apéndice B: "Anexo - Mock-ups y Arquitectura v1.0".
- Apéndice C: "Anexo - Personalización v1.0".
- Apéndice D: "Anexo - Explicabilidad en capas v1.0" (nivel ciudadano y nivel regulador/auditoría).
- Apéndice E: "Anexo - Reflexión posturas macro v1.0".
- Apéndice F: "Anexo - Robustez y casos límite v1.0".
- Apéndice G: "Anexo - Análisis de riesgos a gran escala v1.0".

## Feedback recibido (pitch y debate)

### 1. Feedback sobre la Presentación y Exposición oral (Pitch)

* **Formato de las Diapositivas:** Esta vez no hemos recibido críticas negativas sobre las diapositivas.
* **Técnica de Exposición:**
  * **Lucía (Research Lead) y Marcos (Product Owner):** El profesor nos indicó que debíamos mirar menos la pantalla durante la presentación y controlar mejor el contenido de las partes correspondientes a cada uno para mantener un contacto visual continuo y exclusivo con el público.

---

### 2. Feedback del Debate (Ataque y Defensa)

* **Reutilización de datos e independencia de colas:**
  * **Pregunta:** ¿Se reutiliza la información entre programas o existe un perfil universal por ciudadano? ¿Cómo se evita que una solicitud afecte a otra?
  * **Respuesta:** Las colas son estrictamente independientes y la resolución de una ayuda no condiciona la adjudicación de las demás. La reutilización se limita a datos objetivos y oficiales ya aportados por el ciudadano para evitarle duplicar trámites.

* **Doble firma y criterios para detectar casos "dudosos":**
  * **Pregunta:** ¿En qué casos se exige exactamente la segunda firma y quién decide que un caso es dudoso?
  * **Respuesta:** La IA deriva obligatoriamente el caso a supervisión humana cuando detecta alta incertidumbre o anomalías como saltos destacables en las colas. Realizaremos muestreos mensuales de auditoría sobre los resultados para que el sistema aprenda a catalogar errores y aciertos.

* **Inalterabilidad de datos y visualización del ranking:**
  * **Pregunta:** ¿Cómo se evita que el ciudadano intente manipular el sistema al ver su posición exacta en el ranking?
  * **Punto a corregir en Sprint 3:** Los datos evaluados provienen de fuentes oficiales que no pueden ser manipulados. No obstante, para evitar conductas de ajuste o ansiedad, en el Sprint 3 sustituiremos la visualización de la posición numérica exacta por un nivel de riesgo/urgencia categorizado.

* **Mecanismos de reparación y compensación retroactiva:**
  * **Incoherencia cometida:** No se había previsto cómo compensar a una familia afectada por un retraso algorítmico o un error de duplicidad.
  * **Punto a corregir en Sprint 3:** Planteamos incorporar un canal de reclamación con reparación o compensación administrativa/económica externa a través de los servicios de atención ciudadana, evitando alterar el ranking retroactivamente para no perjudicar a otros solicitantes.

* **Consistencia del modelo técnico (ML vs. Árboles de decisión):**
  * **Incoherencia en la documentación:** Discrepancia entre anexos que mencionaban ajuste de pesos por entrenamiento y la sección de explicabilidad que definía un sistema híbrido determinista con árboles de decisión.
  * **Aclaración:** El modelo ajusta sus pesos mediante aprendizaje a partir de los datos, pero es estrictamente determinista en la asignación final de la posición.

* **Prevalencia de la decisión humana y trazabilidad:**
  * **Pregunta:** ¿Qué decisión prevalece si la IA y el humano no coinciden y cómo afecta a la objetividad y explicabilidad?
  * **Respuesta:** Prevalece la recomendación del modelo en casos estándar y el criterio humano en casos de duda. Para garantizar la explicabilidad, cuando un trabajador social modifica manualmente la lista, el sistema le obliga a registrar la justificación motivada de su decisión.

* **Vía rápida de emergencia y prevención del uso fraudulento:**
  * **Pregunta:** ¿Cómo evitar que los usuarios marquen masivamente la casilla de riesgo de emergencia para saltarse la cola algorítmica y qué ocurre si mienten?
  * **Respuesta:** Marcar la casilla de emergencia deriva la solicitud fuera del algoritmo para una atención social directa e inmediata. El uso engañoso o fraudulento de esta casilla conllevará sanciones administrativas para el usuario.


# Sprint Retrospective - 2º Sprint.

## Qué funcionó bien

- En la redacción de la Especificación V2 se solucionaron todas las críticas recibidas en el debate del Sprint 1 (explicabilidad activa al ciudadano, separación estrica de colas).
- Mantenimiento actualizado y gradual del repositorio de GitHub y la Wiki del proyecto.
- Reparto de tareas equitativo y acorde al rol de cada integrante del equipo.
- Consenso y toma de decisiones conjunta en las reuniones diarias para avanzar en el proyecto.

## Qué se puede mejorar

- Documentar y registrar las ideas y observaciones comentadas en las reuniones para evitar que se olviden y asegurar que todo el equipo las tenga presentes al realizar sus tareas.
- Aplicar estrictamente el límite de tiempo en la revisión de tareas para evitar que el exceso de perfeccionismo bloquee nuestro avance.

## Acciones concretas para el Sprint 3

- **Cuaderno/Documento centralizado de notas de reunión:** Crear y mantener un documento compartido donde podamos registrar las ideas clave y observaciones de cada reunión diaria para que todos podamos consultarla cuando necesitemos.
- **Tiempo límite en las revisiones:** Fijar un límite estricto de máximo 15 minutos por persona para la revisión de cada tarea entregada, evitando el exceso de perfeccionismo y asegurando que las tareas se realicen a buen ritmo.
- **Planificación anticipada de actividades externas:** Planificar con al menos una semana de antelación cualquier colaboración con personas ajenas al equipo y la clase para entrevistas o mini-deliberaciones, fijando las fechas desde el Sprint Planning.
- **Creación de rama y plantilla para el Sprint 3:** Configurar desde el día 1 la carpeta `/sprint3/` en GitHub y definir la plantilla del documento de 2 páginas para que cada integrante integre su parte de forma continua y sin prisas de última hora.

# Declaración de Contribuciones - 2º Sprint

- Lucía (Research Lead): diseño del esquema de arquitectura del sistema y desarrollo de los prototipos low-fi de la GUI municipal.
- Isaura (Creative Director): análisis de riesgos a gran escala y evaluación de impacto social en millones de usuarios.
- Carmen (Team Advocate): redacción de la Especificación V2 del proyecto (incorporando las correcciones del debate del Sprint 1) y análisis de las posturas macro (Aceleracionistas, Safetyistas y Escépticos).
- Marcos (Product Owner): definición de las pruebas de robustez (10 casos límite y respuestas frente a jailbreaks), preparación del soporte visual para la presentación (Pitch) y coordinación general del documento de entrega.
- Claudia Herce Sánchez (Scrum Master): diseño del diagrama de explicabilidad en capas (enfoque Ciudadano/Familias), análisis del bloque de personalización y sus límites éticos, y seguimiento de las metodologías ágiles del equipo.
- Carla López Priego (Experta Git): diseño del diagrama de explicabilidad en capas (enfoque Regulador/AESIA/Auditoría), gestión y organización de la carpeta `/Sprint 2/` en GitHub, mantenimiento de la Wiki (Sprint Planning, Review y Retrospective), gestión del tablero Kanban y consolidación del AI Log.

**Trabajo colaborativo del equipo:**
Asimismo, la totalidad del equipo ha participado de forma conjunta en la redacción y síntesis del documento principal resumen del Sprint 2 (PDF de 2 páginas).

# AI Log - 2º Sprint

### Entrada 1
- Fecha: 06/10/2026
- Herramienta: ChatGPT
- Usado por: Lucía 
- Prompt: Hola, he escrito esto sobre mi proyecto: "..." . hazme o bien una imagen para cada uno o bien algo que pueda copiar y pegar
- Output: 
<img width="850" height="731" alt="image" src="https://github.com/user-attachments/assets/1c2c9cc2-089d-4f75-812a-dd765d5f820d" />

- ¿Cómo se usó? / ¿qué se cambió?: se usó la imagen para el anexo del mock-up.
- Crítica al output: no se ve del todo bien el detalle, pero sirve para un prototipo base simple.
- Enlace al log: https://chatgpt.com/share/6ac6543a-b62c-83eb-8766-52c7ae1aa53b

### Entrada 2
- Fecha: 11/10/2026
- Herramienta: Claude
- Usado por: Marcos
- Prompt: le pasamos el enunciado del Sprint 2, nuestros anexos del Sprint 1 y 2 y el repositorio de GitHub, y le pedimos que revisara que la entrega estaba completa frente a lo que pide el enunciado, que detectara posibles fallos o incoherencias entre documentos
- Output: una lista de lo que faltaba por hacer y subir, incoherencias entre anexos, erratas, etc. 
- ¿Cómo se usó? / ¿qué se cambió?: usamos la revisión como checklist para cerrar lo pendiente y corregir las incoherencias. 
- Crítica al output: fue útil para detectar fallos que no habíamos visto entre documentos escritos por distintas personas. Aun así, algunos mecanismos propuestos (doble firma, congelación de pesos) son ideas nuestras sin validar con trabajadores sociales reales, y parte de la redacción había que ajustarla para que no sonara a IA.