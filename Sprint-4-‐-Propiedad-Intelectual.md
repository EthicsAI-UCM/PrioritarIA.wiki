# Sprint Planning - 4º Sprint.

## Objetivo del Sprint (Sprint Goal)

En este Sprint abordaremos la estrategia completa de **Propiedad Intelectual (PI), Licenciamiento y Modelos de Negocio basados en Software Libre** para nuestro sistema PrioritarIA, combinándola con la mejora del proyecto ante las críticas y objeciones que recibimos durante el debate del Sprint 3. 

Específicamente, estructuraremos un mapa de licencias para cada componente del sistema (código, datos, modelo y documentación) garantizando la presencia justificada de software libre, analizando incompatibilidades y subiendo el archivo `LICENSE` formal al repositorio de GitHub. Definiremos y evaluaremos modelos de negocio orientados a Administraciones Públicas compatibles con nuestra licencia, analizando riesgos de *lock-in* y gobernanza comunitaria. Asimismo, completaremos la estrategia de PI cubriendo el **Inventario de Activos y Titularidades (Software Bill of Materials - Software BOM)** y la adecuación de los **Estándares Comunitarios de GitHub (GitHub Community Standards)** mediante la incorporación de ficheros de gobernanza (`CODE_OF_CONDUCT.MD`, `CONTRIBUTING.MD`, `LICENSE`, etc.). 

Finalmente, crearemos un apéndice específico de respuesta para justificar la postura del equipo ante los puntos débiles identificados en el debate del Sprint 3 (sesgo de automatización, muestras pequeñas en municipios de menor población, compensación patrimonial y tratamiento de variables indirectas).

El objetivo final es consolidar una solución éticamente gobernada, legalmente blindada en materia de propiedad intelectual y plenamente preparada para su licenciamiento y despliegue en el sector público.

## Participantes

- **Marcos Poza Calvo** - Product Owner *(NSEO: Norte)*
- **Claudia Herce Sánchez** - Scrum Master *(NSEO: Este)*
- **Maria del Carmen Granados Villa** - Team Advocate *(NSEO: Sur)*
- **Carla López Priego** - Experta en Git *(NSEO: Norte)*
- **Lucía Gimenez García** - Research Lead *(NSEO: Oeste)*
- **Isaura Silva** - Creative Director *(NSEO: Este)*

## Decisiones clave tomadas

- **Gestión del time-boxing estricto:** Aplicar la medida acordada en la retrospectiva del Sprint 3 para limitar las discusiones sobre licencias e incompatibilidades jurídicas a un máximo de 20 minutos por reunión, delegando la decisión ejecutiva en Lucía (Research Lead) y Carmen (Team Advocate) en caso de discrepancia.
- **Congelación de entregables y formato 48 horas antes:** Cerrar la redacción del documento principal (máx. 2 páginas) y apéndices el viernes 6 de noviembre, reservando el fin de semana para revisión cruzada de estilo, comprobación de referencias y enlaces públicos de logs de IA.
- **Elección de los dos aspectos adicionales de Propiedad Intelectual:** 
  1. *Inventario de activos y titularidades (Software Bill of Materials - Software BOM)*, por ser imprescindible para auditar librerías, modelos (XGBoost / TensorFlow Lattice) y dependencias en un sistema público de alto riesgo.
  2. *GitHub Community Standards*, para cumplir con los estándares de gobernanza, conducta y contribución abierta del repositorio.
- **Proceso gradual de commits en Git:** Garantizar que Carla (Experta Git) supervise subidas progresivas a lo largo de las dos semanas en la carpeta `/sprint4/` para evitar integraciones masivas a última hora.

## Entregable esperado

Documento principal de síntesis del proyecto PrioritarIA ("Sprint 4: Propiedad Intelectual, Licenciamiento y Modelo de Negocio", máximo 2 páginas en formato PDF), subido al repositorio de GitHub y enlazado al Foro de Entregas. La especificación detallada se organizará en los siguientes apéndices PDF adjuntos:
- **Apéndice A (v4.0):** Definición del proyecto revisada y blindada tras las críticas del debate del Sprint 3.
- **Apéndice H (v1.0):** Estudio de Licenciamiento, Incompatibilidades y Licencia de Código Libre elegida (con archivo `LICENSE` en la raíz de GitHub).
- **Apéndice I (v1.0):** Modelos de Negocio en Software Libre, evaluación de alternativas y análisis de *lock-in* / gobernanza.
- **Apéndice J (v1.0):** Bill of Materials (Software BOM) e Inventario de Activos de Propiedad Intelectual.
- **Apéndice K (v1.0):** Estándares Comunitarios de GitHub (*Community Standards*) y políticas de contribución pública.

## Riesgos para el sprint

- **Complejidad jurídica en compatibilidad de licencias:** Analizar licencias Copyleft (GPL/AGPL) frente a licencias Permisivas (MIT/Apache 2.0) e identificar posibles incompatibilidades con librerías de terceros (ej. TensorFlow, XGBoost, SHAP) en el entorno de la Administración Pública.
- **Ajuste estricto de la extensión:** Condensar la síntesis de licenciamiento, modelo de negocio, BOM y blindaje del debate del Sprint 3 en el límite infranqueable de 2 páginas del documento principal.


# Sprint Review - 4º Sprint.

## Qué se entregó

- Documento principal de resumen: “Especificación v4.0 - Propiedad Intelectual, Licenciamiento y Modelo de Negocio” (máx. 2 páginas en PDF).
- Apéndice A (v4.0): “Anexo - Definición del proyecto 2030 v4.0” (actualizado con el blindaje del debate del Sprint 3).
- Apéndice B - Componentes y sus Licencias v1.0 
- Apéndice C - Modelos de Negocio en Software Libre v1.0 
- Apéndice D - Marcas y Naming v1.0 
- Apéndice E - Protocolo de Respuesta a reclamaciones v1.0 
- Actualizados a v2.0: tabla de riesgos, líneas rojas, emergencias, rendición de 
cuentas y reparación, usuarios, sesgos y colectivos afectados, plausibilidad.
- Actualizados a v3.0: análisis de riesgos a gran escala, explicabilidad en capas, 
personalización, robustez y casos límite 
- Archivo `LICENSE` alojado en la raíz del repositorio de GitHub.
- Ficheros comunitarios de GitHub (`CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `SECURITY.md`, etc.).


## Feedback recibido (pitch y debate)

`[PENDIENTE — Se rellenará tras la presentación y debate del Sprint 4]`


# Sprint Retrospective - 4º Sprint.

## Qué funcionó bien

- El cumplimiento del time-boxing de 20 minutos para debates teóricos sobre licencias permitió tomar decisiones ágiles sin encallarse en aspectos jurídicos complejos.
- La congelación del formato 48 horas antes de la entrega facilitó una revisión pausada de las referencias, hipervínculos de IA y estilo del documento de 2 páginas.
- La organización previa de la carpeta `/sprint4/` y los archivos de Community Standards desde el inicio del sprint facilitó una integración en Git progresiva.

## Qué se puede mejorar

- Mejorar la distribución interna del estudio de licencias de terceros para evitar vacíos al rellenar la tabla del Software BOM.
- Asegurar la práctica del pitch con cronómetro con más tiempo de antelación para ajustar el contacto visual y la fluidez del equipo.

## Acciones concretas para el próximo Sprint

- Mantener la regla de congelación de entregables 48 horas antes de la fecha límite.
- Continuar con el seguimiento en el tablero Kanban y las subidas graduales supervisadas por la Experta Git.


# Declaración de Contribuciones - 4º Sprint

- **Lucía (Research Lead):** Análisis y desarrollo de marcas y naming (propuesta de nombre, logotipo, búsqueda exploratoria de colisiones en registros de propiedad industrial y guía mínima de uso de marca), y participación en el blindaje conceptual tras el debate del Sprint 3.
- **Isaura (Creative Director):** Diseño del protocolo y flujo de respuesta a reclamaciones (takedown) por derechos de autor, marcas o patentes (tiempos de respuesta, comunicación con la persona reclamante y mecanismo de retirada rápida de materiales).
- **Carmen (Team Advocate):** Diseño de la presentación (Pitch) para la defensa del Sprint 4, redacción de la Especificación v4.0 del proyecto (documento principal de 2 páginas y blindaje del Apéndice A) y coordinación del bienestar del equipo.
- **Marcos (Product Owner):** Redacción del Apéndice I, "Modelos de Negocio en Software Libre y Análisis de Lock-In": elección del modelo de servicios y soporte sobre el código con licencia EUPL-1.2, comparación con tres modelos descartados (open core, doble licencia y SaaS gestionado), análisis de riesgos de lock-in y de conflicto con la comunidad, y límites éticos del modelo de negocio.
- **Claudia (Scrum Master):** Especificación de los componentes del proyecto (código, datos, modelo y documentación), definición y justificación de sus respectivas licencias, análisis de incompatibilidades jurídicas y facilitación de la metodología Scrum.
- **Carla (Experta Git):** Diseño de la presentación (Pitch) para la defensa del Sprint 4, gestión y estructuración de la carpeta `/sprint4/`, auditoría de subidas progresivas en GitHub y actualización de la Wiki (Planning, Review y Retrospective).

**Trabajo colaborativo del equipo:**
Asimismo, la totalidad del equipo participó conjuntamente en la síntesis del documento principal de 2 páginas y en la preparación de las defensas para el debate.


# AI Log - 4º Sprint

### Entrada 1
- **Fecha:** 04/11/2026
- **Herramienta:** ChatGPT 
- **Usado por:** Lucía 
- **Prompt:** "Hola, quiero que me crees una imagen que me sirva de logo/marca para este trabajo cuyo nombre de la empresa es PrioritarIA. Te paso lo que quiero que tenga: " [Aquí enlacé el texto del apartado 3 sobre la descripción de cómo queríamos el logo]
- **Output:**  La imagen creada del logo.
- **¿Cómo se usó? / ¿qué se cambió?:** Se utilizó para la creación de la imagen del logo de PrioritarIA.
- **Enlace al log:** https://chatgpt.com/c/6aeb97e9-a664-83ed-bc13-eecc3a40db5c

### Entrada 2
- **Fecha:** 06/11/2026
- **Herramienta:** Claude 
- **Usado por:** Carmen 
- **Prompt:** Necesito que me hagas una tabla que para dejar clara la rendición de cuentas de nuestro proyecto prioritarIA, en una imagen sencilla y corporativa.
//
Esto es lo que quiero que tenga: 
Origen: Fallo del sistema: el producto no cumple sus especificaciones (cálculo erróneo, prueba de invarianza que falla). Error del personal: modificación indebida o confirmación sin criterio. Criterio o baremo mal fijado. Dato erróneo procedente de otra administración
Responde ante la persona: ayuntamiento (a todo)
Quién corrige y asume el coste final: Proveedor: corrige el fallo y responde ante el ayuntamiento según el contrato. Ayuntamiento, con la responsabilidad disciplinaria individual que corresponda. Órgano municipal que aprobó el baremo. Administración de origen: debe rectificar el dato
- **Output:**  La imagen creada de la tabla.
- **¿Cómo se usó? / ¿qué se cambió?:** Se utilizó para la creación de la imagen de una tabla para explicar de forma visual más clara una idea para corregir algunas cosas debatidas en el sprint anterior.
- **Enlace al log:** https://claude.ai/share/1b1be8b6-d46f-4987-98a6-277612146217