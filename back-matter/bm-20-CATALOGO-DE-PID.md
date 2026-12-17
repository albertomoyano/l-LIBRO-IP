Este anexo reúne en fichas breves los identificadores que aparecen en el libro, para consultarlos después de la lectura. Están agrupados por lo que identifican. Cada ficha indica qué identifica, qué forma tiene, quién lo administra, si tiene costo, en qué capítulo se trata y su estado:

- **Consolidado**: tiene norma publicada o servicio en producción estable.
- **En transición**: está cambiando de administración, de infraestructura o de función.
- **Emergente**: es una propuesta, un borrador o un servicio todavía en desarrollo.
- **Retirado**: dejó de funcionar o de tener respaldo normativo.

Los datos corresponden a la fecha de corte del libro, el 16 de noviembre de 2026.

## Publicaciones

### ISBN (International Standard Book Number)

- **Identifica:** una edición determinada de un libro. Cada formato de la edición (impreso, PDF, EPUB) lleva su propio número.
- **Forma:** 13 dígitos desde 2007; antes, 10.
- **Administra:** agencias nacionales; en la Argentina, la Cámara Argentina del Libro.
- **Norma:** ISO 2108.
- **Estado:** consolidado.
- **Capítulos:** 1, 6 y 10.

### ISBN-A (actionable ISBN)

- **Identifica:** lo mismo que el ISBN, pero como DOI que puede resolverse en línea.
- **Forma:** `10.978.<grupo y editor>/<título y dígito de control>`.
- **Administra:** solo las agencias de registro de DOI que son además agencias del ISBN.
- **Estado:** consolidado, de uso poco extendido.
- **Capítulo:** 6.

### ISSN (International Standard Serial Number)

- **Identifica:** el título de una publicación seriada, incluidas las colecciones de libros; no cada número ni cada artículo.
- **Forma:** ocho caracteres en dos grupos de cuatro; el último es un dígito de control y puede ser una X.
- **Administra:** una red de centros nacionales coordinada desde París; en la Argentina, el CAICYT.
- **Norma:** ISO 3297; la edición vigente es de 2022.
- **Estado:** consolidado.
- **Capítulos:** 1, 6 y 10.

### ISSN-L (Linking ISSN)

- **Identifica:** el conjunto de soportes de una misma publicación seriada (impreso, en línea), bajo un solo número.
- **Introducido:** en la revisión de 2007 de la ISO 3297.
- **Estado:** consolidado.
- **Capítulos:** 1 y 6.

### ISSN-H

- **Identifica:** la historia de una publicación seriada que cambió de título y recibió por eso varios ISSN; los reúne bajo un solo identificador.
- **Norma:** ISO 3297:2022.
- **Administra:** la red del ISSN; lo presentó el ISSN International Centre en PIDfest 2026.
- **Estado:** emergente.
- **Capítulo:** 6.

### DOI (Digital Object Identifier)

- **Identifica:** cualquier objeto registrado: artículos, libros, capítulos, datos, software, subvenciones.
- **Forma:** `10.xxxx/xxxxx`; se resuelve en `doi.org`.
- **Administra:** la DOI Foundation, a través de una docena de agencias de registro; en la comunicación científica, sobre todo Crossref y DataCite.
- **Norma:** ISO 26324 (2012, revisada en 2022).
- **Costo:** cuota de membresía y tarifa por registro.
- **Base técnica:** el Handle System.
- **Estado:** consolidado.
- **Capítulos:** 3, 6, 7 y 8.

### ISTC (International Standard Text Code)

- **Identificaba:** obras textuales, con independencia de sus ediciones.
- **Norma:** ISO 21047, retirada porque su autoridad de registro dejó de operar.
- **Estado:** retirado.
- **Capítulos:** 6 y 9.

## Infraestructuras de resolución

### Handle System

- **Identifica:** objetos digitales en general; es la base del DOI.
- **Forma:** `prefijo/sufijo`, por ejemplo `20.500.12345/abcd`.
- **Administra:** cada institución sus propios handles; el registro global de prefijos, la DONA Foundation (Ginebra). Lo desarrolló CNRI.
- **Uso típico:** repositorios construidos con DSpace.
- **Estado:** consolidado.
- **Capítulos:** 2 y 8.

### PURL (Persistent Uniform Resource Locator)

- **Identifica:** recursos web, mediante una URL que redirige a la dirección vigente.
- **Administra:** desde 2015-2016, el Internet Archive; antes, OCLC.
- **Estado:** consolidado, tras un cambio de administración.
- **Capítulos:** 2 y 9.

### ARK (Archival Resource Key)

- **Identifica:** recursos digitales, objetos físicos o entidades abstractas.
- **Forma:** `https://ejemplo.org/ark:/NAAN/nombre`. El NAAN (Name Assigning Authority Number) identifica a la institución que asigna.
- **Administra:** cada institución sus propios ARK; la especificación, la ARK Alliance. Resolutor global optativo: `n2t.net`.
- **Especificación:** borrador del IETF, todavía no publicado como RFC.
- **Costo:** sin tarifas.
- **Estado:** consolidado.
- **Capítulos:** 4, 7 y 8.

### URN:NBN (Uniform Resource Name: National Bibliography Number)

- **Identifica:** recursos registrados por una bibliografía nacional, incluidos los que no tienen ISBN ni ISSN.
- **Forma:** `urn:nbn:<código de país>-<número>`.
- **Administra:** cada biblioteca nacional su subespacio. Especificación: RFC 3188 (2001) y RFC 8458 (2018).
- **Costo:** gratuito para las bibliotecas nacionales.
- **Estado:** consolidado.
- **Capítulos:** 4 y 10.

### ePIC (Persistent Identifiers for eResearch)

- **Identifica:** objetos de investigación, mediante handles.
- **Administra:** un consorcio europeo fundado en 2009.
- **Estado:** consolidado.
- **Capítulo:** 5.

## Personas e instituciones

### ORCID (Open Researcher and Contributor ID)

- **Identifica:** a investigadores y autores.
- **Forma:** 16 caracteres; el último es un dígito de control y puede ser una X.
- **Administra:** ORCID, organización sin fines de lucro. Lanzado en 2012.
- **Estado:** consolidado.
- **Capítulos:** 5, 6 y 8.

### ISNI (International Standard Name Identifier)

- **Identifica:** a creadores y entidades: autores, artistas, editores, instituciones.
- **Forma:** 16 caracteres.
- **Norma:** ISO 27729.
- **Estado:** consolidado.
- **Capítulos:** 4 y 5.

### IdRef

- **Identifica:** a personas, instituciones y congresos, y también materias, lugares y títulos, mediante los registros de autoridad del catálogo colectivo universitario francés (Sudoc).
- **Forma:** un identificador construido sobre el número del registro en el Sudoc, que se consulta en `idref.fr`.
- **Administra:** la Abes (Agence bibliographique de l'enseignement supérieur), Francia.
- **Vínculos:** ORCID, ISNI, VIAF, Wikidata y los ARK de la BnF.
- **Estado:** consolidado.
- **Capítulo:** 4.

### ROR (Research Organization Registry)

- **Identifica:** a organizaciones de investigación, y cada vez más a los financiadores, en reemplazo del Open Funder Registry.
- **Administra:** la California Digital Library, Crossref y DataCite, en conjunto.
- **Costo:** abierto y gratuito.
- **Estado:** consolidado.
- **Capítulos:** 5, 8 y 9.

### Identificador de financiador (Open Funder Registry)

- **Identifica:** a organismos que financian investigación.
- **Administra:** Crossref.
- **Estado:** en transición hacia ROR desde 2023; sigue aceptándose.
- **Capítulos:** 5 y 9.

### LEI (Legal Entity Identifier)

- **Identifica:** a entidades jurídicas, sobre todo en transacciones financieras.
- **Forma:** 20 caracteres.
- **Norma:** ISO 17442.
- **Estado:** consolidado.
- **Capítulo:** 5.

## Financiamiento

### Crossref Grant ID

- **Identifica:** subvenciones de investigación, como objetos con metadatos propios vinculables con sus resultados.
- **Forma:** un DOI.
- **Administra:** Crossref, a pedido de los financiadores. Introducido en 2019.
- **Estado:** consolidado.
- **Capítulo:** 5.

## Premios y distinciones

### ORAP-PRIZE-ID

- **Identifica:** premios y distinciones científicas registrados en el Open Registry for Awards and Prizes (ORAP).
- **Administra:** la KFiD (Kommission für Forschungsinformationen in Deutschland). Lanzado en febrero de 2026.
- **Alcance:** premios que reciben quienes investigan en Alemania; vinculados con Wikidata cuando es posible.
- **Costo:** registro abierto.
- **Estado:** emergente.
- **Capítulo:** 5.

## Datos, muestras, recursos e instrumentos

### DOI de DataCite

- **Identifica:** conjuntos de datos y otros resultados de investigación.
- **Metadatos mínimos:** identificador, creador, título, editor, año de publicación y tipo de recurso.
- **Costo:** tarifas de registro; existe un programa de acceso para países subrepresentados.
- **Estado:** consolidado.
- **Capítulos:** 5 y 7.

### IGSN (International Generic Sample Number)

- **Identifica:** muestras físicas, sobre todo en geociencias y ciencias ambientales.
- **Administra:** se registra a través de DataCite y funciona como DOI de DataCite.
- **Estado:** consolidado, tras una migración de infraestructura.
- **Capítulos:** 5 y 9.

### RRID (Research Resource Identifier)

- **Identifica:** recursos de investigación biomédica: anticuerpos, líneas celulares, organismos modelo.
- **Forma:** `RRID:AB_2783747`.
- **Administra:** SciCrunch.
- **Estado:** consolidado.
- **Capítulo:** 5.

### PIDINST

- **Identifica:** instrumentos de investigación. No es un identificador propio, sino un esquema de metadatos para los instrumentos que se registran con identificadores existentes.
- **Administra:** un grupo de trabajo de la Research Data Alliance (RDA).
- **Versiones:** 1.0, recomendación de la RDA de 2022; 1.1, presentada en PIDfest 2026 como versión próxima.
- **Estado:** emergente.
- **Capítulo:** 5.

## Proyectos y software

### RAiD (Research Activity Identifier)

- **Identifica:** proyectos de investigación y los vincula con sus resultados.
- **Administra:** Australian Research Data Commons, con servicios nacionales en otros países.
- **Norma:** ISO 23527 (2022).
- **Estado:** consolidado en Australia; en expansión, con pilotos en Canadá y Estados Unidos.
- **Capítulo:** 5.

### SWHID (SoftWare Hash IDentifier)

- **Identifica:** código fuente archivado en Software Heritage.
- **Forma:** `swh:1:cnt:<huella>`; se calcula a partir del contenido.
- **Norma:** ISO/IEC 18670 (2025).
- **Estado:** consolidado.
- **Capítulos:** 5 y 9.

### ISCC (International Standard Content Code)

- **Identifica:** contenidos digitales (texto, imagen, audio, video) a partir del propio contenido.
- **Norma:** ISO 24138 (2024).
- **Rasgo distintivo:** cualquiera puede generarlo; no tiene registro central.
- **Estado:** consolidado.
- **Capítulo:** 5.

## Identificadores descentralizados, regionales y nacionales

### DID (Decentralized Identifier)

- **Identifica:** cualquier sujeto que su controlador determine.
- **Rasgo distintivo:** no depende de registros centrales; el control se prueba criptográficamente.
- **Especificación:** W3C; versión 1.0, recomendación de 2022; versión 1.1, recomendación candidata desde marzo de 2026.
- **Estado:** consolidado en su versión 1.0; emergente en la comunicación científica.
- **Capítulos:** 5, 7 y 8.

### ARK-CAICYT

- **Identifica:** publicaciones científicas argentinas.
- **Administra:** el CAICYT (CONICET), desde 2018.
- **Costo:** gratuito.
- **Estado:** consolidado.
- **Capítulos:** 6, 7 y 10.

### dARK (decentralized ARK)

- **Identifica:** objetos digitales, con un registro distribuido basado en *blockchain*.
- **Administra:** IBICT (Brasil), con apoyo de LA Referencia.
- **Estado:** emergente; en producción desde 2024.
- **Capítulo:** 7.

### DPID (identificador persistente descentralizado)

- **Identifica:** objetos digitales, registrados en una tabla de hash distribuida (DHT) y firmados criptográficamente, sin autoridad central ni *blockchain*.
- **Rasgo distintivo:** los *realms*, espacios de nombres con reglas propias desde los que un mismo identificador puede resolverse; cada participante decide en cuáles confía.
- **Administra:** no tiene administrador central. La propuesta la presentaron Sergio Santamarina y Jonas Söderberg en PIDfest 2026.
- **Estado:** emergente; en etapa conceptual y de prototipo.
- **Capítulo:** 9.

### PIDsLink

- **Identifica:** objetos de las redes nacionales de investigación y educación africanas, mediante ARK.
- **Administra:** WACREN.
- **Estado:** emergente.
- **Capítulo:** 7.

### DOCiD (Digital Object Container Identifier)

- **Identifica:** la producción académica y el conocimiento indígena africanos.
- **Administra:** la Africa PID Alliance.
- **Estado:** emergente.
- **Capítulo:** 7.

### CDOI (Chinese Digital Object Identifier)

- **Identifica:** recursos de las bibliotecas públicas de China.
- **Administra:** la Biblioteca Nacional de China; se basa en el Handle System.
- **Estado:** consolidado.
- **Capítulo:** 4.

### CSTR

- **Identifica:** recursos científicos en China.
- **Administra:** una plataforma con sede en Pekín. Alianza estratégica con ORCID anunciada en julio de 2026.
- **Estado:** consolidado en China; su integración internacional, emergente.
- **Capítulo:** 4.

## Identificación y procedencia en la inteligencia artificial

### AICID (AI Contributor IDentifier)

- **Identifica:** agentes de inteligencia artificial que intervienen en una investigación, vinculados con un operador humano con ORCID.
- **Estado:** emergente; propuesta de 2026 con un prototipo.
- **Capítulo:** epílogo.

### Credenciales de contenido (C2PA)

- **Identifica:** no es un identificador persistente; documenta la procedencia de un contenido digital y sus modificaciones.
- **Estado:** emergente.
- **Capítulo:** epílogo.
