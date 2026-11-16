# Anexo 1. Catálogo de tipos de PID

Este anexo reúne en fichas breves los identificadores que aparecen en el libro, para consultarlos después de la lectura. Están agrupados por lo que identifican. Cada ficha indica qué identifica, qué forma tiene, quién lo administra, si tiene costo y en qué capítulo se trata. Los datos corresponden a la fecha de corte del libro, el 16 de noviembre de 2026.

## Publicaciones

### ISBN (International Standard Book Number)

- **Identifica:** una edición determinada de un libro. Cada formato de la edición (impreso, PDF, EPUB) lleva su propio número.
- **Forma:** 13 dígitos.
- **Administra:** agencias nacionales; en la Argentina, la Cámara Argentina del Libro.
- **Norma:** ISO 2108.
- **Capítulos:** 1 y 8.

### ISSN (International Standard Serial Number)

- **Identifica:** el título de una publicación seriada, no cada número ni cada artículo.
- **Forma:** ocho caracteres en dos grupos de cuatro; el último es un dígito de control y puede ser una X.
- **Administra:** una red de centros nacionales coordinada desde París.
- **Norma:** ISO 3297.
- **Capítulo:** 1.

### ISSN-L (Linking ISSN)

- **Identifica:** el conjunto de formatos de una misma publicación seriada (impreso, en línea), bajo un solo número.
- **Introducido:** en 2007.
- **Capítulo:** 1.

### DOI (Digital Object Identifier)

- **Identifica:** cualquier objeto registrado: artículos, libros, capítulos, datos, software.
- **Forma:** `10.xxxx/xxxxx`; se resuelve en `doi.org`.
- **Administra:** la DOI Foundation, a través de agencias de registro como Crossref y DataCite.
- **Costo:** cuota de membresía y tarifa por registro.
- **Base técnica:** el Handle System.
- **Capítulos:** 3, 6 y 7.

## Infraestructuras de resolución

### Handle System

- **Identifica:** objetos digitales en general; es la base del DOI.
- **Forma:** `prefijo/sufijo`, por ejemplo `20.500.12345/abcd`.
- **Administra:** cada institución sus propios handles; el registro global de prefijos, la DONA Foundation (Ginebra). Lo desarrolló CNRI.
- **Uso típico:** repositorios construidos con DSpace.
- **Capítulo:** 2.

### PURL (Persistent Uniform Resource Locator)

- **Identifica:** recursos web, mediante una URL que redirige a la dirección vigente.
- **Administra:** desde 2015-2016, el Internet Archive; antes, OCLC.
- **Capítulo:** 2.

### ARK (Archival Resource Key)

- **Identifica:** recursos digitales, objetos físicos o entidades abstractas.
- **Forma:** `https://ejemplo.org/ark:/NAAN/nombre`. El NAAN (Name Assigning Authority Number) identifica a la institución que asigna.
- **Administra:** cada institución sus propios ARK; la especificación, la ARK Alliance. Resolutor global optativo: `n2t.net`.
- **Costo:** sin tarifas.
- **Capítulos:** 4 y 6.

### URN:NBN (Uniform Resource Name: National Bibliography Number)

- **Identifica:** recursos registrados por una bibliografía nacional, incluidos los que no tienen ISBN ni ISSN.
- **Forma:** `urn:nbn:<código de país>-<número>`.
- **Administra:** cada biblioteca nacional su subespacio. Especificación: RFC 3188 (2001) y RFC 8458 (2018).
- **Costo:** gratuito para las bibliotecas nacionales.
- **Capítulos:** 4 y 8.

## Personas e instituciones

### ORCID (Open Researcher and Contributor ID)

- **Identifica:** a investigadores y autores.
- **Forma:** 16 caracteres; el último es un dígito de control y puede ser una X.
- **Administra:** ORCID, organización sin fines de lucro. Lanzado en 2012.
- **Capítulo:** 5.

### ISNI (International Standard Name Identifier)

- **Identifica:** a creadores y entidades: autores, artistas, editores, instituciones.
- **Forma:** 16 caracteres.
- **Norma:** ISO 27729.
- **Capítulos:** 4 y 5.

### ROR (Research Organization Registry)

- **Identifica:** a organizaciones de investigación.
- **Administra:** la California Digital Library, Crossref y DataCite, en conjunto.
- **Costo:** abierto y gratuito.
- **Capítulos:** 5 y 7.

### LEI (Legal Entity Identifier)

- **Identifica:** a entidades jurídicas, sobre todo en transacciones financieras.
- **Forma:** 20 caracteres.
- **Norma:** ISO 17442.
- **Capítulo:** 5.

## Datos, muestras, recursos e instrumentos

### DOI de DataCite

- **Identifica:** conjuntos de datos y otros resultados de investigación.
- **Metadatos mínimos:** identificador, creador, título, editor, año de publicación y tipo de recurso.
- **Costo:** tarifas de registro; existe un programa de acceso para países subrepresentados.
- **Capítulos:** 5 y 6.

### IGSN (International Generic Sample Number)

- **Identifica:** muestras físicas, sobre todo en geociencias y ciencias ambientales.
- **Capítulo:** 5.

### RRID (Research Resource Identifier)

- **Identifica:** recursos de investigación biomédica: anticuerpos, líneas celulares, organismos modelo.
- **Forma:** `RRID:AB_2783747`.
- **Administra:** SciCrunch.
- **Capítulo:** 5.

### PIDINST

- **Identifica:** instrumentos de investigación.
- **Capítulo:** 5.

## Proyectos y software

### RAiD (Research Activity Identifier)

- **Identifica:** proyectos de investigación y los vincula con sus resultados.
- **Administra:** Australian Research Data Commons.
- **Capítulo:** 5.

### SWHID (SoftWare Hash IDentifier)

- **Identifica:** código fuente archivado en Software Heritage.
- **Forma:** `swh:1:cnt:<huella>`; se calcula a partir del contenido.
- **Capítulo:** 5.

### ISCC (International Standard Content Code)

- **Identifica:** contenidos digitales (texto, imagen, audio) a partir del propio contenido.
- **Norma:** ISO 24138.
- **Capítulo:** 5.

## Identificadores descentralizados y regionales

### DID (Decentralized Identifier)

- **Identifica:** cualquier sujeto que su controlador determine.
- **Rasgo distintivo:** no depende de registros centrales; el control se prueba criptográficamente.
- **Especificación:** W3C.
- **Capítulos:** 5 y 6.

### ARK-CAICYT

- **Identifica:** publicaciones científicas argentinas.
- **Administra:** el CAICYT (CONICET), desde 2018.
- **Costo:** gratuito.
- **Capítulo:** 6.

### dARK (decentralized ARK)

- **Identifica:** objetos digitales, con un registro distribuido basado en *blockchain*.
- **Administra:** IBICT (Brasil), con apoyo de LA Referencia.
- **Capítulo:** 6.

### PIDsLink

- **Identifica:** objetos de las redes nacionales de investigación y educación africanas, mediante ARK.
- **Administra:** WACREN.
- **Capítulo:** 6.

### DOCiD (Digital Object Container Identifier)

- **Identifica:** la producción académica y el conocimiento indígena africanos.
- **Administra:** la Africa PID Alliance.
- **Capítulo:** 6.

### CDOI (Chinese Digital Object Identifier)

- **Identifica:** recursos de las bibliotecas públicas de China.
- **Administra:** la Biblioteca Nacional de China; se basa en el Handle System.
- **Capítulo:** 4.
