A fines de los años noventa, la industria editorial encontró en el Handle System la base para un identificador propio. El resultado fue el DOI (Digital Object Identifier), que en dos décadas se convirtió en el identificador más visible de la comunicación científica. Este capítulo cuenta su origen, explica cómo funciona y reúne las críticas que lo acompañaron desde el comienzo.

## Un identificador nacido de la industria

El DOI fue impulsado por la industria editorial y gestionado desde 1998 por la International DOI Foundation [@idf2000]. Su propósito inicial estaba ligado a la gestión de derechos en el entorno digital: identificar contenidos para poder comerciarlos y controlarlos en la red. Los debates de la época en las listas técnicas de Internet registran el anuncio del sistema desarrollado por la asociación de editores estadounidenses [@mallery1998].

Técnicamente, un DOI es un handle. Tiene un prefijo, que comienza siempre con `10.` e identifica al registrante, y un sufijo que el registrante define: `10.xxxx/xxxxx`. Se resuelve a través de `doi.org`, que consulta el registro y redirige a la dirección vigente del contenido.

## Crossref y las agencias de registro

El DOI no se obtiene directamente de la fundación, sino a través de agencias de registro. La más importante para la comunicación científica es Crossref, fundada en 2000 por un grupo de editores. Su nombre legal es Publishers International Linking Association (PILA), una entidad con sede en Estados Unidos [@crossref2025].

Para una editorial, tener DOI significa hacerse miembro de Crossref (directamente o a través de un patrocinador), pagar una cuota anual y una tarifa por cada registro, depositar los metadatos de cada publicación y mantener actualizada la dirección a la que apunta cada DOI. Más adelante se sumaron otras agencias, como DataCite para los datos de investigación, que se tratan en el capítulo 5.

## El desplazamiento del SICI

El DOI no llegó a un terreno vacío. El Serials Industry Systems Advisory Committee (SISAC) había impulsado el SICI (Serial Item and Contribution Identifier), un código para identificar números y artículos dentro de publicaciones seriadas, normalizado en Estados Unidos como ANSI/NISO Z39.56 en 1991 y revisado en 1996 [@niso1996]. Un SICI tiene la forma `0363-0277(1995)120:3<15:AAOOTW>2.0.TX;2` y, a diferencia del DOI, se construye a partir de datos del propio artículo: el ISSN de la revista, el año, el volumen, el número, la página y las iniciales del título.

El SICI era técnicamente funcional y no dependía de un registro central: cualquiera podía calcularlo a partir de la cita. Aun así, el DOI lo desplazó como forma de identificar artículos [@5225-KAREN2006]. No lo desplazó una falla técnica, sino la integración con los sistemas de las grandes editoriales y el respaldo de los principales actores del mercado.

El caso deja una advertencia que vale para todo el libro: un identificador puede ser sólido y estar bien adoptado y, aun así, quedar fuera de uso si otro sistema reúne más poder institucional. La persistencia de un esquema, como la de cada identificador, no está garantizada por su calidad técnica.

## Las críticas

Las críticas más citadas vienen de la comunidad técnica de Internet. En 2011, en una discusión de la lista rfc-interest del IETF (Internet Engineering Task Force) sobre cómo citar documentos de forma estable, el ingeniero Joe Touch señaló que los DOI solo son útiles cuando la entidad dueña del documento actualiza el registro al cambiar su ubicación. Agregó que, en muchos casos, son más frágiles que una URL, porque exigen que funcionen a la vez el sistema DOI y la dirección final. Contó, además, que al actualizar su propia lista de publicaciones terminó quitando los DOI siempre que pudo, por su inestabilidad [@touch2011].

En 2012, en la misma lista, John R. Levine fue más lejos: sostuvo que el ISBN y el DOI no son simples códigos, sino claves de una base de datos [@levine2012]. La distinción importa. Un identificador en sentido estricto nombra un objeto; una clave de base de datos solo tiene sentido dentro del sistema que la administra, y vale mientras ese sistema exista y quiera mantenerla.

Estudios posteriores sobre la persistencia de los identificadores de la web académica confirmaron que el comportamiento de los DOI al resolverse no es tan uniforme como su promesa sugiere [@klein2020; @klein2022].

## La paradoja del DOI

El DOI reúne una paradoja que atraviesa el resto del libro. Es el identificador más utilizado porque es el que la industria editorial controla y promueve. Y es frágil por la misma razón: su persistencia depende de que cada editor mantenga sus registros, y de que la infraestructura que lo sostiene siga existiendo con las mismas reglas.

Para quien trabaja en edición, la consecuencia es práctica. Asignar un DOI no termina en el depósito: es un compromiso de mantenimiento. Cada cambio de plataforma, de dominio o de sistema de gestión de la revista obliga a actualizar los registros. Un DOI que apunta a una dirección muerta es, a los ojos del lector, una promesa incumplida de la editorial.

## Lo que deja esta etapa

Con el DOI, la identificación persistente dejó de ser un problema técnico de bibliotecarios e ingenieros y pasó a ser parte del negocio editorial. Esa decisión fijó para las décadas siguientes quién controla la infraestructura, cuánto cuesta participar y bajo qué jurisdicción opera el sistema.

No todos aceptaron ese modelo. Al mismo tiempo que el DOI se expandía, bibliotecas y archivos construían alternativas basadas en otra idea: la identificación como servicio público. De ellas trata la parte siguiente.
