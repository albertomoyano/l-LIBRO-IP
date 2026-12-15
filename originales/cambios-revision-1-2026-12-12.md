# Cambios aplicados en la primera revisión (12/12/2026)

Revisión hecha sobre el borrador del 16/11/2026 de `front-matter/`, `articulos/` y `back-matter/`, a partir del informe de fricciones del mismo día. El original de `originales/` no se usó como fuente: según Alberto, su único cambio fue el orden de los autores.

Todo está en git: `git diff` muestra cada cambio, y `git checkout -- <archivo>` vuelve atrás uno por uno.

## 1. Lo que hay que hacer a mano antes de compilar

**Borrar tres archivos que quedaron obsoletos.** No puedo borrar archivos desde aquí. Su contenido pasó a los capítulos nuevos con otra numeración:

    git rm articulos/a-06-sur-global-y-descentralizacion.md \
           articulos/a-07-gobernanza-y-geopolitica.md \
           articulos/a-08-el-caso-argentino.md

**Actualizar la base del proyecto** (títulos de capítulo y `partes_libro`):

| Archivo | Título propuesto | Parte |
|---|---|---|
| a-01 a a-03 | sin cambios | I. Orígenes |
| a-04, a-05 | sin cambios | II. Expansión y alternativas |
| a-06-libros-y-revistas.md | Libros y revistas: dos lógicas de identificación | II |
| a-07-sur-global-y-descentralizacion.md | el del antiguo a-06 | III. Disputas del presente |
| a-08-economia-y-gobierno.md | Economía y gobierno de la infraestructura | III |
| a-09-limites-riesgos-y-fracasos.md | Límites, riesgos y fracasos | III |
| a-10-el-caso-argentino.md | el del antiguo a-08 | III |
| bm-10-EPILOGO.md | se mantiene; el subtítulo «Horizontes: metaresolvedores, Bangalore e IA» ya no corresponde | |
| bm-15-POSDATA.md | Posdata: la formación de los editores | |
| bm-30-GUIA-FLUJO-EDITORIAL.md | Anexo: decisiones comunes del flujo editorial | |
| bm-31-GUIA-LIBROS.md | Anexo: guía para libros | |
| bm-32-GUIA-REVISTAS.md | Anexo: guía para revistas | |

**Regenerar el canónico** y borrar los JATS y LaTeX huérfanos (los de minúsculas `c-fm-10-introduccion.xml`, etc., y los de los tres archivos que se borran).

**Actualizar `l-LIBRO-IP.md`**: el esqueleto y la descripción del epílogo.

## 2. Cambios por archivo

### fm-10-INTRODUCCION.md

- Nuevo apartado de apertura, «Una pregunta sobre el cambio»: plantea el cambio social, económico y cultural que el epílogo retoma.
- «El DOI depende de organizaciones sujetas a las leyes de un solo país» pasa a decir Crossref, porque el sistema DOI tiene agencias en varias jurisdicciones (ver a-03).
- El público se amplía a quienes se forman para el oficio, y se anuncia el tratamiento separado de libros y revistas.
- Nueva descripción de la organización (diez capítulos), con la aclaración de que la Parte III no es cronológica.
- «Cómo leerlo» describe los anexos nuevos y el campo de estado del catálogo.

### a-01-antes-de-lo-digital.md

- Nueva sección «Las bibliotecas nacionales y el registro de lo publicado». Trae de a-08 las definiciones generales: Fernández de Zamora, Line, Orera, bibliografía nacional, agencia bibliográfica nacional y depósito legal. Lo propiamente argentino quedó en a-10.
- ISBN: el paso de 10 a 13 dígitos el 1/1/2007. Clave nueva `isbninternational2017`.
- ISSN: se agrega el ISSN-L (revisión de 2007 de la ISO 3297). Clave nueva `iso3297b`.
- «Tres experiencias» pasa a «cuatro».

### a-02-la-web-de-los-noventa.md

- Nueva sección «Cómo funciona la resolución». Distingue identificación, resolución (redirección HTTP) y localización; metadatos y destino; resolución múltiple; resolución en niveles en el Handle System. Fija la distinción entre persistencia del identificador y persistencia del objeto. Claves nuevas: `fielding2022`, `crossref2026a`.
- PURL: remite al capítulo 9.

### a-03-el-doi-y-la-industria-editorial.md

- El DOI como ISO 26324 (2012, revisada en 2022). Clave nueva `iso26324`.
- Lista de las agencias de registro del DOI. Clave nueva `doifoundation2026b`.
- SICI: se quitó «bien adoptado», que no tenía fuente.
- Remisión al capítulo 6.

### a-04-alternativas-publicas.md

- ARK: se aclara que sigue como Internet-Draft y no es RFC.
- China: se agrega CSTR y su alianza con ORCID (julio de 2026). Clave nueva `orcid2026`.
- Remisiones renumeradas (7→8; epílogo→9).

### a-05-ampliacion-del-ecosistema.md

- Nueva sección «Financiamiento: financiadores y subvenciones»: la transición del Open Funder Registry a ROR y los Grant IDs de Crossref. Claves nuevas: `ror2023`, `ror2025b`, `gaudiosopedraza2026`.
- IGSN: hoy se registra en DataCite y funciona como DOI. Clave `datacite2026`.
- RAiD: ISO 23527 (2022). Clave `iso23527`.
- SWHID: ISO/IEC 18670 (abril de 2025). Clave `iso18670`.
- ISCC: año de la norma (2024) y modo de generación. Clave `iso24138`.
- El cierre ahora lleva al capítulo 6 en lugar de a la Parte III.

### a-06-libros-y-revistas.md (nuevo)

Unidad de identificación, formatos y versiones (ISBN por formato y DOI único), colecciones (ISSN + ISBN), ISBN-A, marcado (JATS y BITS), metadatos abiertos (Thoth), integridad (Retraction Watch), indexación (DOAJ, DOAB y PRISM), autoría (CRediT), preservación (Laakso et al.), dos políticas editoriales y la asimetría argentina (ISSN público frente a ISBN privado). Claves nuevas: `asist2021`, `loc2026`, `doifoundation2026a`, `nlm2026`, `mosterd2021`, `crossref2023`, `doab2026`, `niso2022`, `laakso2021`.

### a-07-sur-global-y-descentralizacion.md (antes a-06)

- El «ciclo de extractivismo académico» queda presentado como interpretación de los autores, porque no tiene fuente.
- DID: se agrega la versión 1.1 (recomendación candidata, marzo de 2026). Clave `w3c2026`.
- El cierre lleva a economía y gobierno.

### a-08-economia-y-gobierno.md (nuevo, sale del antiguo a-07)

- Se conservan: contrato social, sanciones y jurisdicción, consejos de gobierno, «las mismas personas, los mismos nodos».
- Secciones nuevas: «Quién paga la persistencia» (modelos de financiamiento y costo de salida), «Tres niveles de gobierno» (estándar, resolución, registros) y «La respuesta del propio ecosistema» (POSI). Claves nuevas: `bilder2020`, `ror2020`, `orcid2024`.
- Pasaron a a-09: reproducibilidad y verificación, datos sensibles, fragilidad física.

### a-09-limites-riesgos-y-fracasos.md (nuevo)

- «Lo que un identificador no garantiza»: existencia, resolución, metadatos, correspondencia, actualización, preservación.
- «Identificar no es preservar»: LOCKSS, CLOCKSS, Portico, red de PKP. Claves `lockss2026`, `laakso2021`.
- Del antiguo a-07: reproducir o confiar, datos sensibles, fragilidad física.
- Del antiguo epílogo: metarresolutores.
- «Fracasos, rescates y migraciones»: SICI, ISTC, PURL, PersID, Funder Registry→ROR, IGSN→DataCite.

### a-10-el-caso-argentino.md (antes a-08)

- La sección general sobre bibliotecas nacionales se reemplazó por un resumen que remite al capítulo 1. Se conserva el párrafo latinoamericano (Soriano).
- Nueva sección «Revistas con vía pública, libros sin ella».
- Estrategias nacionales de PID: Australia, 2024. Clave `ardc2024`.
- La propuesta URN:NBN se vincula con ese hueco de los libros.
- El cierre lleva al epílogo nuevo.

### bm-10-EPILOGO.md

- Reescrito en cuatro movimientos, como cierre de la pregunta de la introducción.
- Bengaluru: fecha corregida (cumbre del 2 al 6 de febrero de 2026; documento de mayo de 2026). Ahora dice «seis áreas de acción» y resume solo lo que el documento dice sobre identificadores, metadatos, centros regionales e IA. Las «cuatro líneas» anteriores no coincidían con el texto.
- IA: AICID y C2PA, presentados como emergentes. Claves `vidal2026`, `c2pa2025`.
- Los metarresolutores pasaron a a-09.

### bm-15-POSDATA.md (nuevo; reescrito el 13/12/2026)

Posdata decidida por Alberto: va después del epílogo y no como anexo. Después de leerla, Alberto la reorientó, y quedó en una página (unas 400 palabras). Presenta la publicación como objeto editorial, bibliográfico e informático; explica que las tres dimensiones se condicionan entre sí y los tres desencuentros posibles; aclara que no se trata de convertir a los editores en bibliotecarios ni en programadores; cierra con su pregunta y remite a un trabajo aparte. Se quitaron los «siete saberes» y la sección sobre las carreras argentinas, que pasó al ensayo. Usa `otlet1934`. La clave `bhaskar2013` ya no se usa en el libro.

### ensayo/formacion-editores-objeto-de-conocimiento.md (fuera del libro)

Ensayo aparte, de unas 2400 palabras, en la carpeta `ensayo/` de la raíz del proyecto, fuera de las carpetas que procesa gbpublisher. Su eje es la reflexión de Alberto sobre la tríada:
- antecedentes en Otlet (1934) y Briet (1951);
- la hipótesis de una formación ligada a la producción del libro;
- el relevamiento de carreras argentinas como campo de indagación;
- la convivencia de Edición y Bibliotecología/Ciencia de la Información en la FFyL de la UBA, sin materias compartidas en los documentos consultados (falta el plan completo de Edición para confirmarlo);
- la propuesta de incorporar contenidos de bibliotecología;
- la pregunta final.

Autoría: Alberto Moyano. Decisión del 13/12/2026: el ensayo queda fuera del libro y se publicará como artículo en el blog Estudio 2A. La posdata remite a él («Uno de los autores, Alberto Moyano, desarrolla esta reflexión en un artículo aparte»). Cuando exista la URL, hay que agregar la referencia en la posdata. Claves nuevas: `briet1951`, `uba2024`, `uba2026`.

Hay que confirmar si la «Tecnicatura Universitaria en Edición» de la UNER es otra carrera o una denominación anterior de la de Producción Editorial. Tampoco se verificaron la duración ni el título de la carrera de Edición de la UBA.

### bm-20-CATALOGO-DE-PID.md

- Campo «Estado» en cada ficha (consolidado, en transición, emergente, retirado).
- Fichas nuevas: ISBN-A, ISTC, ePIC, identificador de financiador, Crossref Grant ID, CSTR, AICID y C2PA.
- Actualizados: DOI (norma, agencias), IGSN, RAiD, SWHID, ISCC, DID, ROR y las remisiones a capítulos.

### bm-30, bm-31, bm-32

- bm-30 queda con lo común. Se agregaron financiadores con ROR, DOI de subvención, retractaciones, costo de salida y preservación.
- bm-31 (libros) y bm-32 (revistas) son nuevos.

### bm-40-GLOSARIO.md

- «Metaresolvedor» pasa a «Metarresolutor», para unificar con «resolutor» en todo el libro.
- Entradas nuevas: BITS, colección, destino, JATS, migración de identificadores, página de aterrizaje, POSI, preservación digital, resolución múltiple.

## 3. Pendientes que no resolví

- **a-08, consejos de gobierno.** Los cargos (Pentz, Buys, Chodacki, Oscar Donde) y la afirmación sobre presidencias, tesorerías y secretarías siguen sin cita. Hace falta citar la página de gobierno de cada organización con fecha de consulta, o quitar los nombres. El anotador decía que los nombres individuales se habían apartado, pero en el texto quedaron.
- ~~CAICYT como centro nacional del ISSN~~: confirmado por Alberto el 12/12/2026. El CAICYT sigue siendo el centro nacional del ISSN.
- **Elementos JATS y BITS** de las guías (`pub-id`, `contrib-id`, `institution-id`, `isbn`, `issn`, `issn-l`): verificar contra JATS 1.4 y BITS 2.2.
- **Guía para revistas.** La regla de que un cambio significativo de título puede requerir un ISSN nuevo es práctica conocida, pero no la cité.
- **Siglas e índices.** No se agregaron todavía: hay que marcar en el texto.
- **Citas textuales en idioma original.** Sigue pendiente lo que listaba el anotador.

## 4. Claves provisorias nuevas

Mismo formato que `referencias-claves-provisorias.md`. **Verificada** quiere decir que leí la fuente en línea; **por verificar** quiere decir que el dato viene de conocimiento general y hay que cotejarlo antes de cargarlo en el ABM.

### ardc2024
- **Usada en:** a-10
- **Autor:** Australian Research Data Commons (ARDC)
- **Título:** Australian National Persistent Identifier Strategy 2024
- **Fecha:** 2024-02
- **Responsable:** Zenodo
- **URL:** https://zenodo.org/records/10656276
- **Verificación:** verificada (fecha de lanzamiento en https://ardc.edu.au/article/national-pid-roadmap-website-launched/). DOI de Zenodo por verificar.

### asist2021
- **Usada en:** a-06, a-09
- **Autor:** Association for Information Science and Technology (ASIS&T)
- **Título:** Withdrawal ISO 21047, Information and documentation – International Standard Text Code (ISTC)
- **Fecha:** 2021-07-25
- **URL:** https://www.asist.org/2021/07/25/withdrawal-iso-21047-information-and-documentation-international-standard-text-code-istc
- **Verificación:** verificada.

### bilder2020
- **Usada en:** a-08
- **Autor:** Geoffrey Bilder
- **Título:** Crossref's Board votes to adopt the Principles of Open Scholarly Infrastructure
- **Fecha:** 2020-12-02 (votación del consejo: 2020-11-11)
- **Responsable:** Crossref (blog)
- **URL:** https://www.crossref.org/blog/crossrefs-board-votes-to-adopt-the-principles-of-open-scholarly-infrastructure/
- **Verificación:** verificada.

### c2pa2025
- **Usada en:** bm-10
- **Autor:** Coalition for Content Provenance and Authenticity (C2PA)
- **Título:** documento técnico sobre Content Credentials (título exacto por verificar)
- **Fecha:** 2025 (por verificar)
- **URL:** https://c2pa.org/wp-content/uploads/sites/33/2025/10/content_credentials_wp_0925.pdf
- **Verificación:** por verificar.

### crossref2023
- **Usada en:** a-06
- **Autor:** Crossref
- **Título:** News: Crossref and Retraction Watch
- **Fecha:** 2023-09 (día por verificar)
- **URL:** https://www.crossref.org/blog/news-crossref-and-retraction-watch/
- **Verificación:** adquisición y apertura confirmadas por fuentes secundarias de septiembre de 2023 (NISO, EASE, LSE). Fecha exacta por verificar.

### crossref2026a
- **Usada en:** a-02, a-06
- **Autor:** Crossref
- **Título:** Books and chapters (Principles and practices)
- **Fecha:** consultada en 2026
- **URL:** https://www.crossref.org/documentation/principles-practices/books-and-chapters
- **Verificación:** verificada (un DOI para todos los formatos; DOI nuevo para versiones mayores; resolución múltiple).

### datacite2026
- **Usada en:** a-05, a-09
- **Autor:** DataCite
- **Título:** IGSN ID FAQ
- **Fecha:** consultada en 2026
- **URL:** https://support.datacite.org/docs/igsn-faq
- **Verificación:** verificada.

### doab2026
- **Usada en:** a-06
- **Autor:** Directory of Open Access Books (DOAB)
- **Título:** PRISM: Peer Review Information Service for Monographs
- **Fecha:** consultada en 2026
- **URL:** https://doabooks.org/en/article/prism
- **Verificación:** existencia y objeto del servicio verificados por los resultados de búsqueda; página no leída completa.

### doifoundation2026a
- **Usada en:** a-06
- **Autor:** DOI Foundation
- **Título:** ISBN-A (factsheet)
- **Fecha:** consultada en 2026
- **URL:** https://www.doi.org/factsheets/ISBN-A.html
- **Verificación:** verificada.

### doifoundation2026b
- **Usada en:** a-03
- **Autor:** DOI Foundation
- **Título:** Registration Agencies
- **Fecha:** consultada en 2026
- **URL:** https://doi.org/registration_agencies.html
- **Verificación:** verificada (once agencias en la página: Airiti, BSI Identify, Chinese DOI, CNKI, Crossref, DataCite, EIDR, HAND, JaLC, Korean DOI Center, mEDRA, OP).

### fielding2022
- **Usada en:** a-02
- **Autores:** Roy T. Fielding; Mark Nottingham; Julian Reschke
- **Título:** HTTP Semantics
- **Serie o número:** RFC 9110 (STD 97)
- **Fecha:** 2022-06
- **DOI:** 10.17487/RFC9110
- **Verificación:** por verificar.

### gaudiosopedraza2026
- **Usada en:** a-05
- **Autora:** Rocío Gaudioso Pedraza
- **Título:** From commitment to connection: 200,000 grants in the scholarly record
- **Fecha:** 2026-06-26
- **Responsable:** Crossref (blog)
- **URL:** https://www.crossref.org/blog/from-commitment-to-connection-200000-grants-in-the-scholarly-record/
- **Verificación:** verificada (Grant Linking System desde 2019; más de 200 000 subvenciones). Los metadatos de la página nombran a Bruce Murray; la firma visible, a Gaudioso Pedraza.

### isbninternational2017
- **Usada en:** a-01, a-06
- **Autor:** International ISBN Agency
- **Título:** ISBN Users' Manual. Seventh Edition
- **Fecha:** 2017
- **URL:** https://www.isbn-international.org/sites/default/files/ISBN%20International%20Users%20Manual%20-%207th%20edition_absolutely_final.docx
- **Verificación:** por verificar en el texto del manual: el cambio a 13 dígitos el 1/1/2007 y el ISBN por formato.

### iso18670
- **Usada en:** a-05
- **Autor:** ISO/IEC
- **Título:** ISO/IEC 18670:2025, SoftWare Hash IDentifier (SWHID)
- **Fecha:** 2025-04-23
- **URL:** https://www.iso.org/standard/89985.html
- **Verificación:** verificada (fecha según OpenChain: https://openchainproject.org/news/2025/04/29/from-heritage-to-hash-swhid-becomes-a-global-iso-iec-standard). Título exacto de la norma por verificar.

### iso23527
- **Usada en:** a-05
- **Autor:** ISO
- **Título:** ISO 23527:2022, Information and documentation — Research activity identifier (RAiD)
- **Fecha:** 2022
- **URL:** https://www.iso.org/standard/75931.html
- **Verificación:** verificada según el ISSN International Centre, que la da como publicada en 2023 con designación 2022. Título exacto por verificar.

### iso24138
- **Usada en:** a-05
- **Autor:** ISO
- **Título:** ISO 24138:2024, Information and documentation — International Standard Content Code (ISCC)
- **Fecha:** 2024-05
- **URL:** https://www.iso.org/standard/77899.html
- **Verificación:** verificada (NISO, junio de 2024).

### iso26324
- **Usada en:** a-03
- **Autor:** ISO
- **Título:** ISO 26324:2022, Information and documentation — Digital object identifier system
- **Fecha:** 2022 (primera edición, 2012)
- **Verificación:** la edición de 2022 está verificada (ANSI Webstore). La primera edición de 2012 está por verificar.

### iso3297b
- **Usada en:** a-01
- **Autor:** ISO
- **Título:** ISO 3297:2007, Information and documentation — International standard serial number (ISSN)
- **Fecha:** 2007
- **Verificación:** por verificar (que la edición de 2007 introdujo el ISSN-L).

### laakso2021
- **Usada en:** a-06, a-09
- **Autores:** Mikael Laakso; Lisa Matthias; Najko Jahn
- **Título:** Open is not forever: A study of vanished open access journals
- **Revista:** Journal of the Association for Information Science and Technology
- **Fecha:** 2021
- **Preprint:** arXiv:2008.11933
- **Verificación:** datos y cifras verificados sobre el preprint. DOI de la revista por verificar.

### loc2026
- **Usada en:** a-06
- **Autor:** Library of Congress, U.S. ISSN Center
- **Título:** ISSN (folleto informativo)
- **Fecha:** consultada en 2026
- **URL:** https://www.loc.gov/issn/issnbro.html
- **Verificación:** verificada (colecciones monográficas con ISSN; ISBN e ISSN juntos).

### lockss2026
- **Usada en:** a-09
- **Autor:** LOCKSS Program
- **Título:** History
- **Fecha:** consultada en 2026
- **URL:** https://www.lockss.org/about/history
- **Verificación:** verificada (1999, Stanford, Victoria Reich y David S. H. Rosenthal).

### mosterd2021
- **Usada en:** a-06
- **Autor:** Tom Mosterd
- **Título:** Introducing Thoth: Open Metadata and Four Use-Cases for Open Access Books
- **Fecha:** 2021-09-23
- **Responsable:** Zenodo
- **URL:** https://zenodo.org/record/5544067
- **Verificación:** verificada.

### niso2022
- **Usada en:** a-06
- **Autor:** NISO
- **Título:** ANSI/NISO Z39.104-2022, CRediT, Contributor Roles Taxonomy
- **Fecha:** 2022
- **Verificación:** por verificar (número de norma y los catorce roles).

### nlm2026
- **Usada en:** a-06
- **Autor:** National Center for Biotechnology Information (NCBI), National Library of Medicine
- **Título:** Book Interchange Tag Set: JATS Extension. Versions
- **Fecha:** consultada en 2026
- **URL:** https://jats.nlm.nih.gov/extensions/bits/versions.html
- **Verificación:** verificada (versión vigente: 2.2).

### orcid2024
- **Usada en:** a-08
- **Autor:** ORCID
- **Título:** ORCID's self-assessment of the POSI principles
- **Fecha:** 2024-10-15
- **URL:** https://info.orcid.org/orcids-self-assessment-of-the-posi-principles
- **Verificación:** verificada.

### orcid2026
- **Usada en:** a-04
- **Autor:** ORCID
- **Título:** comunicado sobre la alianza estratégica con CSTR (título exacto por verificar)
- **Fecha:** 2026-07-16
- **URL:** https://info.orcid.org/tag/cstr/
- **Verificación:** fecha y existencia verificadas. El contenido de la alianza no se pudo leer: verificar antes de ampliar el texto.

### ror2020
- **Usada en:** a-08
- **Autor:** Research Organization Registry (ROR)
- **Título:** Aligning ROR with POSI
- **Fecha:** 2020-12-16
- **URL:** https://ror.org/blog/2020-12-16-aligning-ror-with-posi/
- **Verificación:** fecha tomada de la URL; contenido por leer.

### ror2023
- **Usada en:** a-05, a-09
- **Autor:** Research Organization Registry (ROR)
- **Título:** Open Funder Registry to transition to the Research Organization Registry (ROR)
- **Fecha:** 2023-09-07
- **URL:** https://ror.org/blog/2023-09-07-open-funder-registry-transition-ror/
- **Verificación:** verificada.

### ror2025b
- **Usada en:** a-05, a-09
- **Autor:** Research Organization Registry (ROR)
- **Título:** Using ROR IDs in place of Funder IDs
- **Fecha:** 2025-03-05 (según la URL)
- **URL:** https://ror.org/blog/2025-03-05-using-ror-ids-in-place-of-funder-ids/
- **Verificación:** contenido verificado; fecha tomada de la URL.

### vidal2026
- **Usada en:** bm-10
- **Autores:** Clément Vidal; Martin Monperrus
- **Título:** AICID: Unique Identifiers for AI Scientists
- **Fecha:** 2026-07-01
- **Serie o número:** arXiv:2606.28756
- **Verificación:** verificada.

### w3c2026
- **Usada en:** a-07
- **Autor:** W3C
- **Título:** Decentralized Identifiers (DIDs) v1.1. W3C Candidate Recommendation Snapshot
- **Fecha:** 2026-03-05
- **URL:** https://www.w3.org/TR/2026/CR-did-1.1-20260305
- **Verificación:** verificada. Al 12/12/2026 seguía como recomendación candidata.

### bengaluru2026 (clave existente: datos actualizados)
- **Autor:** International Overseeing Committee (coord. Lidia Borrell-Damián, Science Europe, y Sridhar Gutam, ICAR-IIHR)
- **Título:** Bengaluru Roadmap and Action Plan on Diamond Open Access
- **Fecha:** 2026-05
- **DOI:** 10.5281/zenodo.20168763
- **Verificación:** verificada sobre el PDF de Science Europe (seis áreas de acción; el área 4 trata identificadores, metadatos y centros de capacidades; hay una sección sobre el uso responsable de la IA).

### bhaskar2013
- **Usada en:** bm-15
- **Autor:** Michael Bhaskar
- **Título:** The Content Machine: Towards a Theory of Publishing from the Printing Press to the Digital Network
- **Fecha:** 2013-10
- **Editorial:** Anthem Press
- **ISBN:** 9780857281111
- **Verificación:** datos bibliográficos verificados (Anthem Press, SUDOC). La posdata solo lo cita como teoría de la edición más amplia que el trabajo sobre el texto; si se quiere precisar su tesis, hay que leer el libro.

### lammey2018
- **Usada en:** bm-15
- **Autores:** Rachael Lammey; Dom Mitchell; Fiona Counsell
- **Título:** Metadata 2020: A collaborative effort to improve metadata quality in scholarly communications
- **Fecha:** 2018-11-20
- **Revista o serie:** Septentrio Conference Series, n.º 1 (13th Munin Conference on Scholarly Publishing)
- **URL:** https://septentrio.uit.no/index.php/SCS/article/view/4471
- **Verificación:** verificada.

### uba2025a
- **Usada en:** bm-15
- **Autor:** Universidad de Buenos Aires, Facultad de Filosofía y Letras, carrera de Edición
- **Título:** Edición Editorial (código 0914). Programa, primer cuatrimestre de 2025
- **URL:** https://edicion.filo.uba.ar/sites/edicion.filo.uba.ar/files/0914%20-%20EDICI%C3%93N%20EDITORIAL.pdf
- **Verificación:** verificada. No menciona ISBN, DOI, metadatos, identificadores ni XML.

### uba2025b
- **Usada en:** bm-15
- **Autor:** Universidad de Buenos Aires, Facultad de Filosofía y Letras, carrera de Edición
- **Título:** Edición de Publicaciones Periódicas (código 0922). Programa, primer cuatrimestre de 2025
- **URL:** https://edicion.filo.uba.ar/sites/edicion.filo.uba.ar/files/0922%20-%20EDICI%C3%93N%20DE%20PUBLICACIONES%20PERI%C3%93DICAS.pdf
- **Verificación:** verificada. No menciona ISSN, DOI, metadatos, OJS ni revistas científicas; la unidad 5 trata el posicionamiento en buscadores.

### uba2025c
- **Usada en:** bm-15
- **Autor:** Universidad de Buenos Aires, Facultad de Filosofía y Letras, carrera de Edición
- **Título:** Informática Aplicada a la Administración Editorial (código 0916). Programa, primer cuatrimestre de 2025
- **URL:** https://edicion.filo.uba.ar/sites/edicion.filo.uba.ar/files/0916%20-%20Inform%C3%A1tica%20Aplicada%20a%20la%20Administraci%C3%B3n%20Editorial.pdf
- **Verificación:** verificada. No menciona metadatos, ISBN, DOI, identificadores, XML ni ONIX.

### uner2025
- **Usada en:** bm-15
- **Autor:** Universidad Nacional de Entre Ríos, Facultad de Ciencias de la Educación
- **Título:** Tecnicatura Universitaria en Producción Editorial. Plan de estudios 2025 (RM 3632/21 de validez nacional; Res. CD 254/24)
- **URL:** https://fcedu.uner.edu.ar/wp-content/uploads/2025/03/plan_de_estudios_TPE.pdf
- **Verificación:** verificada. Solo trae los nombres de las asignaturas. La facultad sale del dominio fcedu y habría que confirmarla en el documento.

### untref2025
- **Usada en:** bm-15
- **Autor:** Universidad Nacional de Tres de Febrero
- **Título:** Licenciatura en Letras. Plan de estudios (anexo de la Res. CS 18/2025), con título intermedio de Técnico/a universitario/a en procesos de edición
- **URL:** https://transparencia.untref.edu.ar/uploads/pdf/1778503289.pdf
- **Verificación:** verificada sobre la parte legible del documento. Hay una versión posterior ratificada por la Res. CS 20/2026 (https://transparencia.untref.edu.ar/uploads/pdf/1781717066.pdf): conviene citar la vigente al 16/11/2026.

### briet1951
- **Usada en:** ensayo
- **Autora:** Suzanne Briet
- **Título:** Qu'est-ce que la documentation?
- **Fecha:** 1951
- **Editorial:** EDIT (Éditions documentaires, industrielles et techniques), París; 48 p.
- **Traducción:** What is Documentation?, trad. y ed. de Ronald E. Day y Laurent Martinet, con Hermina G. B. Anghelescu. Scarecrow Press, 2006.
- **Verificación:** datos verificados en Monoskop (https://monoskop.org/log/?p=11894). El nombre completo de la sigla EDIT está por verificar. El ensayo solo afirma que Briet extendió la noción de documento más allá del texto, a cualquier forma material que funcione como prueba.

### uba2024
- **Usada en:** ensayo
- **Autor:** Universidad de Buenos Aires, Facultad de Filosofía y Letras
- **Título:** Plan de estudios de la Licenciatura en Ciencias de la Información (Ciclo de Complementación Curricular)
- **Fecha:** 2024-12
- **URL:** https://academica.filo.uba.ar/sites/academica.filo.uba.ar/files/BI%20-%20Plan%202024%20CCC%20Licenciatura%20en%20Ciencias%20de%20la%20Informaci%C3%B3n%20-%20RESCS-2024-2046-UBA-REC%20Anexo.pdf
- **Verificación:** verificada. Hay que cotejar cuál es la norma de aprobación: el archivo se llama RESCS-2024-2046 y el texto cita la ACS-2024-378. No menciona la carrera de Edición.

### uba2026
- **Usada en:** ensayo
- **Autor:** Universidad de Buenos Aires
- **Título:** Carreras de la Facultad de Filosofía y Letras
- **URL:** https://www.uba.ar/carreras/9
- **Verificación:** verificada. Lista «Edición», la «Licenciatura en Ciencia de la Información (Ciclo de Complementación Curricular)» y la «Tecnicatura Universitaria en Bibliotecología».

## 5. Archivos viejos (13/12/2026)

Alberto pidió renombrar con «-old» los capítulos reemplazados. Desde aquí no se puede renombrar ni borrar. Comando recomendado: mueve los archivos a originales/ con el sufijo -old, para que gbpublisher no los tome como capítulos:

    git mv articulos/a-06-sur-global-y-descentralizacion.md originales/a-06-sur-global-y-descentralizacion-old.md
    git mv articulos/a-07-gobernanza-y-geopolitica.md originales/a-07-gobernanza-y-geopolitica-old.md
    git mv articulos/a-08-el-caso-argentino.md originales/a-08-el-caso-argentino-old.md

Si se prefiere dejarlos en articulos/, cambiando solo el nombre (`git mv articulos/a-07-gobernanza-y-geopolitica.md articulos/a-07-gobernanza-y-geopolitica-old.md`), hay que comprobar que gbpublisher no tome cualquier `a-*.md` como capítulo.

