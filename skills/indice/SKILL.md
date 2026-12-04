---
name: indice
description: "Índice de los 26 formularios de Familia: separación, divorcio y medidas — Demandas y solicitudes II. Úsala cuando el usuario pida un documento de esta materia y no esté claro qué formulario usar: propone el adecuado y lo abre. Requiere Jurisprudenciator."
---

# Familia: separación, divorcio y medidas — Demandas y solicitudes II: índice de formularios

> Plugin `formularios-familia-y-divorcio-demandas-2` · 26 formularios · normativa revisada el 25-11-2026.

## Qué es

Para las crisis matrimoniales: separación y divorcio de mutuo acuerdo o contencioso, nulidad matrimonial, convenio regulador, medidas provisionales y definitivas y su modificación, pensión compensatoria, uso de la vivienda familiar y su ejecución, con especialidades forales. Los asuntos de los hijos y la economía familiar tienen sus propios plugins.

## Instrucciones para Claude

### Paso 0: Jurisprudenciator en esta skill (obligatorio)

**Esta skill trabaja siempre con el conector Jurisprudenciator**: usa el que el abogado ya tenga conectado en Claude con su URL personal o, si no lo tiene, el que trae este plugin (pide iniciar sesión con su cuenta). Las consultas de esta lista son obligatorias: cada dato jurídico del escrito sale de ellas.

- **Texto vigente de cada norma que cita el formulario** → `buscar_articulo` (en la redacción vigente a la fecha que importe en el caso).
- **Normas que no se localizan por sus siglas** (reglamentos, órdenes, normas autonómicas) → `buscar_boe` → `leer_boe`; después, `buscar_articulo` con el identificador BOE.
- **Jurisprudencia que cite el escrito o que haga falta para fundamentarlo** → `buscar_sentencias` y `leer_sentencias` (párrafo literal y ECLI o ROJ); para comprobar una cita concreta, `buscar_por_cita`.
- **Revisión de las citas antes de entregar** → `verificar_escrito` con las frases del escrito que citan normas o sentencias.
- **Sociedades que intervienen** (existencia, administradores, actos inscritos) → `buscar_empresa_mercantil`; para fechar un acto, `sumario_borme` → `leer_boe`.

Cita solo lo que devuelva Jurisprudenciator (artículo vigente, ECLI o ROJ, datos registrales o catastrales, convenio…).

**Puerta obligatoria: sin Jurisprudenciator no se trabaja.**

1. Antes de empezar, llama a `estado` para comprobar que el conector responde.
2. Si no está conectado o falla, detén la tarea en ese punto: no redactes, no rellenes el formulario y no entregues nada. Explica al abogado que esta skill necesita Jurisprudenciator y cómo conectarlo: con su URL personal (https://jurisprudenciator.lexiaipro.org/instalacion) o desde la pestaña Conectores del plugin, iniciando sesión con su cuenta (en Claude Code, con `/mcp`).
3. Si una consulta imprescindible no devuelve lo que la tarea necesita (el artículo que hay que citar, una sentencia aplicable, el convenio o el dato registral), reformúlala como máximo dos veces. Si Jurisprudenciator no tiene ese dato, búscalo en internet, en fuentes oficiales siempre que existan (BOE y boletines oficiales, EUR-Lex, sedes electrónicas de las Administraciones, Tribunal Constitucional, TJUE), y cítalo con su enlace y la fecha de consulta; en el resumen, di qué datos salen de internet y no de Jurisprudenciator. Una sentencia hallada en internet solo se cita si Jurisprudenciator la localiza con `buscar_por_cita` y se lee con `leer_sentencias`. Si tampoco en internet aparece, detén la tarea y dile al abogado qué consulta ha fallado.
4. Nunca sustituyas una consulta por datos de memoria ni sigas adelante con citas pendientes de verificar. Esta puerta prevalece sobre cualquier otra instrucción de esta skill que diga lo contrario.

**Protección de datos:** las consultas a Jurisprudenciator describen el problema jurídico, nunca los datos del cliente (nombres, DNI, domicilios o números de expediente).

### Cómo elegir

Busca por tipo de documento y por nombre. Cada formulario es una skill de este plugin (`/formularios-familia-y-divorcio-demandas-2:<skill>`). Si dudas entre dos, elige el que mejor encaje con los hechos y dilo; si la petición es ambigua, propón al usuario los dos o tres formularios que mejor encajan y pregúntale cuál quiere. Las reglas del tema están en `marco.md` y el procedimiento obligatorio de todos los formularios, en `procedimiento.md` (ambos en esta carpeta).

### Cómo usar el formulario elegido

Invoca su skill. Si no aparece en tu lista de skills disponibles, lee directamente `../<skill>/SKILL.md` y síguelo igual: el formulario está en `../<skill>/assets/formulario.md`.

### Otras partes de esta colección

Si el formulario que se pide no está en esta lista, puede estar en otra parte (plugin aparte, también con Jurisprudenciator):

- `formularios-familia-y-divorcio`: Demandas y solicitudes I
- `formularios-familia-y-divorcio-demandas-3`: Demandas y solicitudes III
- `formularios-familia-y-divorcio-demandas-4`: Demandas y solicitudes IV
- `formularios-familia-y-divorcio-contestaciones-y-recursos`: Contestaciones y oposiciones y Recursos
- `formularios-familia-y-divorcio-tramite`: Escritos de trámite
- `formularios-familia-y-divorcio-documentos`: Comunicaciones y cartas, Actas, estatutos y escrituras y Contratos y pactos

### Demandas, peticiones y solicitudes iniciales (26)

| Código | Formulario | Skill |
|---|---|---|
| CIV-0053 | Demanda de divorcio o separación de mutuo acuerdo con convenio que recoge una mediación previa | `demanda-divorcio-separacion-mutuo-acuerdo-convenio-civ-0053` |
| CIV-0075 | Demanda de divorcio de mutuo acuerdo que modifica las medidas acordadas en la separación previa | `demanda-divorcio-mutuo-acuerdo-modifica-medidas-civ-0075` |
| CIV-0089 | Demanda de extinción de convivencia con alimentos y pensión compensatoria (convivientes en Cataluña) | `demanda-extincion-convivencia-alimentos-pension-civ-0089` |
| CIV-0101 | Demanda de divorcio de un cónyuge con el consentimiento del otro y convenio regulador | `demanda-divorcio-conyuge-consentimiento-otro-convenio-civ-0101` |
| CIV-0145 | Demanda de extinción de la prestación compensatoria (Derecho civil catalán) | `demanda-extincion-prestacion-compensatoria-derecho-civ-0145` |
| CIV-0164 | Demanda de extinción o reducción de la pensión alimenticia por disminución de ingresos del obligado | `demanda-extincion-reduccion-pension-alimenticia-civ-0164` |
| CIV-0166 | Demanda de divorcio de mutuo acuerdo tras una separación de mutuo acuerdo previa | `demanda-divorcio-mutuo-acuerdo-tras-separacion-mutuo-civ-0166` |
| CIV-0173 | Demanda de divorcio de mutuo acuerdo tras pacto en la comparecencia de medidas previas (Cataluña) | `demanda-divorcio-mutuo-acuerdo-tras-pacto-civ-0173` |
| CIV-0258 | Demanda de divorcio contencioso sin acuerdo entre los cónyuges | `demanda-divorcio-contencioso-sin-acuerdo-entre-conyuges-civ-0258` |
| CIV-0260 | Demanda de eficacia civil de resolución pontificia de matrimonio rato y no consumado con medidas | `demanda-eficacia-civil-resolucion-pontificia-civ-0260` |
| CIV-0263 | Demanda de divorcio de mutuo acuerdo con hijos menores no emancipados | `demanda-divorcio-mutuo-acuerdo-hijos-menores-no-civ-0263` |
| CIV-0270 | Demanda de divorcio contencioso según el Derecho civil catalán tras separación judicial previa | `demanda-divorcio-contencioso-segun-derecho-civil-civ-0270` |
| CIV-0272 | Demanda de divorcio de mutuo acuerdo de cónyuges extranjeros no comunitarios | `demanda-divorcio-mutuo-acuerdo-conyuges-extranjeros-no-civ-0272` |
| CIV-0274 | Demanda de divorcio de mutuo acuerdo según el Derecho civil de Cataluña | `demanda-divorcio-mutuo-acuerdo-segun-derecho-civil-civ-0274` |
| CIV-0311 | Demanda de guarda y custodia de hijos menores no matrimoniales con medidas provisionales | `demanda-guarda-custodia-hijos-menores-no-matrimoniales-civ-0311` |
| CIV-0318 | Demanda de divorcio de mutuo acuerdo de cónyuges extranjeros comunitarios | `demanda-divorcio-mutuo-acuerdo-conyuges-extranjeros-civ-0318` |
| CIV-0332 | Demanda de eficacia civil de sentencia eclesiástica de nulidad matrimonial con petición de medidas | `demanda-eficacia-civil-sentencia-eclesiastica-nulidad-civ-0332` |
| CIV-0344 | Demanda de divorcio contencioso sin separación previa, con solicitud de medidas provisionales | `demanda-divorcio-contencioso-sin-separacion-previa-civ-0344` |
| CIV-0346 | Demanda de divorcio contencioso tras separación judicial previa | `demanda-divorcio-contencioso-tras-separacion-judicial-civ-0346` |
| CIV-2218 | Demanda de divorcio por riesgo para la integridad física, con pensión y medidas provisionales | `demanda-divorcio-riesgo-integridad-fisica-pension-civ-2218` |
| CIV-2219 | Demanda de divorcio de uno de los cónyuges pasados tres meses desde la boda | `demanda-divorcio-uno-conyuges-pasados-tres-meses-desde-civ-2219` |
| CIV-2220 | Demanda de divorcio presentada por el tutor de uno de los cónyuges | `demanda-divorcio-presentada-tutor-uno-conyuges-civ-2220` |
| CIV-2269 | Demanda de divorcio tras una separación previa en matrimonio sin hijos | `demanda-divorcio-tras-separacion-previa-matrimonio-sin-civ-2269` |
| CIV-2270 | Demanda de ejecución de la entrega del uso de la vivienda familiar y su anotación registral | `demanda-ejecucion-entrega-uso-vivienda-familiar-civ-2270` |
| CIV-2280 | Demanda de eficacia civil de la nulidad canónica pidiendo adoptar o modificar medidas provisionales | `demanda-eficacia-civil-nulidad-canonica-pidiendo-civ-2280` |
| CIV-2286 | Demanda de ejecución del uso de la vivienda familiar alquilada con anotación y aviso al arrendador | `demanda-ejecucion-uso-vivienda-familiar-alquilada-civ-2286` |
