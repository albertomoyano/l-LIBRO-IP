# Las alternativas públicas: ARK, URN:NBN y las bibliotecas nacionales

Mientras el DOI se consolidaba como identificador de la industria editorial, bibliotecas y archivos desarrollaban otra respuesta. Su punto de partida era distinto: la identificación persistente como parte de la misión pública de preservar y dar acceso, no como un servicio que se compra. Este capítulo presenta los dos esquemas que encarnan esa idea, el ARK y el URN:NBN, y las decisiones de algunas bibliotecas nacionales que los adoptaron.

## ARK: identificar sin pagar a un tercero

El ARK (Archival Resource Key) fue desarrollado en 2001 por John Kunze y R. P. Channing Rodgers [@kunze2003]; su especificación se mantiene como borrador en el IETF [@kunze2022]. Desde temprano quedó asociado a la California Digital Library, que lo impulsó durante dos décadas.

Un ARK tiene esta forma:

`https://example.org/ark:/12345/x54xz321`

El componente `ark:` indica que se trata de un ARK. El número que sigue, `12345` en el ejemplo, es el NAAN (Name Assigning Authority Number): identifica a la institución autorizada a asignar nombres. El resto es el nombre que esa institución le dio al recurso.

Tres rasgos distinguen al ARK del DOI:

- **No hay tarifas.** Obtener un NAAN es gratuito, y la institución asigna sus propios ARK sin pagar por cada uno.
- **La resolución puede ser local.** Un ARK puede resolverse en el propio servidor de la institución, sin pasar por un resolutor central. También existe un resolutor global, `n2t.net`, para quien lo prefiera.
- **Puede identificar cualquier cosa.** Recursos digitales, objetos físicos e incluso entidades abstractas.

La autonomía tiene un costo propio: la institución debe mantener sus servidores, garantizar su disponibilidad y actualizar sus registros. El ARK no elimina el trabajo de la persistencia; lo deja en manos de quien asigna los nombres.

Según la ARK Alliance, en 2023 más de mil organizaciones usaban ARK [@arkalliance2023]. Tras el retiro de John Kunze en 2022, la iniciativa *ARKs in the Open* trasladó parte de las responsabilidades operativas desde la California Digital Library a una coalición más amplia, con organizaciones como Lyrasis. El capítulo 7 vuelve sobre esa transición, porque matiza la lectura del ARK como alternativa enteramente independiente del ecosistema del DOI.

## URN:NBN: el identificador de las bibliotecas nacionales

El URN:NBN (Uniform Resource Name: National Bibliography Number) es un espacio de nombres dentro del sistema de URN, pensado para las bibliografías nacionales. Se registró ante el IETF en 2001 con la RFC 3188, gestionada por la Biblioteca Nacional de Finlandia en nombre de las conferencias de bibliotecarios nacionales europeos (CENL) y de directores de bibliotecas nacionales (CDNL). La RFC 8458, de 2018, actualizó esa especificación [@hakala2018].

Su forma es `urn:nbn:<código de país>-<número asignado>`. El código de país garantiza la unicidad global, y cada biblioteca nacional administra el subespacio de su país. Según la RFC 8458, el espacio de nombres está disponible sin costo para las bibliotecas nacionales, que pueden permitir a otras organizaciones asignar URN:NBN y usar sus servicios de resolución, en forma gratuita o con tarifas que cubran el mantenimiento [@hakala2018].

Su ventaja principal para una bibliografía nacional es que cubre lo que otros identificadores normalizados dejan afuera: el URN:NBN puede asignarse a recursos para los que el ISBN o el ISSN no se aplican.

Hoy el URN:NBN está en uso en bibliotecas nacionales de trece países europeos: Austria, Croacia, Chequia, Eslovenia, Finlandia, Alemania, Hungría, Italia, Letonia, Noruega, Países Bajos, Suecia y Suiza [@issn2024]. Algunos casos muestran cómo funciona en la práctica:

- **Finlandia.** La Biblioteca Nacional ofrece URN gratuitos a instituciones de educación superior y de patrimonio cultural, y mantiene desde 2007 el resolutor nacional `urn.fi`. En el ámbito académico finlandés es el identificador más usado en los repositorios institucionales.
- **Suecia.** La Kungliga biblioteket administra el espacio `urn:nbn:se`, integrado con DiVA, el repositorio académico que asigna un URN:NBN a cada publicación depositada.
- **Alemania.** La Deutsche Nationalbibliothek administra `urn:nbn:de` y ofrece un servicio de resolución para Alemania y Suiza en `nbn-resolving.org`.
- **Noruega y Croacia.** Mantienen sus propios resolutores, en `urn.nb.no` y `urn.nsk.hr`.

El modelo tiene un límite: cada país necesita su propio resolutor, y para resolver un URN:NBN hay que saber a cuál consultar. La CENL promovió por eso un servicio común para descubrir el resolutor de cada país [@cenl2023]. El problema de unificar la resolución de esquemas distintos se retoma en el epílogo.

## La decisión de la Biblioteca Nacional de Francia

La Bibliothèque nationale de France (BnF) ofrece el caso más claro de una decisión razonada. En 2006 hizo un análisis de requisitos basado en riesgos para elegir un sistema de identificación persistente [@bermes2006]. Dos criterios fueron decisivos:

- **Independencia financiera** de la autoridad que asigna los nombres, lo que descartó los identificadores sujetos a tarifas, como el DOI.
- **Independencia técnica**, lo que descartó los que dependían de software especializado o de servicios externos, como el Handle System o los PURL.

La BnF eligió ARK. La razón técnica es elocuente: un ARK puede resolverse en el propio servidor de la biblioteca, sin pasar por `doi.org` o `handle.net`. La BnF observó que esos puntos de resolución son tan frágiles como cualquier nombre de dominio, y que ninguno había demostrado ser tan duradero como `bnf.fr` [@bermes2006]. Hoy los ARK identifican los registros del Catálogo General y los documentos digitales de Gallica [@bnf2025].

## Luxemburgo: persist.lu

La Biblioteca Nacional de Luxemburgo (BnL) lanzó en julio de 2020 `persist.lu`, un servicio basado en ARK [@bnl2020]. Cualquier organización establecida en el país puede crear allí sus propios ARK, si cumple ciertos requisitos técnicos y organizativos. La BnL los asigna al contenido digitalizado y a las publicaciones digitales, como parte de su misión legal de preservar el patrimonio escrito.

La elección también surgió de un análisis comparado de ARK, DOI, Handle, PURL y URN:NBN. La BnL, que es además la agencia nacional del ISBN, el ISSN y el ISMN, participa en *ARKs in the Open* y en su grupo de trabajo técnico.

## Fuera de Europa: otros modelos

Fuera de Europa, las bibliotecas nacionales siguieron caminos más diversos, sin un estándar regional común:

- **Japón.** La Biblioteca Nacional de la Dieta asigna identificadores propios (`info:ndljp/pid/`) a los libros y revistas electrónicos de la bibliografía nacional y a los objetos digitales que adquiere, y además asigna DOI a sus reproducciones digitales [@ndl2025]. Combina el control local con la interoperabilidad editorial.
- **China.** La Biblioteca Nacional desarrolló un identificador propio, el CDOI (Chinese Digital Object Identifier), basado en el Handle System y orientado a los recursos de las bibliotecas públicas [@nlc2025].
- **Corea del Sur.** La Biblioteca Nacional creó en 2016 un consorcio para asignar ISNI y, en 2021, acordó vincularlo con los sistemas de información sobre investigadores [@nlk2025].

## Lo que deja esta etapa

Las alternativas públicas demuestran que la identificación persistente puede sostenerse sin un modelo comercial: con acuerdos institucionales, normas abiertas y cooperación entre bibliotecas. Su fortaleza es la misma que señalaba el capítulo 1: la persistencia se apoya en instituciones con mandato legal y vocación de permanencia.

Su debilidad es la fragmentación. Cada biblioteca resuelve sus propios identificadores, y el mundo editorial, que necesita interoperar a escala global, siguió usando mayoritariamente el DOI. En la década siguiente, el ecosistema no se unificó: se multiplicó.
