# Libro blanco de los PID: fricciones y cambios propuestos

Revisión del borrador del 16/11/2026 (fm-10, a-01 a a-08, bm-10 a bm-40), con investigación de identificadores nuevos o en desarrollo. No se modificó ningún archivo del manuscrito. Todo lo que sigue es propuesta para discutir.

## 0. Antes de discutir: el estado de los archivos

- **El original es más nuevo que el borrador.** `originales/libro-identificadores-persistentes.md` se modificó hoy, 12/12/2026, a las 13:17 UTC. Los capítulos son del 16/11. El original tiene hoy 38 443 palabras; el anotador dice «unas 32 700». O alguien le agregó texto después del borrador, o el conteo anterior se hizo de otra manera. Conviene confirmarlo antes de reescribir nada, porque si hay material nuevo de los coautores, el borrador no lo tiene.
- **`authier.txt` (también de hoy)** reúne una lectura crítica de la estructura y tu idea de cerrar el epílogo con el cambio social, económico y cultural. Lo tomo como insumo: varias propuestas de abajo coinciden con esa lectura y lo indico.
- **El canónico JATS está desactualizado** (`tmp/validacion.tsv`). Hay XML huérfanos por la diferencia entre mayúsculas y minúsculas (`c-fm-10-introduccion.xml` frente a `c-fm-10-INTRODUCCION.xml`, y lo mismo con los cuatro posliminares). Es ruido de producción, no de contenido, pero ensucia cualquier salida que se genere ahora.
- **El aparato de referencias todavía no está cargado.** `referencias/ref-l-LIBRO-IP.bib` pesa 2 KB y los `tmp/biblio-*.xml` están vacíos. En el texto conviven claves provisorias (`[@kunze2003]`) con claves que parecen del ABM (`[@5225-KAREN2006]`, `[@5224-HELENA2021]`, `[@5222-COAR2023]`, `[@5221-CAL2025]`, `[@5223-SVEN2024]`).

## 1. Fricciones de estructura y flujo

### 1.1 La línea temporal se quiebra en la Parte III

Las partes I y II siguen el tiempo bien: Linneo, Otlet, ISBN e ISSN; la web de los noventa; el DOI en 1998-2000; ARK en 2001; la expansión de 2009 en adelante. La Parte III cambia de lógica y pasa a ser temática:

- El capítulo 8 vuelve al siglo XVI (origen de las bibliotecas nacionales), a 1934 (decreto de depósito legal) y a Sabor en 1957. El lector que viene de 2025 en el capítulo 7 retrocede cuatro siglos.
- El epílogo menciona PersID (2009-2011), que cronológicamente pertenece a la Parte II.
- El capítulo 4 mezcla 2001 (ARK) con 2016-2021 (Corea, Luxemburgo).

**Propuesta.** Hacer explícito que la Parte III ya no es cronológica, sino «el presente visto desde la historia», y decirlo en la introducción. Además, mover la historia de las bibliografías nacionales y del depósito legal argentino (las secciones «Bibliotecas nacionales y bibliografías nacionales», «Una deuda antigua») a un apartado breve del capítulo 1, que ya trata la catalogación y el ISBN/ISSN. Así el capítulo 8 queda centrado en el diagnóstico actual y en la propuesta URN:NBN/CZIDLO.

### 1.2 Falta un desarrollo técnico de la resolución

Coincide con el punto 1 de `authier.txt`. El capítulo 2 explica el resolutor en tres párrafos, y el resto del libro da por entendido cómo funciona. Para el estudiante falta base, y el editor de oficio no encuentra lo que más le sirve en la práctica: resolución múltiple, metadatos frente a destino, qué pasa cuando un DOI apunta a una página de aterrizaje que cambió.

**Propuesta.** No hace falta un capítulo nuevo: hay que ampliar el capítulo 2 con una sección sobre identificación, localización, resolución y redirección HTTP, y otra sobre persistencia del identificador frente a persistencia del objeto. Esa es la frase de la tesis («la persistencia es un atributo social»), y conviene darle base técnica temprano.

### 1.3 El capítulo 7 carga demasiados hilos

Hoy reúne contrato social, sanciones, consejos de gobierno, verificación y reproducibilidad (Vukolov), datos sensibles e inflación de la responsabilidad, y fragilidad física. Son seis asuntos con lógicas distintas. Además, la economía de los PID (tarifas, cuotas, costos de salida, qué pasa si una institución deja de pagar) aparece solo de pasada, aunque el original la trataba en «Sostenibilidad y costes operativos».

**Propuesta.** Dividirlo en dos:

- **7. Economía y gobierno de la infraestructura**: modelos de financiamiento, sanciones y jurisdicción, consejos y concentración. Conviene distinguir los tres niveles que propone `authier.txt`: gobierno del estándar, de la resolución y de los registros. Aquí entran los Principles of Open Scholarly Infrastructure (POSI), que Crossref, ROR y ORCID adoptaron y que son la respuesta del propio ecosistema a la crítica de concentración ([Crossref](https://www.crossref.org/blog/crossrefs-board-votes-to-adopt-the-principles-of-open-scholarly-infrastructure/), [ROR](https://ror.org/blog/2020-12-16-aligning-ror-with-posi/), [ORCID](https://info.orcid.org/orcids-self-assessment-of-the-posi-principles)). El capítulo gana si contrasta esa respuesta con la lectura crítica.
- **8. Límites, riesgos y fracasos**: reproducibilidad y verificación, datos sensibles, fragilidad física, más lo que el original tenía en «Limitaciones y desafíos» (enlaces rotos, obsolescencia, preservación). Es el lugar para cumplir otra observación de `authier.txt`: no contar una historia de progreso inevitable.

Para los fracasos hay casos verificables que el libro no usa:

- **ISTC (ISO 21047)**: el identificador normalizado de la obra textual se retiró porque su autoridad de registro dejó de operar y no se encontró reemplazo. Los registros existentes quedaron inaccesibles ([ASIS&T, 2021](https://www.asist.org/2021/07/25/withdrawal-iso-21047-information-and-documentation-international-standard-text-code-istc)). Es el contraejemplo perfecto: una norma ISO que no persistió porque faltó la institución.
- **PURL**: ya está en el capítulo 2 y conviene retomarlo como caso de rescate.
- **SICI**: ya está en el capítulo 3.
- **Migraciones en curso**: el Open Funder Registry se está absorbiendo en ROR ([anuncio de 2023](https://ror.org/blog/2023-09-07-open-funder-registry-transition-ror/); en 2025 Crossref empezó a aceptar ROR en lugar del Funder ID, con la transición todavía incompleta: [ROR](https://ror.org/blog/2025-03-05-using-ror-ids-in-place-of-funder-ids/)). Los IGSN pasaron a ser, en la práctica, DOI de DataCite ([DataCite](https://support.datacite.org/docs/igsn-faq)). Las dos son migraciones de identificadores vivos, que el editor tiene que gestionar.

Con eso, la Parte III queda: Sur Global, economía y gobierno, límites y fracasos, el caso argentino. El caso argentino sigue cerrando, como valora `authier.txt`.

### 1.4 Preservación: un renglón para un problema entero

Hoy la preservación aparece en una línea del anexo bm-30. El original tenía una sección («Preservación digital y PID: una relación problemática») que quedó fuera. Identificar, localizar, garantizar la disponibilidad y preservar son cuatro problemas distintos (punto 7 de `authier.txt`). **Propuesta**: una sección en el nuevo capítulo de límites, con LOCKSS, CLOCKSS, Portico y repositorios. Habría que buscarles fuente, porque el original no las citaba.

### 1.5 Introducción y epílogo no se responden

Tu idea de que el epílogo vuelva a la lógica de la introducción, el cambio social, económico y cultural, exige tocar las dos puntas:

- **La introducción hoy abre con una definición y con los enlaces rotos.** No plantea la pregunta histórica que el epílogo debería devolver. Habría que agregar un primer apartado sobre la transformación de las formas de producir, circular y reconocer el conocimiento, que es la pregunta del libro.
- **El epílogo hoy es una lista de tres tendencias** (metarresolutores, diamante, IA) y una reafirmación de la tesis. Propongo la secuencia de cuatro movimientos de `authier.txt` (de la información a la infraestructura; de lo nacional a lo global; de la publicación como objeto a la publicación como red de relaciones; IA y reorganización del conocimiento), con los metarresolutores pasados al capítulo de límites, donde ya se los analiza como solución parcial.
- **La introducción promete en el epílogo «la agenda del acceso abierto diamante»**: si el epílogo cambia, hay que actualizar ese párrafo.

### 1.6 Partes: la propuesta completa

| Ubicación | Hoy | Propuesta |
|---|---|---|
| Preliminares | Introducción | Introducción con la pregunta histórica de apertura; aclarar que la Parte III no es cronológica |
| Parte I. Orígenes | 1, 2, 3 | 1 (+ bibliografías nacionales), 2 (+ resolución técnica), 3 |
| Parte II. Expansión y alternativas | 4, 5 | 4, 5 (actualizado), **6. Libros y revistas** (nuevo, ver punto 2) |
| Parte III. Disputas del presente | 6, 7, 8 | 7. Sur Global; 8. Economía y gobierno; 9. Límites, riesgos y fracasos; 10. Caso argentino |
| Posliminares | Epílogo, catálogo, guía, glosario | Epílogo reescrito; catálogo con clasificación y estado; **dos guías** (libros y revistas); glosario; siglas; bibliografía; índices |

Son dos capítulos nuevos. Uno sale de dividir el 7 y el otro es el de libros y revistas. Mantiene las tres partes.

## 2. Libros y revistas: la separación que falta

La introducción dice que el libro es para editores «de libros y revistas», pero el cuerpo no distingue los dos mundos. Tampoco lo hace el anexo bm-30: tiene una sección «Libros» y no tiene una sección «Revistas», y todo el resto (referencias, ORCID, JATS) está pensado desde el artículo.

### 2.1 Dónde ubicarlo

Hay dos caminos. Recomiendo el primero:

- **Capítulo en la Parte II («Libros y revistas: dos lógicas de identificación»)**, después de la expansión. Cronológicamente encaja: la divergencia empieza con el DOI. El SICI era solo para seriadas y el DOI se adoptó primero en revistas. Respeta la lectura lineal.
- **Una Parte IV práctica** antes de los posliminares. Sirve mejor a la consulta, pero rompe la cronología que decidiste.

Sea cual sea la elección, el anexo bm-30 se divide en dos guías, una para libros y otra para revistas.

### 2.2 Diferencias operativas, con base documental

- **Unidad que se identifica.**
  - *Revista*: el título lleva ISSN (con ISSN-L para vincular los formatos), y cada artículo lleva su DOI.
  - *Libro*: la edición y el formato llevan ISBN, el libro completo lleva DOI y cada capítulo puede llevar el suyo.
  - *Obra*: no hay identificador vigente. El ISTC se retiró ([ASIS&T](https://www.asist.org/2021/07/25/withdrawal-iso-21047-information-and-documentation-international-standard-text-code-istc)).
- **El formato no se trata igual en el ISBN y en el DOI.** El ISBN exige un número por formato. Crossref recomienda, en cambio, un solo DOI para todos los formatos, salvo que el formato cambie la manera de citar, y un DOI nuevo solo para versiones o ediciones mayores ([Crossref, libros y capítulos](https://www.crossref.org/documentation/principles-practices/books-and-chapters)). El anexo bm-30 dice «ISBN por formato» y «DOI por libro y por capítulo» sin señalar esa diferencia, que es justo la que confunde a un editor.
- **Colecciones.** Una colección monográfica puede llevar ISSN. Cada volumen lleva su ISBN, y los dos números se imprimen juntos ([Library of Congress, ISSN](https://www.loc.gov/issn/issnbro.html)). Es el punto donde libros y revistas se cruzan, y el libro no lo menciona.
- **ISBN-A.** Es un DOI construido a partir del ISBN (`10.978.12345/99990`) que solo pueden asignar las agencias de registro de DOI que además son agencias del ISBN ([DOI Foundation](https://www.doi.org/factsheets/ISBN-A.html)). Sirve para discutir la integración entre ISBN y DOI.
- **Marcado XML.** Para revistas existe JATS. Para libros, la extensión BITS (Book Interchange Tag Suite, versión vigente 2.2: [NLM](https://jats.nlm.nih.gov/extensions/bits/versions.html)). El anexo bm-30 solo menciona JATS. Para gbpublisher, que trabaja con libros, la mención es casi obligada.
- **Metadatos abiertos de libros.** Thoth es una infraestructura de metadatos abiertos para libros en acceso abierto ([presentación](https://zenodo.org/record/5544067)). En revistas, ese papel lo cumplen el depósito en Crossref y OAI-PMH.
- **Integridad y versiones.** En revistas, la unidad que se corrige o retracta es el artículo, y la infraestructura existe: Crossref compró y abrió la base de Retraction Watch en 2023 ([Crossref](https://www.crossref.org/blog/news-crossref-and-retraction-watch/)). En libros, la lógica es la edición y la reimpresión.
- **Calidad e indexación.** Las revistas tienen DOAJ, Latindex, SciELO y Redalyc. Los libros en acceso abierto tienen DOAB y su servicio PRISM, que informa el tipo de revisión por pares ([DOAB, PRISM](https://doabooks.org/en/article/prism)). Los sistemas de evaluación pesan muy distinto unos y otros, y eso condiciona qué identificadores se piden.
- **Costos.** La tarifa por DOI pesa distinto: un número de revista tiene diez o quince artículos, mientras que una obra colectiva puede tener treinta capítulos más el libro. Habría que verificar las tarifas vigentes de Crossref antes de dar cifras.

### 2.3 Diferencias de política editorial

- **Continuidad.** Una revista sobrevive a sus editores y puede cambiar de editorial, lo que plantea la pregunta de quién mantiene los DOI del archivo histórico. Un libro es una decisión única, aunque tenga reediciones. *(Crossref tiene un procedimiento de transferencia de títulos; hay que verificarlo antes de escribirlo.)*
- **Autoría.** En revistas, ORCID está casi institucionalizado. En obras colectivas, cada autor de capítulo necesita el suyo y el compilador tiene otro rol, lo que lleva a la taxonomía de contribuciones CRediT.
- **El caso argentino lo hace visible, y es un argumento fuerte para el capítulo 8 (o el 10).** El ISSN lo administra el CAICYT, del CONICET, un organismo público, y sobre ese registro se apoya ARK-CAICYT. El ISBN lo administra la Cámara Argentina del Libro, una entidad gremial privada (eso ya está en el capítulo 8). Es decir: **las revistas argentinas tienen una vía pública y gratuita de identificación persistente; los libros no.** El libro tiene todos los datos para decirlo y no lo dice.

## 3. Identificadores nuevos o en desarrollo

Clasificados por su estado al 16/11/2026, la fecha de corte del libro. «Consolidado» quiere decir que hay norma publicada o servicio en producción. «Emergente» quiere decir que es una propuesta, un borrador o un piloto.

### 3.1 Consolidados que el libro no menciona o menciona desactualizados

| Identificador o hecho | Estado | Dónde va | Fuente |
|---|---|---|---|
| **DOI como norma ISO 26324** (2012, revisada en 2022) | Consolidado | Cap. 3 y catálogo | [ISO 26324:2022](https://webstore.ansi.org/standards/iso/iso263242022) |
| **Otras agencias de registro de DOI** además de Crossref y DataCite (mEDRA, JaLC, KISTI, CNKI, Airiti, la Oficina de Publicaciones de la UE, entre otras) | Consolidado | Caps. 3 y 7 | Lista oficial en doi.org *(por verificar una por una)* |
| **Crossref Grant IDs** (DOI para subvenciones, Grant Linking System) | Consolidado | Cap. 5 | [Crossref GLS](https://crossref.org/services/grant-linking-system/), [200 000 subvenciones](https://www.crossref.org/blog/from-commitment-to-connection-200000-grants-in-the-scholarly-record/) |
| **RAiD como norma ISO 23527:2022** | Consolidado | Cap. 5 y catálogo | [ISSN International Centre](https://www.issn.org/newsletter_issn/new-iso-standard-published-for-the-research-activity-identifier-raid/), [ISO](https://www.iso.org/standard/75931.html) |
| **SWHID como norma ISO/IEC 18670** (23/04/2025) | Consolidado | Cap. 5 y catálogo | [OpenChain](https://openchainproject.org/news/2025/04/29/from-heritage-to-hash-swhid-becomes-a-global-iso-iec-standard), [ISO](https://www.iso.org/standard/89985.html) |
| **ISCC, ISO 24138:2024** (el libro da la norma pero no el año) | Consolidado | Cap. 5 | [ISO](https://www.iso.org/standard/77899.html), [NISO](https://www.niso.org/niso-io/2024/06/introducing-newest-iso-identifier-standard) |
| **IGSN, hoy DOI de DataCite** | Consolidado; cambia la ficha | Cap. 5 y catálogo | [DataCite](https://support.datacite.org/docs/igsn-faq) |
| **Funder Registry → ROR** | En transición | Caps. 5 y 9 (fracasos/migraciones) | [ROR 2023](https://ror.org/blog/2023-09-07-open-funder-registry-transition-ror/), [ROR 2025](https://ror.org/blog/2025-03-05-using-ror-ids-in-place-of-funder-ids/) |
| **ISBN-A** | Consolidado, poco adoptado | Cap. de libros y revistas | [DOI Foundation](https://www.doi.org/factsheets/ISBN-A.html) |
| **ISTC retirado** | Fracaso documentado | Cap. de límites | [ASIS&T](https://www.asist.org/2021/07/25/withdrawal-iso-21047-information-and-documentation-international-standard-text-code-istc) |

### 3.2 En desarrollo o emergentes

| Identificador | Estado | Por qué importa | Fuente |
|---|---|---|---|
| **DID v1.1 (W3C)** | Candidate Recommendation del 05/03/2026; el libro cita la 1.0 de 2022. Hay que confirmar si llegó a Recommendation antes del 16/11 | Caps. 5 y 6 | [W3C](https://www.w3.org/TR/did/upcoming) |
| **ARK en el IETF** | Sigue como Internet-Draft (versión 44, octubre de 2026). El libro dice «en revisión continua»; habría que citar la versión vigente a la fecha de corte | Cap. 4 | [IETF](https://datatracker.ietf.org/doc/html/draft-kunze-ark-44) |
| **CSTR (China) y su alianza con ORCID** | ORCID anunció una alianza estratégica con la plataforma CSTR, de Pekín, el 16/07/2026. No pude leer el alcance completo | Cap. 4 (China) y cap. 7 (geopolítica): un sistema nacional que negocia con el ecosistema dominante | [ORCID](https://info.orcid.org/tag/cstr/) *(por leer completo)* |
| **dPID** (DeSci Labs, sobre IPFS) | Emergente, en producción en su nicho | Cap. 6, junto a dARK, como descentralización desde fuera de las bibliotecas | [DeSci docs](https://docs.desci.com/technical-background/persistent-identifiers-101), [Scholarly Kitchen 2024](https://scholarlykitchen.sspnet.org/2024/03/14/guest-post-navigating-the-drift-persistence-challenges-in-the-digital-scientific-record-and-the-promise-of-dpids/) |
| **AICID** (identificador de «científicos IA», Vidal y Monperrus) | Propuesta en libro blanco, julio de 2026, con prototipo alfa | Epílogo (IA y autoría): pide vincular cada agente IA con un operador humano con ORCID | [arXiv 2606.28756](https://arxiv.org/pdf/2606.28756) |
| **AIDOI** | Registro de participación de IA en obras. Operador no confirmado (dominio de HBKU, Catar). No consta que sea un DOI registrado | Epílogo. Citar con cautela o no citar | [FAQ](https://hikma.hbku.edu.qa/aidoi/faq) |
| **C2PA / Content Credentials** | Especificación de procedencia de contenidos, no un PID en sentido estricto | Epílogo: procedencia de contenidos generados | [C2PA](https://c2pa.org/wp-content/uploads/sites/33/2025/10/content_credentials_wp_0925.pdf) |
| **Estrategias nacionales de PID** (Australia 2024, Reino Unido/Jisc, grupo de trabajo de la RDA, OCDE) | Política pública en curso | Cap. argentino: la propuesta de la BNMM gana peso si se compara con estrategias nacionales | [Australia](https://zenodo.org/records/10656276/files/Australian%20National%20PID%20Strategy%202024%20-%20Digital.pdf), [Jisc](https://www.jisc.ac.uk/rd/projects/a-national-persistent-identifier-research-strategy), [RDA](https://www.rd-alliance.org/wp-content/uploads/2025/08/National_PID_Strategies_The-Value-of-RDA-for-Policy.pdf), [OCDE](https://www.oecd.org/en/publications/access-to-public-research-data-toolkit_a12e8998-en/national-persistent-identifier-pid-strategy_9f856e89-en.html) |

### 3.3 Un dato pendiente que se resuelve

**Hoja de ruta de Bengaluru.** El anotador la deja sin fecha porque el original daba 2024, diciembre de 2024 y febrero de 2026. La 3.ª Cumbre Global sobre Acceso Abierto Diamante se hizo en Bengaluru del 2 al 6 de febrero de 2026, y el documento final (*Bengaluru Roadmap and Action Plan*) se difundió en mayo de 2026 ([cOAlition S, 15/05/2026](https://www.coalition-s.org/bengaluru-roadmap-and-action-plan-on-diamond-open-access/), [Science Europe](https://scienceeurope.org/our-resources/bengaluru-roadmap-and-action-plan-on-diamond-open-access/)). Las referencias del original a «Bangalore 2024» son erróneas. **Aviso**: el resumen de cOAlition S enumera **seis** áreas de acción, y el epílogo presenta **cuatro** líneas. Hay que cotejar el epílogo con el texto completo de la hoja de ruta antes de dejarlo así.

## 4. Fricciones puntuales del texto

- **Terminología: «resolutor» frente a «metaresolvedor».** Los capítulos 2 a 4 usan «resolutor»; el epílogo y el glosario, «metaresolvedor». Hay que elegir una familia. Si se elige *resolutor*, el compuesto se escribe «metarresolutor», con *rr*, por la regla de la r inicial tras prefijo.
- **«El DOI depende de organizaciones sujetas a las leyes de un solo país»** (introducción). Vale para Crossref, no para el sistema DOI entero, que tiene agencias de registro en varias jurisdicciones. El argumento geopolítico se sostiene igual, pero mejor formulado: lo dominante es Crossref.
- **Capítulo 7, consejos de gobierno.** Toda la sección de nombres (Pentz, Buys, Chodacki, Oscar Donde) y la afirmación de que «la presidencia, la tesorería y la secretaría» están en manos del Norte no tienen ninguna cita. Para un libro con aparato sólido, cada cargo necesita la página de gobierno con fecha de consulta. El anotador decía, además, que los nombres individuales de los consejos se habían apartado; en el texto quedaron varios.
- **Capítulo 6.** El «ciclo de extractivismo académico» (Zenodo y Figshare como destino del Sur) no tiene fuente. Necesita una cita o pasar a ser una tesis explícita de los autores.
- **Capítulo 3.** Dice que el SICI estaba «bien adoptado»: no hay fuente para la adopción.
- **Catálogo.** La ficha del ISSN-L remite al capítulo 1, pero el capítulo 1 no lo menciona. El ePIC aparece en el capítulo 5 y no tiene ficha. Propongo sumar dos columnas a todas las fichas: tipo de entidad (la clasificación transversal que sugiere `authier.txt`) y estado (consolidado, en transición, emergente, retirado).
- **Capítulo 1.** Al ISBN le falta el paso de 10 a 13 dígitos (2007). Para un estudiante es un dato que explica los ISBN viejos que todavía circulan.
- **Capítulo 5.** RAiD «desarrollado por el ARDC»: conviene agregar que es una norma ISO desde 2022 (ver 3.1).

## 5. Para los dos públicos

- **Estudiantes.** Cerrar cada capítulo con un recuadro «En el trabajo editorial» que traduzca la lección a una decisión concreta. Sumar ejemplos reales: un registro DOI con sus metadatos y un fragmento de JATS o BITS. Marcar los términos del glosario en su primera aparición.
- **Editores con experiencia.** Lo que más van a buscar: resolución múltiple, transferencia de títulos, migración de plataforma, DOI por capítulo frente a DOI por libro, Crossmark y retractaciones, ROR en lugar de Funder ID. Hoy casi nada de eso está.
- **Instrumentos de consulta.** Además del glosario: siglas, índice de conceptos, onomástico y de autores citados. Coincide con `authier.txt`. El proyecto LaTeX ya genera `names.idx` y tiene `concepto.idx` y `onomastico.idx` vacíos: la infraestructura existe, falta marcar.

## 6. Orden de trabajo sugerido

1. Confirmar si el original tiene texto nuevo posterior al 16/11.
2. Decidir la estructura: las partes, el capítulo de libros y revistas y la división del capítulo 7.
3. Reescribir la introducción y el epílogo juntos.
4. Actualizar los capítulos 5 y el catálogo con lo de 3.1.
5. Resolver las citas faltantes del punto 4 antes de que entren al ABM.
6. Regenerar el canónico y limpiar los XML huérfanos.

Nada de esto se ejecutó. Los datos marcados «por verificar» necesitan una lectura de la fuente primaria antes de entrar al texto.
