# La ampliación del ecosistema: de los documentos a todo lo demás

Durante la primera década del siglo XXI, los identificadores persistentes se ocupaban sobre todo de documentos: artículos, libros, objetos de un repositorio. A partir de entonces, el ecosistema se extendió en dos direcciones. Hacia los agentes que producen el conocimiento: personas e instituciones. Y hacia todo lo que la investigación genera además de textos: datos, muestras, instrumentos, proyectos y software. Este capítulo sigue esa expansión. Las características de cada identificador se resumen en el anexo «Catálogo de tipos de PID».

## Los datos como objetos citables

DataCite es una organización internacional que promueve el uso de DOI para los datos de investigación [@datacite2025]. Su aporte fue convertir los datos en objetos que se pueden citar del mismo modo que un artículo, y que por eso pueden reconocerse como productos científicos. DataCite define un conjunto mínimo de metadatos para describir cualquier conjunto de datos: identificador, creador, título, editor, año de publicación y tipo de recurso.

El cambio fue importante para la ciencia abierta: los datos dejaron de ser un apéndice del artículo para ser un resultado en sí mismo [@cousijn2021]. Pero DataCite se financia con tarifas, como Crossref, y reproduce la misma barrera de entrada: las instituciones con recursos registran sus datos; las que no los tienen quedan afuera.

En paralelo, la comunidad de investigación europea organizó sus propios servicios. El consorcio ePIC (Persistent Identifiers for eResearch), fundado en 2009 por socios europeos, ofrece identificadores basados en el Handle System para la investigación [@epic2025].

## Personas: ORCID e ISNI

El problema de saber quién escribió qué es antiguo: homónimos, cambios de nombre, variantes en la transcripción. ORCID (Open Researcher and Contributor ID), lanzado en 2012, propone una solución: un identificador que acompaña a una persona durante toda su carrera, con independencia de sus cambios de nombre o de afiliación [@meadows2019]. Un ORCID tiene dieciséis caracteres; el último es un dígito de control y puede ser una X.

ORCID se volvió casi obligatorio en poco tiempo: muchas revistas y agencias de financiación lo piden para enviar manuscritos y proyectos. Esa adopción masiva le da un papel de control. ORCID es una organización sin fines de lucro, pero su gobierno está influido por los mismos actores editoriales que dominan el ecosistema del DOI [@okune2023]. Además, al ofrecer su servicio en países que no tienen un registro propio de investigadores, puede desalentar el desarrollo de registros nacionales; esa práctica recibió críticas de comunidades académicas del Sur Global.

El ISNI (International Standard Name Identifier) tiene un alcance más amplio: identifica a creadores y entidades de todo tipo, como autores, artistas, editores e instituciones. Es una norma ISO, la 27729, y lo respalda una agencia internacional que incluye bibliotecas nacionales, entidades de gestión de derechos y editores [@isni2025]. Su estructura permite reunir bajo un mismo registro distintas identidades de una persona. Por su gobierno, que combina actores públicos y privados, es un caso híbrido.

## Instituciones: ROR y LEI

ROR (Research Organization Registry) es un registro abierto y gratuito de organizaciones de investigación: universidades, centros de investigación y agencias de financiación [@ror2025]. Permite desambiguar las afiliaciones de los autores, que antes cada editor, repositorio o agencia codificaba a su manera.

ROR surgió de la iniciativa Org ID, en la que participaron Crossref, DataCite, ORCID y la California Digital Library. Hoy no es una entidad legal propia: lo operan en conjunto la California Digital Library, Crossref y DataCite, bajo un acuerdo que les da responsabilidad compartida sobre su gobierno, sus operaciones y sus recursos. Es abierto y gratuito, pero lo gobiernan los mismos actores que dominan el DOI, un punto que el capítulo 7 desarrolla.

El LEI (Legal Entity Identifier) viene de otro mundo. Es un código de veinte caracteres para entidades jurídicas, basado en la norma ISO 17442, que el G20 adoptó para las transacciones financieras [@gleif2025]. Empezó a usarse en el ámbito académico para identificar a las instituciones que reciben financiamiento o participan de consorcios internacionales. Su respaldo legal le da una alta persistencia institucional, aunque su gobierno responde al cumplimiento normativo y no a la ciencia abierta.

## Muestras, recursos e instrumentos

La expansión llegó también a los objetos físicos y a las herramientas de la investigación:

- **IGSN** (International Generic Sample Number) identifica muestras físicas, sobre todo en geociencias y ciencias ambientales, y permite seguirlas desde la recolección hasta su citación [@igsn2025].
- **RRID** (Research Resource Identifiers) identifica recursos de investigación biomédica, como anticuerpos, líneas celulares y organismos modelo, que antes se mencionaban de formas muy variadas. Su forma es `RRID:AB_2783747`, y lo administra la plataforma SciCrunch [@scicrunch2025].
- **PIDINST** propone identificadores para instrumentos de investigación, desde un microscopio hasta un telescopio, con el fin de atribuir correctamente los datos que producen [@pidinst2025].

## Proyectos y software

**RAiD** (Research Activity Identifier), desarrollado por el Australian Research Data Commons, identifica proyectos de investigación y vincula bajo un mismo identificador todo lo que producen: artículos, datos, software, muestras e informes [@ardc2025]. A diferencia de los demás, identifica una actividad que transcurre en el tiempo.

Para el software, los **SWHID** (SoftWare Hash IDentifiers) identifican el código fuente archivado por Software Heritage [@softwareheritage2025]. Se calculan a partir del propio contenido, mediante una función de hash, y tienen la forma `swh:1:cnt:94a9ed024d3859793618152ea559a168bbcbb5e2`: versión del esquema, tipo de objeto y huella del contenido.

## Identificadores que nacen del contenido

Los SWHID pertenecen a una familia distinta de las anteriores. En la mayoría de los esquemas, una autoridad asigna el identificador. En esta familia, el identificador se calcula a partir del contenido: si el contenido es el mismo, el identificador es el mismo, y cualquier cambio lo modifica. El ISCC (International Standard Content Code), normalizado como ISO 24138, aplica la misma idea a textos, imágenes y audio [@iscc2025]. Estos identificadores sirven para verificar la integridad de un objeto y detectar duplicados, pero no dicen por sí mismos dónde encontrarlo.

## La inteligencia artificial como nuevo territorio

La expansión más reciente alcanza a la inteligencia artificial. Croissant, un formato de metadatos para conjuntos de datos de aprendizaje automático desarrollado por MLCommons, normaliza su descripción para que sean más fáciles de encontrar y de usar [@mlcommons2023]. No es un identificador, pero puede incluir identificadores existentes, como un DOI. Para los modelos, propuestas como las *model cards* documentan sus características [@mitchell2019].

Los identificadores descentralizados del W3C, que el capítulo 6 presenta, empezaron a usarse para identificar agentes de IA. La identificación persistente se extiende así a entidades no humanas, y con ella se extienden las preguntas sobre quién gobierna esos identificadores.

## El PID Graph

La multiplicación de identificadores tiene sentido si se pueden conectar. Un artículo, con su DOI, debería poder vincularse con sus autores (ORCID), con la institución que lo financió (ROR), con los datos que lo sustentan (DOI de DataCite), con las muestras analizadas (IGSN) y con el proyecto del que forma parte (RAiD). Esa red de relaciones se conoce como PID Graph [@cousijn2021], y fue uno de los ejes del proyecto europeo FREYA.

La realidad está lejos de ese ideal. No todos los sistemas comparten estándares de metadatos, no todos son abiertos y no todos ofrecen interfaces de programación accesibles. La integración entre ORCID, ROR y Crossref está relativamente avanzada; con IGSN, RAiD o PIDINST es mucho más limitada [@hugo2025].

## Lo que deja esta etapa

En poco más de una década, el ecosistema pasó de un puñado de esquemas para documentos a una red de identificadores para casi todo lo que interviene en la investigación. Esa diversidad no es un defecto: cada comunidad tiene necesidades propias. Pero tiene dos costos. Exige interoperabilidad, que depende de metadatos abiertos y de acuerdos entre organizaciones. Y concentra poder en quienes controlan los nodos centrales de la red, que en buena parte son los mismos que controlan el DOI.

Esa concentración no afecta a todos por igual. Para las instituciones del Sur Global, el ecosistema que se expandía era, sobre todo, una infraestructura ajena y costosa. De ellas y de sus respuestas trata la parte siguiente.
