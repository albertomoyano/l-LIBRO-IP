# Antes de lo digital: nombrar para encontrar

La pregunta que responden los identificadores persistentes es anterior a la computación. ¿Cómo se nombra una cosa para que otra persona, en otro lugar y en otro tiempo, pueda encontrarla y saber que es la misma? Mucho antes de que existieran la URL, el DOI o el Handle, distintas comunidades ya habían dado respuestas a esa pregunta.

Este capítulo recorre tres de ellas: la nomenclatura botánica, el proyecto documental de Paul Otlet y los números normalizados del libro y de las publicaciones seriadas, el ISBN y el ISSN. Las tres dejan la misma lección, que el resto del libro retoma una y otra vez: un nombre no persiste por la forma de su código, sino por las reglas, las instituciones y la comunidad que lo sostienen.

## La nomenclatura botánica: reglas para un nombre estable

La botánica enfrentó muy temprano el problema de nombrar sin ambigüedad. Una misma planta podía recibir nombres distintos según la región, la lengua o el autor que la describiera, y dos plantas distintas podían compartir un nombre. Sin un acuerdo, ningún botánico podía estar seguro de que hablaba de lo mismo que otro.

El punto de partida de la nomenclatura moderna es el *Species Plantarum* de Carl Linneo, publicado en 1753 [@linneo1753]. Más de un siglo después, en 1867, Alphonse de Candolle codificó las reglas que debían gobernar esos nombres [@candolle1867]. De esa codificación provienen tres principios:

- **Prioridad.** Cuando una planta tiene más de un nombre, vale el primero que se publicó correctamente.
- **Estabilidad.** Los nombres no se cambian sin necesidad, porque cada cambio rompe el vínculo con todo lo que se escribió antes.
- **Tipificación.** Cada nombre queda anclado a un ejemplar de referencia, el tipo, que permite decidir en caso de duda a qué se refiere.

Los tres principios reaparecen, con otras palabras, en el diseño de los identificadores persistentes. Un identificador asignado no se reasigna a otro objeto; un identificador no cambia aunque cambie el lugar donde está el objeto; y el identificador vale porque está atado a un objeto concreto, descrito en un registro.

La lección de fondo es otra. Un código de nomenclatura no es una tecnología: es un conjunto de reglas que una comunidad acepta y aplica. El nombre de una planta persiste porque los botánicos acuerdan respetarlo. **La persistencia es, desde el comienzo, un atributo social.**

## Paul Otlet: una infraestructura de papel

En la transición del siglo XIX al XX, el belga Paul Otlet llevó esa intuición del mundo natural al mundo de los documentos. Junto con Henri La Fontaine impulsó el Repertorio Bibliográfico Universal (RBU), un registro en fichas que aspiraba a reunir todo lo publicado, y la Clasificación Decimal Universal (CDU), un sistema para ordenar esos registros por materia.

El conjunto culminó en el Mundaneum, una institución pensada para reunir, describir y poner a disposición el conocimiento del mundo. Era una infraestructura de conocimiento construida antes de que existiera la web, y con medios exclusivamente materiales. En su *Traité de documentation*, de 1934, Otlet ya imaginaba el uso de la tecnología para difundir la información a distancia [@otlet1934].

Conviene detenerse en una distinción que el proyecto de Otlet permite ver con claridad: **clasificar no es identificar.** Una notación de la CDU dice de qué trata un documento y dónde ubicarlo en un orden temático; muchos documentos comparten la misma notación. Un identificador, en cambio, distingue un objeto de todos los demás. El RBU necesitaba las dos cosas: un lugar en el orden y una ficha propia para cada documento.

Otlet comprendió algo que la era digital tardaría décadas en reaprender. Un sistema de identificación necesita una institución que lo mantenga, una comunidad que lo reconozca y un procedimiento que lo actualice. Cuando faltan esas condiciones, el sistema se detiene, por más bien diseñado que esté.

## Los números del libro y de la revista: ISBN e ISSN

En la segunda mitad del siglo XX, la lógica de la identificación llegó al mundo editorial por una vía práctica: el comercio y la catalogación. Las librerías, los distribuidores y las bibliotecas necesitaban distinguir sin error un libro de otro y una revista de otra.

### El ISBN

El ISBN (International Standard Book Number) identifica una edición determinada de un libro. Su origen es el SBN, un número creado en el Reino Unido en 1966; la norma internacional ISO 2108 lo convirtió en ISBN en 1970 [@iso2108]. En su forma actual tiene 13 dígitos, y lo administran agencias nacionales.

Para el trabajo editorial importa una consecuencia directa: el ISBN no identifica la obra, sino la edición. Una nueva edición lleva un ISBN nuevo, y también cada formato de una misma edición: el impreso, el PDF y el EPUB tienen números distintos.

### El ISSN

El ISSN (International Standard Serial Number) identifica publicaciones seriadas: revistas, periódicos, anuarios y colecciones. Tiene ocho caracteres, en dos grupos de cuatro separados por un guion; el último es un dígito de control y puede ser una X. Lo regula la norma ISO 3297, de 1975 [@iso3297], y lo administra una red de centros nacionales coordinada desde París.

El ISSN identifica el título de la publicación, no cada número ni cada artículo. Esa limitación, irrelevante mientras la revista circulaba en papel, se volvió decisiva cuando los artículos empezaron a circular por separado en la red.

### Identificar no es localizar

El ISBN y el ISSN nombran objetos, pero no dicen dónde están. Su función primaria es el comercio y la catalogación, no la consulta en línea: con un ISBN se puede pedir un libro a un distribuidor o encontrar su registro en un catálogo, pero el número no lleva por sí mismo a ninguna copia.

Ambos sistemas sobrevivieron durante décadas sin ninguna infraestructura digital compleja. Su persistencia no viene de un servidor, sino de su institucionalización: normas internacionales, redes de agencias nacionales y, en el caso del ISSN, el respaldo de las bibliotecas nacionales.

## Lo que deja esta etapa

Las tres experiencias de este capítulo dejan tres lecciones que el libro va a poner a prueba en cada etapa siguiente:

1. Un nombre persiste porque existen reglas públicas y una comunidad que las aplica.
2. Esas reglas necesitan una institución que las mantenga en el tiempo.
3. Identificar un objeto no es lo mismo que saber dónde está.

La tercera lección es la que la web volvió urgente. Cuando los documentos pasaron a vivir en servidores, el problema dejó de ser solo qué es un objeto y pasó a ser también dónde encontrarlo hoy, y dónde encontrarlo mañana. De eso trata el capítulo siguiente.
