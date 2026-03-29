# Documento operativo para construir una KB interna de baloncesto para un club en España

## Executive summary

Este documento es una guía práctica para arrancar una base de conocimiento (KB) interna que alimente una IA de soporte a dirección técnica (DT) y entrenadores/as en un club con cantera (sub10–sub18) y senior provincial. Está diseñado para: (1) recopilar **fuentes primarias oficiales** y reutilizables, (2) extraer **campos/atributos normalizados** para que los contenidos sean consultables por una IA (RAG), (3) definir **plantillas y esquemas** de KB por tipo de documento (ejercicio, plan de sesión, ficha de jugador/a, informe scouting, checklist de fase, ficha coach, plan de patrocinio), y (4) cumplir con **RGPD** (menores, vídeo, minimización, acceso) y tener en cuenta **AI Act** (alfabetización en IA, trazabilidad y control humano) de cara a 2026. citeturn2search0turn2search9turn2search14

**Core idea operativa**: construir primero una KB “de club” (verdad operativa, plantillas, glosarios y checklists) y añadir progresivamente: manuales/sesiones, scouting y analítica, y módulos de comunicación/financiación. Para evitar problemas de licencias, se recomienda **no copiar/republicar** íntegramente manuales con copyright; en su lugar, almacenar referencia + metadatos + extractos mínimos y resumidos para uso interno con trazabilidad a fuente. citeturn0search4turn0search0turn1search0

**Mapa mínimo de fuentes primarias (arranque)**

| Dominio | Fuente primaria prioritaria | Idioma | Por qué es “columna vertebral” |
|---|---|---:|---|
| Formación | Manual Mini-Básquet (WABC) | ES | Banco de actividades y enfoque pedagógico para edades tempranas. citeturn0search0 |
| Formación | Start Coaching – Manual del facilitador (WABC) | ES | Modelo de planificación de práctica + estructura de sesión. citeturn0search1 |
| Formación | Youth Development Guidebook (USA Basketball) | EN | Currículo progresivo por niveles + filosofía y cultura de aprendizaje. citeturn0search2 |
| Formación | Swedish Framework for Player Development | EN | Marco integral (baloncesto/mental/físico/social) y ejemplos de práctica. citeturn0search3turn0search11 |
| Scouting | FIBA Statisticians’ Manual 2024 | EN | Diccionario de eventos y definiciones estadísticas consistentes. citeturn1search0 |
| Scouting | FIBA LiveStats (producto/servicio) | ES/EN | Flujo real-time, reportes, exportaciones (XML/API), estandarización. citeturn1search1 |
| Dirección del club | Normativa y Formularios FEB (temporada vigente) | ES | Licencias, autorizaciones de menores, cambios de fecha/campo, etc. citeturn1search3 |
| Cumplimiento | RGPD (BOE) + guías AEPD menores | ES | Base legal de datos personales; reglas de consentimiento en menores. citeturn2search0turn2search9 |
| Cumplimiento | AI Act (EUR-Lex) + calendario de aplicación | EN/ES | Hitos (alfabetización IA, aplicación 2026) y obligaciones por riesgo. citeturn2search2turn2search14 |
| Comunicación | Positive Coaching Alliance (familias) | EN | Reglas prácticas de relación familia–coach y prevención de conflictos. citeturn4search1 |
| Financiación | Manual Programa Patrocinio (Junta CyL) | ES | Metodología para programar patrocinio en entidades no élite. citeturn3search1 |
| Financiación | Erasmus+ (Guía 2025 en ES) | ES | Fuente de financiación por proyectos (deporte/educación/juventud). citeturn3search14 |
| Financiación | Sport England Code for Sports Governance + Club Matters | EN | Estándares de gobernanza + ideas A–Z para fundraising comunitario. citeturn3search8turn3search0 |

---

## Formación por categorías

### Fuentes prioritarias con URLs y por qué son útiles

| Prioridad | Fuente | URL | Por qué es útil (qué te da “listo para KB”) |
|---:|---|---|---|
| 1 | Mini-Basketball Coaches Manual (WABC) – ES | https://assets.fiba.basketball/image/upload/documents-corporate-mini-basketball-mini-basketball-coaches-manual-esp.pdf | Actividades detalladas (bote, pase, tiro, juegos) y enfoque formativo para mini/sub10–sub12. citeturn0search0 |
| 2 | Start Coaching – Manual del facilitador (WABC) – ES | https://assets.fiba.basketball/image/upload/documents-corporate-wabc-start-coaching-esp-facilitator-handbook.pdf | Cómo planificar prácticas, organizar grupos, puntos didácticos y un modelo de plan de práctica. citeturn0search1 |
| 3 | WABC Documents (hub) | https://about.fiba.basketball/en/wabc-documents | Índice oficial de manuales por nivel e idiomas (evita fuentes “re-subidas”). citeturn0search4 |
| 4 | Start Coaching – Activities Book (WABC) – ES | https://assets.fiba.basketball/image/upload/documents-corporate-wabc-start-coaching-esp-activities-book.pdf | Libro de actividades adicional para ampliar el banco de ejercicios. citeturn0search9 |
| 5 | Youth Development Guidebook (USA Basketball) – PDF | https://cdn1.sportngin.com/attachments/document/0095/3630/200.30_16.3.24_USA_BASKETBALL_YOUTH_DEVELOPMENT_GUIDEBOOK.pdf | Currículo y progresión por niveles + cultura de desarrollo (no solo resultados). citeturn0search2 |
| 6 | USA Basketball (página índice) | https://www.usab.com/play/the-usa-basketball-coaching-guide-for-all-levels/usa-basketball-youth-development-guidebook | Punto de entrada oficial para recursos y actualizaciones. citeturn0search17 |
| 7 | Framework for Player Development (Swedish Basketball) – EN | https://www.basket.se/wp-content/uploads/2022/12/Framework-for-player-development_Swedish-Basketball.pdf | Marco integral (baloncesto/mental/físico/social), útil como taxonomía por etapas. citeturn0search3 |
| 8 | Practice example (U13–U14) – Swedish Basketball | https://www.basket.se/wp-content/uploads/2023/01/Practice-example-1.1-U13-U14.pdf | Ejemplo “aterrizado” de sesión con tiempos, objetivos y parte social integrada. citeturn0search11 |
| 9 | OMS – Actividad física (5–17) | https://www.who.int/initiatives/behealthy/physical-activity | Regla “mínimo club” para físico: 60 min/día moderada-vigorosa + fuerza/hueso 3 días/semana. citeturn2search7 |
| 10 | NSCA Position Statement – Youth Resistance Training (2009) | https://www.nsca.com/globalassets/about/position-statements/position_stand_youth_resistance_training---2009.pdf | Guía de seguridad y diseño de fuerza en jóvenes (supervisión, progresión, beneficios). citeturn4search2 |

### Qué contenidos concretos extraer (campos/atributos)

**De manuales WABC (mini + start coaching)**  
- **Ejercicios**: nombre, objetivo técnico/táctico, edad/etapa sugerida, nº jugadores, espacio, material, descripción, progresiones/regresiones, variantes, “coaching cues”, errores frecuentes, criterios de éxito. citeturn0search0turn0search1turn0search9  
- **Estructura de sesión**: bloques (calentamiento, parte principal, juego aplicado, vuelta a la calma), tiempos recomendados, organización de grupos, puntos didácticos y reflexión post-sesión. citeturn0search1  

**De USA Basketball Youth Development Guidebook**  
- **Currículo por niveles** (no solo edad): etiquetas de nivel (intro/foundational/advanced/performance), conceptos clave por nivel, objetivos globales, “cultura” (feedback, comportamiento, metas). citeturn0search2  

**Del Swedish Framework**  
- Taxonomía de desarrollo por pilares (baloncesto/mental/físico/social) y metodología/entorno. citeturn0search3  
- Ejemplos de sesiones con integración de objetivos sociales/mentales y tiempos de práctica. citeturn0search11  

**De OMS + NSCA**  
- Reglas de “mínimos” de actividad física y frecuencia de fuerza/impacto óseo; criterios de seguridad y supervisión para fuerza juvenil. citeturn2search7turn4search2  

### Plantillas y metadatos (documentos del bloque formación)

**Tipo: Ejercicio (drill)**  
- Metadatos recomendados: `etapa` (sub10/sub12/sub14/sub16/sub18/senior), `pilar` (técnica ind./técnica col./táctica ind./táctica col./físico/mentalidad), `fase_sesion` (calentamiento/parte_principal/juego/vuelta_calma), `nivel_oposicion` (0–3), `objetivo_micro` (1 frase), `criterios_exito` (3–5 ítems), `riesgos_seguridad` (si aplica), `fuente_url`, `licencia_nota`. citeturn0search0turn0search1  

**Tipo: Plan de sesión**  
- Metadatos recomendados: `equipo`, `fecha`, `duracion_min`, `objetivo_global`, `objetivos_tecnicos`/`tacticos`/`fisicos`/`mentales`, `estructura_bloques` (lista), `drills_referenciados` (IDs), `plan_B` (si falta gente/tiempo), `notas_reflexion_post`. citeturn0search1turn0search11  

---

## Scouting propio y rival

### Fuentes prioritarias con URLs y por qué son útiles

| Prioridad | Fuente | URL | Por qué es útil |
|---:|---|---|---|
| 1 | FIBA Statisticians’ Manual 2024 | https://assets.fiba.basketball/image/upload/documents-corporate-fiba-statisticians-manual-2024.pdf | Define eventos, posesión y criterios de registro: base para un “diccionario de datos” interno. citeturn1search0 |
| 2 | FIBA LiveStats (producto) | https://about.fiba.basketball/en/services/data-and-video-solutions/fiba-live-stats | Describe exportaciones (XML/API), reportes y soporte multilenguaje: clave para ETL de partidos. citeturn1search1 |
| 3 | FIBA Europe Stats Suite User Manual (histórico pero útil) | https://www.rln-basketball.de/images/stories/rln_pdf/2016_FE_StatsSuiteManual.pdf | Muestra tipos de reportes útiles en scouting: rosters, comparación, exportación, etc. citeturn1search2 |
| 4 | FEB – Basketball Statistics Manual (PDF histórico en entorno FEB) | https://baloncestoenvivo.feb.es/centroinformacion/descargas/Statistics_Guidelines.pdf | Otra referencia de definiciones/registro que puede ayudar a alinear criterios en entorno FEB. citeturn1search10 |
| 5 | FIBA Official Basketball Rules 2024 (cuando surjan dudas de reglamento) | https://assets.fiba.basketball/image/upload/documents-corporate-fiba-official-rules-2024-v10a.pdf | Para resolver interpretaciones reglamentarias que afectan al análisis de juego. citeturn1search14 |

### Qué contenidos concretos extraer (campos/atributos)

**De FIBA Statisticians’ Manual 2024 (tu “data dictionary”)**  
- Definiciones de **posesión**, criterios de fin/inicio, y reglas de eventos: tiro de campo, tiro libre, rebote, pérdida, asistencia, robo, tapón, falta. citeturn1search0  
- Catálogos de tipos (p. ej., “types of shots/turnovers” y otros anexos de datos adicionales) para normalizar vuestro ETL. citeturn1search0  

**De FIBA LiveStats**  
- Modelo de exportación y **formatos de salida** (XML/API), puntos de integración con vuestra KB, y lista de reportes que interesan a coaches (por ejemplo: boxscore por cuarto, rachas, etc., según el producto). citeturn1search1  

**De Stats Suite Manual (para estructurar informes)**  
- Lista de reportes y conceptos: rosters, exportaciones (PDF/Excel/HTML), y filosofía de “imprimir/guardar reportes” para distribución interna. citeturn1search2  

### Plantillas y metadatos (documentos del bloque scouting)

**Tipo: Ficha jugador/a (propia y rival)**  
- Metadatos recomendados: `identificador_interno` (pseudónimo/ID), `equipo`, `categoria`, `posicion`, `mano_dominante` (si aplica), `perfil_tecnico` (tiro, bote, pase, finalización, 1c1), `perfil_tactico` (lecturas PnR, spacing, defensa balón/ayudas), `perfil_mental` (competitividad, resiliencia, comunicación), `desarrollo_fisico` (observación general, no datos médicos salvo necesidad), `video_clips_refs`, `evidencias` (partidos/fechas). (La estadística debe estar alineada a definiciones del manual FIBA si vais a comparar). citeturn1search0turn1search1  

**Tipo: Informe scouting de rival**  
- Metadatos recomendados: `rival`, `fecha`, `competicion`, `estilo` (ritmo, rebote, PnR, transiciones), `sets_ofensivos` (lista), `defensas_base` (individual/zona/press), `jugadores_clave` (IDs), `tendencias_tiro` (zonas), `ajustes_recomendados` (por quintetos/tiempo), `KPIs` (pérdidas, rebote ofensivo, FT rate, etc.). (Definiciones de tiros/posesiones coherentes con FIBA). citeturn1search0turn1search2  

**Tipo: Dataset partido (ETL desde LiveStats)**  
- Metadatos recomendados: `origen` (LiveStats), `archivo_xml`/`api_endpoint`, `version_reglas` (manual FIBA 2024), `mapeo_eventos`, `calidad_datos` (completo/incompleto), `hash_archivo` para integridad. citeturn1search1turn1search0  

---

## Dirección del club y fases de temporada

### Fuentes prioritarias con URLs y por qué son útiles

| Prioridad | Fuente | URL | Por qué es útil |
|---:|---|---|---|
| 1 | FEB – Normativa y Formularios (Bases 25/26 y trámites) | https://www.feb.es/normativa.aspx | Página “operativa” para competir: licencias, cambios, homologación cancha, autorización de menores, etc. citeturn1search3 |
| 2 | Ejemplo de Bases de Competición (PDF FEB, categorías nacionales) | https://www.feb.es/Documentos/Enlaces/%5B6549%5DBBCC%20SEGUNDA%20FEB%2025-26%20-%20Versi%C3%B3n%20Web.pdf | Modelo de cómo FEB estructura plazos, requisitos, obligaciones: útil como patrón de checklist. citeturn1search7 |
| 3 | Manual de gestión para entidades y asociaciones deportivas (València) | https://www.fdmvalencia.es/wp-content/uploads/2016/04/manual_gestion_entidades_asociaciones.pdf | Guía amplia para obligaciones administrativas/contables/laborales y otros temas como protección de datos y patrocinio (enfoque club base). citeturn3search3 |
| 4 | Sport England – Code for Sports Governance (PDF) | https://sportengland-production-files.s3.eu-west-2.amazonaws.com/s3fs-public/2021-12/A%20Code%20for%20Sports%20Governance..pdf | Estándares prácticos de gobernanza y rendición de cuentas (inspiración para políticas internas). citeturn3search8 |
| 5 | FIBA Resource Hub – Rules/Downloads (para reglas oficiales) | https://about.fiba.basketball/en/services/resource-hub/downloads | Repositorio oficial de reglas e interpretaciones (cuando toque alinear reglamento). citeturn1search4 |

### Qué contenidos concretos extraer (campos/atributos)

**De FEB (normativa/formularios)**  
- Catálogo de **trámites** por temporada: licencias, transfers, desvinculación, certificados, cambios de fecha/hora/campo, homologación, **autorización de menores**. Guardar: `tipo_tramite`, `url`, `temporada`, `plazo`, `responsable_interno`, `checklist_documentos`, `estado`. citeturn1search3  
- Plantilla “fase de temporada” en base a plazos (inscripciones, licencias, obligatoriedad de staff, etc., tomando como ejemplo la estructura de bases FEB). citeturn1search7  

**De manuales de gestión (València) y gobernanza (Sport England)**  
- Políticas internas: contabilidad/tesorería, relación laboral/voluntariado, protección de datos, seguros, patrocinios; y estándares de transparencia/integridad y responsabilidades de junta/directiva. citeturn3search3turn3search8  

### Plantillas y metadatos (documentos del bloque dirección del club)

**Tipo: Checklist de fase de temporada**  
- Metadatos recomendados: `fase` (pretemporada/inicio/in-season/cierre), `area` (competición/finanzas/personas/datos/comunicación), `tareas` (lista con estado), `fecha_limite`, `responsable`, `dependencias`, `evidencia` (documento/URL). (FEB aporta el tipo de trámites y formularios; el club completa responsables y flujo). citeturn1search3turn1search7  

**Tipo: Política interna (documento de club)**  
- Metadatos recomendados: `version`, `ámbito`, `aprobación` (junta/directiva), `fecha_entrada_vigor`, `revisión_prevista`, `riesgos`, `procedimientos`. (Inspiración en estándares de gobernanza y manuales de club base). citeturn3search8turn3search3  

---

## Desarrollo y evaluación de coaches

### Fuentes prioritarias con URLs y por qué son útiles

| Prioridad | Fuente | URL | Por qué es útil |
|---:|---|---|---|
| 1 | Start Coaching – Manual del facilitador (WABC) | https://assets.fiba.basketball/image/upload/documents-corporate-wabc-start-coaching-esp-facilitator-handbook.pdf | Criterios de sesión eficaz, planificación y reflexión: base de evaluación “en pista”. citeturn0search1 |
| 2 | WABC Level 1 manual (ES) | https://assets.fiba.basketball/image/upload/documents-corporate-wabc-coaching-level-manuals-level-1-esp.pdf | Contenido formativo para entrenadores que ya llevan equipo (estructura de aprendizaje). citeturn0search16 |
| 3 | Swedish Framework for Player Development | https://www.basket.se/wp-content/uploads/2022/12/Framework-for-player-development_Swedish-Basketball.pdf | Enmarca rol del entrenador y entorno social como parte del desarrollo del jugador/a. citeturn0search3 |
| 4 | FIBA Safeguarding Toolkit / SPOC (para clubes con menores) | https://about.fiba.basketball/en/news/fiba-launches-safeguarding-toolkit-and-safeguarding-excellence-course | Toolkit y curso (incluye ES) para procesos de protección y roles en clubs/ligas. citeturn4search3 |

### Qué contenidos concretos extraer (campos/atributos)

- **Competencias del coach** (rubricas): planificación de sesión, claridad de objetivos, organización de grupos, feedback/cues, adaptación (progresión/regresión), gestión emocional/clima, y reflexión post-sesión. citeturn0search1  
- **Evidencias de mejora**: número de sesiones observadas, planes de mejora individuales (IDP), participación en módulos/cursos, y “acciones aplicadas” (drills introducidos, cambios metodológicos). (El manual WABC justifica planificación y repaso/reflexión como parte del proceso). citeturn0search1  
- **Salvaguarda**: roles, procedimientos, reporte, prevención y capacitación del personal, especialmente relevante con cantera. citeturn4search3  

### Plantillas y metadatos (documentos del bloque coaches)

**Tipo: Ficha coach (perfil + desarrollo)**  
- Metadatos recomendados: `coach_id`, `licencias/titulación` (si aplica), `equipos_asignados`, `estilo_metodológico`, `fortalezas`, `áreas_mejora`, `plan_desarrollo` (acciones + fechas), `observaciones_en_pista` (rubrica), `bienestar/estrés` (auto-reporte simple tipo semáforo), `incidencias` (si aplica), `formación_safeguarding` (sí/no y fecha). citeturn0search1turn4search3  

**Tipo: Rubrica de observación de sesión**  
- Campos: `pre-sesion` (objetivos publicitados, material listo), `durante` (tiempo activo, feedback), `cierre` (resumen y tareas), `seguridad`, `gestión de grupo`. Basado en componentes de planificación/organización del manual WABC. citeturn0search1  

---

## Comunicación con familias y afición

### Fuentes prioritarias con URLs y por qué son útiles

| Prioridad | Fuente | URL | Por qué es útil |
|---:|---|---|---|
| 1 | Positive Coaching Alliance – Parent/Caregiver–Coach Partnership | https://positivecoach.org/resource-zone/tips-for-a-positive-parent-caregiver-coach-partnership/ | Guía práctica para relación familia–coach: contacto temprano, apoyo, evitar poner al jugador/a en medio. citeturn4search1 |
| 2 | AEPD – Consentimiento de menores (FAQ) | https://www.aepd.es/preguntas-frecuentes/10-menores-y-educacion/FAQ-1001-cual-es-la-edad-para-que-los-menores-puedan-prestar-consentimiento-para-tratar-sus-datos-personales | Regla operativa para consentimientos en menores (por debajo de 14, consentimiento de patria potestad/tutela). citeturn2search9 |
| 3 | RGPD (BOE) | https://www.boe.es/doue/2016/119/L00001-00088.pdf | Base legal: principios (minimización, finalidad), derechos, seguridad, etc. citeturn2search0 |

### Qué contenidos concretos extraer (campos/atributos)

**De PCA (familias)**  
- “Reglas de interacción” para el handbook de familias: expectativas de conducta, cómo escalar conflictos, canales adecuados, y acuerdos básicos de comunicación. citeturn4search1  

**De AEPD + RGPD**  
- Reglas del club para: consentimiento, transparencia, derechos de acceso/supresión, y cómo tratar imágenes/vídeo de menores (quién accede, retención, finalidad). El RGPD fija principio y marco; la AEPD concreta en FAQ el umbral práctico de consentimiento en menores en España. citeturn2search0turn2search9  

### Plantillas y metadatos (documentos del bloque comunicación)

**Tipo: Plan de comunicación del club (familias/afición)**  
- Metadatos recomendados: `audiencia` (familias/afición), `canales` (email, WhatsApp, web, RRSS, reunión), `momentos` (pretemporada/inicio/mid/cierre), `mensajes_clave`, `responsable`, `política_respuesta` (SLA), `protocolo_conflictos`, `plantillas` (email/reunión). (PCA aporta contenido conductual; RGPD/AEPD aportan límites y requisitos de datos). citeturn4search1turn2search0turn2search9  

**Tipo: Consentimiento de imagen/vídeo + registro**  
- Campos: `tutor_legal`, `jugador_id`, `finalidad` (entrenamiento/scouting/comunicación), `canales_publicación` (interno/público), `fecha`, `revocación`, `retención`. (Umbral de menores y licitud según AEPD/RGPD). citeturn2search9turn2search0  

---

## Financiación creativa y patrocinio

### Fuentes prioritarias con URLs y por qué son útiles

| Prioridad | Fuente | URL | Por qué es útil |
|---:|---|---|---|
| 1 | Manual Programa Patrocinio (Junta Castilla y León) | https://deporte.jcyl.es/web/jcyl/binarios/10/419/Manual%20Programa%20Patrocinio%20-%20Res%20Ejecutivo%20-%20DGD%20JCyL%20-%20%20SPSG%20-%20Mayo%20202.._.pdf?blobheader=application%2Fpdf%3Bcharset%3DUTF-8&blobnocache=true | Metodología para diseñar programa de patrocinio (paquetes, contraprestaciones, activación). citeturn3search1 |
| 2 | CSD – “Patrocinio, comunicación y deporte” | https://estaticos.csd.gob.es/csd/publicaciones/05-06_Patrocinio_comunicacion_y_deporte_I_y_II_5-6.pdf | Marco amplio (comunicación, relación comercial) útil para argumentario y política de patrocinios. citeturn3search13 |
| 3 | Ayudas a asociaciones (CSD – sede) | https://sede.csd.gob.es/oficinavirtual/FichaTramite.aspx?idProcedimiento=131 | Punto de entrada a convocatorias y documentación del trámite (cuando haya ventanas). citeturn4search0 |
| 4 | Erasmus+ 2025 (Guía en ES) | https://erasmus-plus.ec.europa.eu/sites/default/files/2024-11/erasmus-programme-guide-2025_es.pdf | Financiación por proyectos (deporte/educación/juventud), reglas y acciones elegibles. citeturn3search14 |
| 5 | Sport England – A–Z Fundraising Ideas (Club Matters) | https://www.thefa.com/-/media/cfa/essexfa/files/clubs-and-leagues/sport-england-club-matters-az-of-fundraising-ideas.ashx | Lista grande de ideas simples de fundraising comunitario y activación local. citeturn3search0 |
| 6 | Manual de gestión club base (València) | https://www.fdmvalencia.es/wp-content/uploads/2016/04/manual_gestion_entidades_asociaciones.pdf | Incluye perspectiva operativa de gestión de club (útil para encajar patrocinio y finanzas). citeturn3search3 |

### Qué contenidos concretos extraer (campos/atributos)

**De manuales de patrocinio (JCyL + CSD)**  
- Estructura de “programa de patrocinio”: `niveles_paquete`, `contraprestaciones` (visibilidad, activaciones, RRSS, naming, eventos), `precio/referencia`, `activos_del_club`, `proceso_comercial`, `seguimiento_y_renovación`. citeturn3search1turn3search13  

**De CSD (ayudas) + Erasmus+**  
- Calendario y requisitos: `tipo_ayuda`, `beneficiarios`, `elegibilidad`, `documentación`, `plazos`, `criterios_evaluación` (cuando estén disponibles). citeturn4search0turn3search14  

**De A–Z Fundraising (ideas)**  
- Catálogo de ideas con etiquetas: `esfuerzo`, `coste`, `riesgo`, `permiso_municipal` (sí/no), `recurrente` (sí/no), `capacidad` (nº voluntarios), `ingreso_estimado_rango`. citeturn3search0  

### Plantillas y metadatos (documentos del bloque financiación)

**Tipo: Plan de patrocinio (por temporada)**  
- Metadatos recomendados: `temporada`, `objetivo_ingresos`, `segmentosempresa_objetivo`, `inventario_activos`, `paquetes` (bronce/plata/oro u otro), `contraprestaciones`, `calendario_activaciones`, `métricas_entrega` (alcance RRSS, eventos, visitas), `cláusulas_básicas`, `responsable_comercial`. (JCyL/CSD aportan estructura conceptual). citeturn3search1turn3search13  

**Tipo: Idea de fundraising (ficha)**  
- Campos: `nombre`, `descripción`, `recursos`, `costes`, `riesgos_legales`, `ROI_estimado`, `pasos`, `checklist_permisos`, `plantillas_comunicación`. citeturn3search0  

---

## Operativa de ingestión, esquema de KB, licencias y cumplimiento

### Esquema recomendado de KB (tablas principales y relaciones)

Este esquema está pensado para (a) **buscar por metadatos** (SQL/filtrado), (b) **recuperación semántica** (vector DB) y (c) **trazabilidad** (fuente/licencia/versión). Los tipos son sugeridos.

| Tabla | Clave | Campos principales (tipo) | Relación |
|---|---|---|---|
| `source` | `source_id` | `nombre` (text), `url` (text), `tipo` (enum: pdf/html), `idioma` (text), `licencia_nota` (text), `fecha_acceso` (date) | 1:N con `document` |
| `document` | `doc_id` | `source_id` (fk), `titulo` (text), `doc_type` (enum), `version` (text), `hash` (text), `texto_extraido` (text), `sensibilidad` (enum: pública/interna/datos_personales) | alimenta vectorización |
| `kb_chunk` | `chunk_id` | `doc_id` (fk), `chunk_text` (text), `embedding` (vector), `tags` (json) | 1:N por documento |
| `drill` | `drill_id` | `nombre` (text), `etapa` (enum), `pilar` (enum), `objetivo` (text), `setup` (json), `cues` (json), `variantes` (json), `fuente_doc_id` (fk) | N:M con `session_plan` |
| `session_plan` | `session_id` | `equipo` (text), `fecha` (date), `duracion_min` (int), `objetivos` (json), `estructura` (json), `notas_post` (text) | N:M con `drill` |
| `player` | `player_id` | `pseudonimo` (text), `categoria` (text), `equipo` (text), `fecha_nac` (date, opcional), `consentimientos` (json) | 1:N con `player_assessment` |
| `player_assessment` | `assess_id` | `player_id` (fk), `fecha` (date), `tipo` (enum: técnico/táctico/mental/físico), `rubrica` (json), `evidencias` (json) |  |
| `game` | `game_id` | `fecha` (date), `competicion` (text), `rival` (text), `origen_datos` (text), `xml_ref` (text) | 1:N con `scout_report` |
| `scout_report` | `report_id` | `game_id` (fk), `tipo` (enum: rival/propio), `hallazgos` (json), `plan_partido` (json), `KPIs` (json) |  |
| `coach` | `coach_id` | `nombre_interno` (text), `roles` (json), `formación` (json), `safeguarding_status` (json) | 1:N con `coach_review` |
| `coach_review` | `review_id` | `coach_id` (fk), `fecha` (date), `rubrica_sesion` (json), `plan_desarrollo` (json), `bienestar` (json) |  |
| `season_checklist` | `check_id` | `temporada` (text), `fase` (enum), `tareas` (json), `responsables` (json) |  |
| `sponsorship_plan` | `plan_id` | `temporada` (text), `paquetes` (json), `activos` (json), `pipeline` (json), `KPIs_entrega` (json) |  |

**Notas operativas**  
- Mantener `document` + `kb_chunk` aunque existan tablas “estructuradas”: la IA suele responder mejor combinando recuperación textual + campos estructurados. (Esto es especialmente relevante cuando trabajas con manuales WABC, FIBA y normativa). citeturn0search0turn1search0turn1search3  

### Ejemplos de JSON Schema (3 plantillas clave)

A continuación se proponen esquemas “validables” (para garantizar consistencia antes de insertar en KB). Ajusta campos a tu modelo real.

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://club.example/schemas/drill.json",
  "title": "Drill",
  "type": "object",
  "required": ["drill_id", "nombre", "etapa", "pilar", "objetivo", "setup", "descripcion", "criterios_exito", "fuente"],
  "properties": {
    "drill_id": { "type": "string", "description": "ID interno único" },
    "nombre": { "type": "string" },
    "etapa": { "type": "string", "enum": ["sub10", "sub12", "sub14", "sub16", "sub18", "senior"] },
    "pilar": {
      "type": "string",
      "enum": ["tecnica_individual", "tecnica_colectiva", "tactica_individual", "tactica_colectiva", "fisico", "mentalidad"]
    },
    "fase_sesion": { "type": "string", "enum": ["calentamiento", "parte_principal", "juego_aplicado", "vuelta_calma"] },
    "nivel_oposicion": { "type": "integer", "minimum": 0, "maximum": 3 },
    "objetivo": { "type": "string", "description": "1 frase: qué habilidad concreta mejora" },
    "setup": {
      "type": "object",
      "required": ["jugadores", "material", "espacio"],
      "properties": {
        "jugadores": { "type": "integer", "minimum": 1 },
        "material": { "type": "array", "items": { "type": "string" } },
        "espacio": { "type": "string", "description": "Media pista, pista entera, carril, etc." }
      }
    },
    "descripcion": { "type": "string" },
    "coaching_cues": { "type": "array", "items": { "type": "string" } },
    "errores_frecuentes": { "type": "array", "items": { "type": "string" } },
    "progresiones": { "type": "array", "items": { "type": "string" } },
    "regresiones": { "type": "array", "items": { "type": "string" } },
    "variantes": { "type": "array", "items": { "type": "string" } },
    "criterios_exito": { "type": "array", "minItems": 1, "items": { "type": "string" } },
    "seguridad": { "type": "string", "description": "Riesgos y mitigación (si aplica)" },
    "fuente": {
      "type": "object",
      "required": ["url", "doc_id", "licencia_nota"],
      "properties": {
        "url": { "type": "string" },
        "doc_id": { "type": "string" },
        "licencia_nota": { "type": "string" }
      }
    }
  }
}
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://club.example/schemas/player_profile.json",
  "title": "PlayerProfile",
  "type": "object",
  "required": ["player_id", "categoria", "equipo", "privacy"],
  "properties": {
    "player_id": { "type": "string", "description": "ID interno (evitar DNI/nombre real en la KB de IA)" },
    "alias": { "type": "string" },
    "categoria": { "type": "string" },
    "equipo": { "type": "string" },
    "posicion": { "type": "string", "enum": ["base", "escolta", "alero", "ala-pivot", "pivot", "mixto"] },
    "perfil": {
      "type": "object",
      "properties": {
        "tecnico": { "type": "object" },
        "tactico": { "type": "object" },
        "mental": { "type": "object" },
        "fisico_observacional": { "type": "object", "description": "Evitar datos médicos; solo observación deportiva" }
      }
    },
    "objetivos_individuales": { "type": "array", "items": { "type": "string" } },
    "evaluaciones": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["fecha", "tipo", "rubrica"],
        "properties": {
          "fecha": { "type": "string", "format": "date" },
          "tipo": { "type": "string", "enum": ["tecnica", "tactica", "mental", "fisico"] },
          "rubrica": { "type": "object" },
          "evidencias": { "type": "array", "items": { "type": "string" } }
        }
      }
    },
    "media_refs": { "type": "array", "items": { "type": "string", "description": "IDs o rutas internas de clips/vídeos" } },
    "privacy": {
      "type": "object",
      "required": ["lawful_basis", "consent_status", "retention_policy"],
      "properties": {
        "lawful_basis": { "type": "string", "description": "Base jurídica y justificación" },
        "consent_status": { "type": "string", "enum": ["no_required", "required_and_granted", "required_and_missing", "revoked"] },
        "retention_policy": { "type": "string" }
      }
    }
  }
}
```

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://club.example/schemas/scout_report.json",
  "title": "ScoutReport",
  "type": "object",
  "required": ["report_id", "tipo", "rival", "fecha", "competicion", "hallazgos", "plan_partido", "data_lineage"],
  "properties": {
    "report_id": { "type": "string" },
    "tipo": { "type": "string", "enum": ["rival", "propio"] },
    "rival": { "type": "string" },
    "fecha": { "type": "string", "format": "date" },
    "competicion": { "type": "string" },
    "hallazgos": {
      "type": "object",
      "properties": {
        "estilo": { "type": "string" },
        "sets_ofensivos": { "type": "array", "items": { "type": "string" } },
        "defensas_base": { "type": "array", "items": { "type": "string" } },
        "tendencias_tiro": { "type": "object" },
        "jugadores_clave": { "type": "array", "items": { "type": "string" } }
      }
    },
    "KPIs": { "type": "object" },
    "plan_partido": {
      "type": "object",
      "properties": {
        "matchups": { "type": "array", "items": { "type": "string" } },
        "claves_defensivas": { "type": "array", "items": { "type": "string" } },
        "claves_ofensivas": { "type": "array", "items": { "type": "string" } },
        "ajustes": { "type": "array", "items": { "type": "string" } }
      }
    },
    "data_lineage": {
      "type": "object",
      "required": ["source", "rules_version"],
      "properties": {
        "source": { "type": "string", "enum": ["livestats_xml", "manual_codificado", "observacion"] },
        "rules_version": { "type": "string", "description": "p.ej. FIBA Statisticians Manual 2024 v1.0" },
        "files": { "type": "array", "items": { "type": "string" } }
      }
    }
  }
}
```

### Licencias, derechos y gestión de citas (operativo, no “teórico”)

1) **Fuente oficial primero**: para WABC/WABC hub, FIBA manuales y FEB normativa, guardar siempre la URL oficial como `source.url` y registrar `fecha_acceso` y `hash`. Esto ayuda a auditoría interna y evita “copias” no autorizadas. citeturn0search4turn1search0turn1search3  
2) **Evitar ingesta masiva de PDFs con copyright para redistribución**: usarlos como referencia interna; extraer “campos” (ej. nombre de ejercicio, objetivo, cues) y redactar versión propia si queréis independencia legal. (Los propios manuales WABC y FIBA son obras publicadas; adoptad un enfoque conservador de reutilización). citeturn0search0turn1search0  
3) **Atribución obligatoria en KB**: cada objeto (drill, plantilla, checklist) debe tener `fuente.url`, `fuente.doc_id` y `licencia_nota` (aunque sea “copyright, uso interno”). Esto permite que la IA devuelva respuestas con “de dónde sale”. citeturn0search0turn0search1turn1search0  

### RGPD (menores) y consentimiento de vídeo (checklist mínimo)

**Principios a implementar desde el día 1**  
- **Minimización y finalidad**: almacenar solo lo necesario para entrenamiento/scouting interno, con acceso por rol (DT/coach) y registro de accesos en datos sensibles. citeturn2search0  
- **Consentimiento en menores**: en España, la AEPD indica que tratamientos basados en consentimiento de menores **por debajo de 14** requieren consentimiento de quien ostenta patria potestad/tutela. Diseñar los formularios para cubrir imagen/vídeo + usos internos/públicos por separado. citeturn2search9  
- **Gestión de revocaciones**: si se revoca consentimiento de imagen/vídeo, vuestra KB debe poder localizar y eliminar/ocultar activos asociados (índice por `player_id`). (Enlaza con derechos RGPD). citeturn2search0  

### AI Act (UE) hacia 2026: implicaciones prácticas para la KB/IA del club

- El Reglamento de IA de la UE se aplica desde **2 de agosto de 2026**, con hitos previos (alfabetización en IA desde **2 de febrero de 2025**, y otras reglas desde **2 de agosto de 2025**). Ajustad el plan para: formación mínima del personal (“AI literacy”), documentación del sistema y control humano de recomendaciones. citeturn2search14turn2search2  
- Recomendación operativa: etiquetar respuestas de la IA como **asistencia** (no decisión automática), registrar fuentes, y exigir “doble validación humana” en decisiones sensibles (selecciones, medidas disciplinarias, salud/lesiones). Esta gobernanza reduce riesgo organizativo aunque el caso de uso no sea “alto riesgo” por defecto. citeturn2search2turn2search14  

### Pasos operativos de ingestión inicial (ETL + control de versiones + anonimización)

**Paso cero: repositorio y versionado**
- Crear un repositorio “KB-Core” con estructura:
  - `/sources/` (PDFs oficiales descargados + snapshot HTML en PDF)
  - `/extracted/` (texto limpio + metadatos JSON)
  - `/schemas/` (JSON Schemas)
  - `/datasets/` (LiveStats export, scouting, etc.)
  - `/policies/` (RGPD, consentimiento, retención, roles)
- Versionado sugerido: `kb_core_vMAJOR.MINOR.PATCH` y versionado por documento (`doc.version`), registrando `hash`. (Especialmente útil con manuales que cambian por temporada: FEB Bases, FIBA rules). citeturn1search3turn1search4turn1search14  

**ETL de documentos (PDF/HTML)**
1) **Descarga desde URLs oficiales** (registrar `fecha_acceso`, `hash`). citeturn0search4turn1search0turn1search3  
2) **Extracción de texto**: PDF textual → parser; PDF escaneado → OCR.  
3) **Normalización**: limpiar encabezados/pies repetidos, conservar secciones, y generar chunks (p. ej., 500–1.200 tokens) con `tags` (fuente, dominio, edad, pilar).  
4) **Extracción estructurada**: para drills/sesiones, usar plantillas (JSON) + validación con JSON Schema y revisión humana.  
5) **Vectorización**: indexar `kb_chunk.embedding` y mantener también el documento completo para “citas internas”.

**ETL de estadísticas y partidos (LiveStats)**
- Flujo: `XML/API export` → parser eventos → mapeo a diccionario FIBA → tablas `game`, `events`, `shots`, `lineups` (si aplica) → generación automática de borrador de `scout_report`. citeturn1search1turn1search0  

**Anonimización/pseudonimización (menores)**
- En la KB consultada por la IA: usar `player_id` + `alias`, evitar nombres completos; guardar PII en sistema separado con control de acceso (si es imprescindible por gestión administrativa). RGPD exige medidas adecuadas y respeto de derechos; diseñar “separación de datos” reduce riesgo. citeturn2search0  
- Consentimiento: registrar explícitamente el estado (requerido/concedido/revocado) y enlazarlo a activos de vídeo/foto. La AEPD detalla el criterio de consentimiento en menores. citeturn2search9  

### Sugerencias de herramientas (sin preferencia de marca, con alternativas)

**Gestión KB (contenido + versiones)**
- Wiki/documentación (con control de permisos), gestor documental, o repositorio de archivos con metadatos + control de cambios.

**RAG / recuperación**
- Frameworks de RAG (varios) + re-ranking + “respuestas con evidencias”.
- Vector DB: alternativas open-source o servicios gestionados; lo importante es soporte de filtros por metadatos (edad/equipo/pilar/fuente).

**OCR / extracción**
- OCR open-source o servicios de OCR (según calidad del PDF). Evitar OCR si el PDF ya es textual para reducir errores.

**Transcripción de vídeo y clips**
- ASR (speech-to-text) para charlas/reuniones y metadatos; para vídeo táctico, priorizar “tagging” de eventos (manual o semi-automático) y enlazarlos a `scout_report`/`player_assessment`.

**Seguridad**
- Control de acceso por rol + logging para módulo de menores/vídeo, coherente con RGPD (seguridad y confidencialidad). citeturn2search0