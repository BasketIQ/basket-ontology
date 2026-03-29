# Investigación profunda para crear una base de conocimiento de baloncesto para un club formativo y senior

## Principios de diseño de la base de conocimiento para IA

Una base de conocimiento (KB) útil para direcciones técnicas y entrenadores/as no es solo “un repositorio de PDFs”: funciona mejor si se organiza como un sistema vivo, con fuentes trazables, taxonomía estable (categorías/áreas), control de versiones y reglas claras de “qué se considera verdad operativa del club”. Esta idea encaja con estándares de gestión del conocimiento como entity["organization","ISO","international standards body"] (p. ej., ISO 30401, que define requisitos y guías para establecer y mejorar un sistema de gestión del conocimiento). citeturn28search0

**Recomendación de arquitectura para una IA de soporte**: priorizar un enfoque de recuperación con evidencias (RAG) frente a “entrenar” con textos completos sin control, porque facilita (a) dar respuestas con fuentes internas/externas citables y (b) gobernar actualizaciones sin reentrenos costosos. En marcos de gestión de riesgo de IA como el de entity["organization","NIST","us standards agency"] se insiste en documentar, comunicar y gestionar riesgos y efectos de sistemas de IA (funciones GOVERN/MAP/MEASURE/MANAGE y cultura de documentación de riesgos/impactos). citeturn32view2

**Licencias y derechos de uso** (crítico si queréis “alimentar” una KB): muchas fuentes del baloncesto (manuales, cursos, libros) tienen copyright y condiciones de reutilización. Incluso en portales oficiales, se explicita que no se puede duplicar o redistribuir contenido sin permiso (ejemplo: páginas de entity["organization","FIBA","international basketball federation"] incluyen avisos de “All rights reserved” y prohibiciones de duplicación/redistribución). citeturn8view0turn31view0  
Esto no impide usar fuentes; implica que, para una IA interna, suele ser más robusto **guardar referencias, extractos mínimos permitidos y resúmenes propios** (con trazabilidad) y usar la IA para recuperar y razonar con citas, no para “copiar” manuales completos.

**Datos personales y menores**: si la KB incluye fichas de jugadores/as (rendimiento, informes de scouting, vídeos, salud/lesiones, conducta) entráis de lleno en protección de datos. El RGPD (Reglamento (UE) 2016/679) establece que la protección de datos personales es un derecho fundamental, define el ámbito de aplicación sobre tratamientos automatizados y no automatizados en ficheros, y exige medidas técnicas/organizativas apropiadas. citeturn27view2

**Salvaguarda (safeguarding)**: al trabajar con cantera, además de seguridad física y protocolos, es recomendable integrar un módulo de “protección del menor y prevención/gestión de incidentes” en la KB. entity["organization","FIBA","international basketball federation"] ha publicado un “Safeguarding Toolkit” y un curso (SPOC) con guía práctica para crear marcos de protección: políticas y procedimientos, prevención, respuesta y reporte de incidentes, evaluación de riesgos y planes de salvaguarda adaptados. citeturn18view0turn18view2

**Si desplegáis la IA en la UE** (aunque sea interna): el marco regulatorio es cambiante. A nivel de gobernanza y calendario, la entity["organization","Unión Europea","political economic union"] indica que la AI Act entró en vigor el 1 de agosto de 2024 y será plenamente aplicable el 2 de agosto de 2026, con hitos intermedios (p. ej., obligaciones de alfabetización en IA desde febrero de 2025 y reglas para modelos GPAI desde agosto de 2025). citeturn28search2

## Formación por categorías y objetivos integrales

Para cubrir desde sub10 hasta sub18 y senior, lo más sólido es construir la KB sobre **marcos por etapas de desarrollo** (no solo por edad cronológica), y luego mapearlos a vuestras categorías federativas. Este enfoque está explícitamente recomendado por modelos de desarrollo de jugadores y consensos científicos, al recordar que la maduración es variable y el desarrollo no es lineal. citeturn29view0turn23view0turn2search0

### Fuentes troncales recomendadas para el bloque “formación”

**Manual WABC de Mini Básquetbol (en español)**  
El manual de mini-basket de entity["organization","WABC","world association of basketball coaches"] es especialmente valioso para sub10/sub12 porque ofrece:  
- Principios pedagógicos (diversión como foco; “ganar no debería ser el objetivo fundamental”) y criterios para mantener motivación. citeturn10view2  
- Orientaciones por rangos de edad (5–7, 8–9, 10–12) y por nivel de habilidad, insistiendo en juegos, desarrollo motor y evitar enseñanza excesivamente analítica en edades tempranas. citeturn10view2  
- Un banco amplio de **actividades divertidas para enseñar bote, tiro, pase y combinaciones**, además de reglas modificadas y formatos reducidos (3x3/4x4). citeturn7view0turn10view2

**Guía “USA Basketball Youth Development Guidebook” (currículo + ejercicios)**  
entity["organization","USA Basketball","national federation, united states"] publica un documento muy extenso (181 páginas) y altamente utilizable como “columna vertebral” de una KB, porque incluye:  
- Un currículo “robusto y progresivo” (Player Development Curriculum) pensado para jugadores, entrenadores, padres y administradores. citeturn5view0turn29view0  
- Un modelo basado en principios científicos de desarrollo a largo plazo (LTAD) atribuidos a Istvan Balyi y Richard Way; además, estructura por **cuatro niveles** (Introductory, Foundational, Advanced, Performance) según dominio de habilidades, no solo edad. citeturn29view0  
- Proporciones orientativas de **entrenamiento vs competición** por nivel (p. ej., 70/30 en etapas de aprendizaje; transición hacia 50/50 y luego 25/75 en niveles de rendimiento), útil para fijar “objetivos globales” por categoría sin obsesionarse con el resultado. citeturn29view0  
- Secciones aplicables a “mentalidad/cultura”: feedback positivo vs destructivo, establecimiento de expectativas de conducta, goal-setting individual y de equipo. citeturn29view0

**Framework for Player Development (Federación Sueca)**  
La entity["organization","Swedish Basketball Federation","national federation, sweden"] publicó un marco (U8–U19) basado en revisión de literatura, entrevistas y “best practices” (no como norma rígida, sino recurso implementable). Sus aportaciones clave para una KB de club son:  
- Divide el contenido de desarrollo en **4 áreas**: habilidades específicas de baloncesto, mentales, físicas y sociales, e incluye pedagogía/metodología. citeturn23view0  
- Enfatiza el “clima social” (relación jugadores–entrenadores–familias) y que un entorno de desarrollo sólido se caracteriza por entrenadores con conocimiento, habilidades pedagógicas y reflexión continua del liderazgo. citeturn23view0  
- Aporta recomendaciones explícitas (por ejemplo, juego multideporte, criterios de tiempo de juego por etapas, cautela con selección temprana y roles), con razonamiento de desarrollo no lineal y riesgo de lesiones/burnout si se actúa mal. citeturn23view0

**Consenso del entity["organization","Comité Olímpico Internacional","olympic governing body"] sobre desarrollo de atletas jóvenes (IOC 2015)**  
Es una “fuente marco” para respaldar decisiones del club sobre carga, especialización, salud y cultura. El consenso se plantea como recomendaciones para desarrollar atletas jóvenes sanos, resilientes y capaces, desde un enfoque basado en evidencia para el desarrollo juvenil. citeturn2search0

**Guías NBA/USA Basketball de participación, descanso y especialización**  
entity["sports_league","NBA","us pro basketball league"] y USA Basketball publican tablas prácticas sobre: duración de partidos y entrenos por edad, número de partidos/semana, límites máximos, días de descanso, meses/año en baloncesto organizado, y recomendación de **retrasar la especialización** (p. ej., desaconsejar especializarse antes de los 14; exponer beneficios del muestreo multideporte y alertar de sobrecarga). citeturn30view0

**Salud física base (actividad y fuerza) para integrar en “físico”**  
- entity["organization","Organización Mundial de la Salud","un health agency"] (OMS) recomienda para 5–17 años una media de 60 min/día de actividad moderada-vigorosa (principalmente aeróbica), y actividad vigorosa + fortalecimiento muscular/óseo al menos 3 días/semana. citeturn2search5turn2search29  
- La entity["organization","National Strength and Conditioning Association","strength conditioning association"] (NSCA) sostiene que el entrenamiento de fuerza en jóvenes, si está bien diseñado y supervisado, es relativamente seguro y puede aportar beneficios; ofrece consideraciones de diseño de programas. citeturn3search6

### Cómo traducir estas fuentes a objetivos por categoría (equivalencia práctica)

Para vuestra KB, conviene definir dos capas:  
**(A) “Etapa de desarrollo” (principios)** y **(B) “Categoría federativa” (operativa del club)**. La equivalencia aproximada se puede construir así:

- **Sub10**: etapa centrada en diversión, experiencias positivas, habilidades motrices fundamentales y primeros fundamentos de bote/pase/tiro “en juego”. citeturn10view2turn30view0turn29view0  
- **Sub12**: consolidación de fundamentos y aumento progresivo de oposición, sin roles rígidos; mantener multideporte y foco en aprendizaje. citeturn10view2turn23view0turn30view0  
- **Sub14**: transición a “entrenar para entrenar”: construir base aeróbica, fuerza progresiva y consolidación técnica/táctica; aquí aparecen ratios entrenamiento/competición más equilibrados, pero aún con gran peso de desarrollo. citeturn29view0turn30view0turn3search6  
- **Sub16–Sub18**: “entrenar para competir / ganar” según nivel; ya se puede introducir más especificidad táctica/posicional, pero manteniendo control de cargas, descanso y prevención de burnout/lesiones. citeturn29view0turn30view0turn2search0  
- **Senior provincial**: foco en rendimiento y sostenibilidad del jugador/a (“basketball for life”), sin perder el componente humano (cultura, roles sociales, continuidad). citeturn29view0turn23view0

En términos de **campos de contenido**, el marco sueco os ofrece una estructura excelente (baloncesto–mental–físico–social) que se puede mapear directamente a lo que pedís (técnica individual/colectiva, táctica individual/colectiva, físico y mentalidad). citeturn23view0

## Catálogo de ejercicios y estructura de sesión

La KB debería contener contenido “accionable”: ejercicios, progresiones, variantes, criterios de corrección y “qué observar” (errores típicos, señales de aprendizaje). Para eso, las fuentes más “rellenables” son manuales que traen actividades ya descritas y modelos de sesión.

### Fuentes más útiles para ejercicios y progresiones

- Manual WABC de Mini Básquetbol: incluye un inventario grande de actividades para tiro, pase, bote, combinaciones y defensa añadida, con enfoque lúdico y de variabilidad de tareas (no repetir monótonamente) que encaja muy bien en etapas mini/sub10–sub12. citeturn7view0turn10view2  
- Guía USA Basketball: además del currículo conceptual, aporta ejercicios y “points of emphasis” para técnica individual y fundamentos, y conecta el contenido con etapas de desarrollo (lo que ayuda a etiquetar los ejercicios por nivel). citeturn26search27turn29view0  
- Manual del Facilitador (WABC Start Coaching): es particularmente valioso para la KB porque explica **cómo planificar una sesión** (qué recursos hay, tiempo, materiales, grupos), qué debe incluir un plan (tiempos, detalles de actividad, puntos didácticos, equipamiento) y aporta un **modelo completo de plan de práctica** (con “enfoque en ataque/defensa” y asignación por grupos). citeturn25view2turn25view1

image_group{"layout":"carousel","aspect_ratio":"16:9","query":["ejercicios minibasket entrenamiento divertido","drills baloncesto técnica individual bote pase tiro","plantilla planificación sesión entrenamiento baloncesto","ejemplo informe scouting baloncesto"] ,"num_per_query":1}

### Cómo estructurar “cada ejercicio” dentro de la KB

Un patrón muy efectivo es que cada ejercicio se guarde con metadatos estables (para que la IA recupere lo correcto):  
**Edad/etapa**, objetivo técnico/táctico, nº jugadores, material, espacio, tiempo, “coaching cues”, progresión/regresión, variaciones, criterios de éxito y “errores frecuentes”. La propia WABC propone que el plan incluya puntos didácticos y equipamiento, además de cómo dividir grupos. citeturn25view2turn25view1

Además, mantener la coherencia con el enfoque “centrado en el juego” (mini) y la progresión hacia oposición real es consistente con el manual WABC de mini-basket y con la idea de que la competencia debe ser “desafiante, estimulante y motivadora”, dentro de un clima social sano. citeturn10view2turn23view0

## Scouting propio y del rival

Una KB de scouting para club debe unir: (1) observación cualitativa (táctica, toma de decisiones, roles) y (2) métricas cuantitativas consistentes (estadística y vídeo etiquetado), con definiciones claras. Para esto, las fuentes oficiales de estadística FIBA y los manuales de herramientas son especialmente “exhaustivos” y reutilizables.

### Fuentes troncales para el bloque “scouting y análisis”

**FIBA Statisticians’ Manual (2024)**  
Este manual define el rol del estadístico y ofrece guías para reducir ambigüedades; por ejemplo, define posesión, cómo empieza/termina y cómo tratar rebotes ofensivos tras tiro fallado (continuación de posesión). Es fundamental como “diccionario de datos” para que vuestros informes sean comparables a lo largo de la temporada. citeturn7view3

**FIBA LiveStats (herramienta + outputs para coaches)**  
En la página de FIBA se describe LiveStats como solución de estadística en tiempo real: recoge estadísticas según reglas del Statistics Manual, genera reportes para coaches y media, ofrece exportación por API/XML, e integra con soluciones de gestión de competición. Esto os da una base sólida para integrar scouting cuantitativo en la KB. citeturn31view0

**FIBA Europe Stats Suite – User Manual (2011) como recurso técnico-operativo**  
Aunque es antiguo, es extremadamente práctico para definir **qué reportes pueden existir** en un contexto de scouting: shot chart, line-up efficiency (+/-), team comparison, score development chart, player evaluation report, export a PDF/Excel/HTML, y hasta módulo de “video analysis” ligado a eventos estadísticos. citeturn12view0

### Qué debe contener vuestra KB de scouting

- **Plantillas de scouting de rival**: “qué hacen” (sistemas base), “desde dónde” (zonas de tiro), “con quién” (jugadores clave), “cuándo” (momentos de parciales), “con qué quintetos” (line-up efficiency), y “cómo cambian” (ajustes). La Stats Suite incluye precisamente reportes de shot chart, comparación de equipos y eficiencia de quintetos, buenos “campos” para estructurar la plantilla. citeturn12view0  
- **Scouting individual (propio y rival)**: perfil técnico (finalizaciones, tiro, pase), toma de decisiones, defensa (1c1, ayudas), y “timeline” de acciones. De nuevo, Stats Suite menciona un “player evaluation report” con estadísticas, valoración (+/-), shot chart y timeline. citeturn12view0  
- **Integración vídeo**: si usáis vídeo con menores, la KB necesita un apartado de consentimiento, periodos de retención y acceso restringido, alineado con obligaciones de protección de datos. citeturn27view2

## Dirección del club durante la temporada

El conocimiento de “cómo se dirige un club” se organiza mejor como un **ciclo anual** con checklists por fase y con un “bloque normativo” que no dependa del entrenador de turno. Las fuentes más completas para esa parte, en vuestro contexto, suelen venir de: (a) federaciones (normativa, licencias, competición) y (b) guías públicas de gestión de entidades deportivas (compliance, laboral, voluntariado, coberturas).

### Fuentes troncales para el bloque “gestión del club”

**Normativa y documentación federativa**  
La página de normativa de la entity["organization","Federación Española de Baloncesto","national federation, spain"] centraliza bases de competición por ligas y campeonatos, normativa federativa, formularios (transfers, licencias, cambios de fecha/campo, autorizaciones de menores), y acceso a reglas/interpretaciones. Esto es clave para el bloque “operación competitiva” de la KB. citeturn21view0

**Guía práctica de gestión de entidades deportivas de base (València)**  
El “Manual de gestión para entidades y asociaciones deportivas de base” de la entity["organization","Fundación Deportiva Municipal de València","municipal sports foundation, valencia"] es una fuente muy completa, con enfoque realista para clubes: obligaciones fiscales/administrativas/contables, relación laboral, voluntariado, prevención de riesgos laborales y “otros temas” como protección de datos, patrocinio/mecenazgo y protección jurídica del menor. Incluye ejemplos prácticos y pretende ayudar a cumplir legalidad en la gestión diaria. citeturn34view0

**Gobernanza y transparencia (referencia internacional aplicable por principios)**  
El “Code for Sports Governance” de entity["organization","Sport England","public body, england"] define estándares de transparencia, diversidad e inclusión, accountability e integridad para organizaciones que solicitan financiación pública/de lotería, y se ha aplicado a miles de organizaciones. Aunque es Reino Unido, es una buena fuente para extraer “principios de gobernanza” reutilizables en una KB. citeturn13view1turn13view2  

**Salvaguarda**  
La propia FIBA posiciona la salvaguarda como parte de mantener un entorno seguro y de apoyo y enlaza recursos/políticas/herramientas y mecanismos de reporte. citeturn18view1turn18view2

### Fases típicas de temporada y qué “paquetes de conocimiento” necesita cada una

Para una KB operativa, conviene modelar la temporada como “paquetes” (cada uno con checklist + plantillas). Este enfoque está alineado con la idea de que el club tiene una actividad organizativa/deportiva/económica/voluntaria y necesita herramientas para gestionar el día a día con cumplimiento. citeturn34view0

- **Diseño anual (pretemporada organizativa)**: presupuesto, estructura de equipos, contratación/voluntariado, política de datos, protocolos (accidentes, protección del menor), plan de comunicación, y modelo de patrocinio. citeturn34view0turn15view0turn18view0  
- **Alta y cumplimiento federativo**: licencias, documentación de menores, normativa de competición, homologaciones y formularios (lo que en FEB se agrupa en normativa y formularios). citeturn21view0  
- **Ejecución competitiva (in-season)**: rutinas de partido, control de cargas/descanso, reportes de scouting, feedback, relación con familias, y registro de incidencias. citeturn30view0turn12view0turn29view0  
- **Revisión y mejora (mid/post-season)**: evaluación de objetivos, retención de jugadores/as (“basketball for life”), evaluación de entrenadores y plan de formación. citeturn29view0turn23view0turn32view0  

## Desarrollo, evaluación y bienestar de los entrenadores

Para que la KB ayude de verdad al director/a técnico y a entrenadores, necesita un “sub-sistema” de **coach development**: competencias, materiales, ritos de aprendizaje (clínics internos), medición y prevención de desgaste.

### Fuentes troncales para formación y desarrollo de entrenadores

**International Coach Developer Framework (v2)**  
El marco revisado (ICDF v2) es una referencia potente para estructurar un programa de mejora interna: propone un enfoque flexible, enfatiza facilitación centrada en el aprendizaje para lograr cambios conductuales duraderos, e insiste en soportes “en el campo” (observación y revisión, mentoring, comunidades de práctica). Además, se dirige explícitamente a clubes y organizaciones que quieren mejorar a sus entrenadores y su “workforce” de formadores. citeturn32view0  
Esto encaja directamente con vuestro requisito de mejorar técnica/táctica/emocional y reducir estrés (porque desplaza la mejora de “cursos sueltos” a sistemas de apoyo continuado).

**International Sport Coaching Framework (ISCF)**  
El ISCF (ICCE/ASOIF) se propone como referencia internacional para educación, desarrollo y reconocimiento de entrenadores, subrayando que el bienestar del atleta es preocupación principal al diseñar y evaluar prácticas y competiciones, y que federaciones y organizaciones locales deben armonizar principios globales con necesidades de la comunidad. citeturn33view0

**Manual WABC de “Básquetbol” (para entrenadores)**  
Este manual refuerza el rol formativo del entrenador: el impacto en el desarrollo de jóvenes y la necesidad de considerar desarrollo físico, emocional y social, además de la perspectiva a largo plazo. Es útil para el “código cultural” del club y para formar a entrenadores noveles. citeturn9view1

### Bienestar y reducción de estrés en entrenadores

La evidencia en población de entrenadores (especialmente en alto nivel, pero con lecciones transferibles) apunta a exposición a múltiples estresores de rendimiento, organizacionales y personales, con factores de riesgo y protectores que influyen en bienestar y efectividad. citeturn2search6  
También se han revisado dificultades psicológicas en entrenadores (causas, consecuencias y estrategias) en literatura reciente. citeturn2search2

**Cómo bajarlo a “parámetros medibles” en la KB** (diseño recomendado, coherente con ICDF):  
- Indicadores de proceso: nº de observaciones en pista por trimestre, nº de sesiones de mentoring, participación en comunidad de práctica, y “reflexión post-sesión” (el manual WABC incluye explícitamente la idea de planificar y reflexionar sobre prácticas). citeturn32view0turn25view2  
- Indicadores de calidad de sesión: claridad de objetivos, proporción de tiempo “activo”, progresión de tareas, feedback adecuado, seguridad. citeturn25view2turn9view1  
- Indicadores de clima: percepción de relación entrenador–jugador–familia y motivación (el marco sueco destaca el clima social y relaciones como promotores de aprendizaje y motivación). citeturn23view0  

## Comunicación con afición y familias y financiación creativa

Este bloque suele ser el que más diferencia hace en clubes no-élite: reduce fricción, sube retención, mejora reputación y abre financiación indirecta.

### Comunicación con familias y afición

**Fuentes troncales para “familias” (relación entrenador–padres)**  
- entity["organization","Positive Coaching Alliance","youth sports nonprofit"] ofrece guías prácticas para una relación positiva padre/madre–entrenador, con ideas como contacto temprano, apoyo al entrenador y no poner al jugador/a “en medio” de conflictos. citeturn2search3turn2search19  
- entity["organization","Aspen Institute","us think tank"] a través de Project Play publica checklists por edades para familias, que convierten marcos de deporte juvenil en preguntas accionables (muy útiles para un “pack de onboarding” de familias del club). citeturn4search3turn4search17turn4search14  
- El marco sueco refuerza que un buen clima incluye relaciones sanas entre jugadores, entrenadores y padres, y que esto promueve aprendizaje y motivación. citeturn23view0

**Cómo convertirlo en un plan de comunicación (estructura KB)**  
Un patrón efectivo es programar “momentos” (pretemporada, inicio, mitad, cierre) y asociar “canales” (reunión presencial, email, WhatsApp/Telegram, web, RRSS). La recomendación de establecer expectativas claras desde el día uno y reconocer conductas positivas aparece en el material de USA Basketball sobre cultura/behavior, y ayuda a prevenir conflictos recurrentes. citeturn29view0turn2search3

### Financiación más allá de cuotas familiares

Aquí conviene separar “ingresos recurrentes” (patrocinio local, campus, merchandising, activos/instalaciones) de “ingresos por proyectos” (subvenciones y programas).

**Patrocinio local (fuente especialmente relevante para club no-élite)**  
El manual de patrocinio de la entity["organization","Junta de Castilla y León","regional government, spain"] (resumen ejecutivo) es muy reutilizable como base para vuestra KB, porque define patrocinio como intercambio bidireccional de derechos por compensación, distingue patrocinio vs mecenazgo, y describe tipos de compensación (dinero, especie, promoción) y fases para diseñar un programa de patrocinio (activos/derechos, comercialización/gestión). citeturn15view0  
Esto permite construir un “kit interno” con: inventario de activos del club, niveles de patrocinio, propuesta de valor por segmento empresarial y plan de activación digital (que el propio manual menciona como tendencia post-COVID: digitalización, fan experience, profesionalización). citeturn15view0

**Ideas de fundraising comunitario (bajo coste, alta participación)**  
El documento “A-Z Fundraising” vinculado a Club Matters enumera ideas concretas (eventos patrocinados, mercadillos, karaoke, servicios comunitarios, etc.) y encuadra el fundraising como vía creativa para implicar a miembros y comunidad. citeturn5view3

**Programas y subvenciones (nivel estatal, autonómico, municipal, europeo)**  
- A nivel estatal, entity["organization","Consejo Superior de Deportes","spain national sports council"] publica trámites de ayudas (p. ej., “Ayudas a asociaciones en el ámbito del deporte”, con convocatorias 2024–2025 listadas en sede electrónica). citeturn27view3turn3search9  
- Muchas CCAA tienen líneas propias (ejemplo: la Comunidad de Madrid describe requisitos como inscripción en el registro de entidades deportivas y antigüedad mínima, etc.). citeturn3search17  
- A nivel europeo, entity["organization","Erasmus+","eu education youth sport program"] es el programa de la UE para educación, formación, juventud y deporte 2021–2027, y su guía describe objetivos, acciones y condiciones (incluyendo cooperación transnacional en deporte). citeturn13view3turn3search4turn3search8  

**Activos e instalaciones como palanca financiera**  
Como palanca “creativa” (si el club tiene acceso/gestión de espacios), existen guías para “community assets and rights” que explican cómo tomar control comunitario de activos deportivos para crecer y asegurar futuro del club (aunque sea un marco británico, es útil como inspiración de estrategias patrimoniales y de colaboración con ayuntamientos). citeturn26search34