# **El libro blanco de los identificadores persistentes:**

Infraestructura, geopolítica y la lucha por el conocimiento abierto

Moyano, Alberto; Authier, Carlos Norberto; Santamarina, Sergio y Vukolov, Andrey



## **Índice**

---

Introducción: ¿Qué son los PIDs?

Capítulo 1: Historia y evolución de los PIDs.

Capítulo 2: Tipos de identificadores persistentes

Capítulo 3: Preservación y geopolítica

Capítulo 4: Aplicaciones de los PIDs

Capítulo 5: La Biblioteca Nacional Mariano Moreno

Capítulo 6: Limitaciones y desafíos

Capítulo 7: Metaresolvedores

Capítulo 8: Futuro de los PIDS

Capítulo 9: Conclusión

BIBLIOGRAFíA

GLOSARIO

---

## **INTRODUCCIÓN: ¿QUÉ SON LOS IDENTIFICADORES PERSISTENTES?**

Los identificadores persistentes (PIDs: tal como se lo suelen denominar por su denominación en inglés “Persistent IDentifiers” ) son, en su definición más elemental, cadenas de caracteres que nombran de manera única y duradera a una entidad, digital o física, y permiten localizarla a lo largo del tiempo. Un **DOI** (Digital Object Identifier), un **ORCID** (Open Researcher and Contributor ID), un **ARK** (Archival Resource Key), un Handle: todos comparten la misma promesa. La promesa de que un artículo, un conjunto de datos, un investigador o cualquier objeto digital pueda encontrarse, citarse y verificarse décadas después de su creación, con independencia de los cambios en su ubicación, formato o plataforma de alojamiento. En el capítulo 3 desarrollamos este concepto y los contratos sociales que lo sustentan. La promesa tiene consecuencias concretas en la web, donde las **URL** (Uniform Resource Locators) proliferaron a un ritmo alarmante. Un estudio de Pew Research (2024) estableció que el 35% de los enlaces que existían en 2013 ya no funcionan[^1]. La identificación persistente es la condición de posibilidad de cualquier forma de comunicación científica que aspire a la perdurabilidad. Sin ella, el conocimiento digital se vuelve efímero, las citas quedan huérfanas y la trazabilidad de la investigación se desvanece.

Los PIDs son, además, una infraestructura crítica del conocimiento. Como toda infraestructura crítica, están atravesados por tensiones políticas, económicas y geopolíticas que determinan quién puede participar en su diseño, quién puede beneficiarse de su uso y quién queda excluido.

Este libro nace de la convicción de que el debate sobre los identificadores persistentes no puede reducirse a una cuestión de estándares, protocolos y formatos ya que consideramos que es sobre todo, un debate sobre gobernanza, soberanía digital y justicia cognitiva. Un identificador persistente no es neutro, lleva las marcas de quién lo asigna, de la infraestructura que lo sostiene y de las reglas que determinan su uso.

La observación de partida es inquietante: el ecosistema actual de PIDs está dominado por un puñado de actores comerciales radicados en el llamado *Norte Global*. El **DOI**, el identificador más extendido en el mundo académico, es también el más problemático, pues, en palabras de John R. Levine (2005) en su email a la **IETF** (Internet Engineering Task Force)[^2]:

*“Los **ISBN** y los **DOI** no son simples códigos; son claves de base de datos.“*

Su persistencia depende de la voluntad de los editores, que pueden cambiar sus políticas, tarifas o niveles de servicio en cualquier momento. El ingeniero del **IETF** Joe Touch (2000) señaló en un debate sobre identificadores persistentes que un **DOI** es:

*“tan longevo como la organización con la que se registra, y no más”.[^3]*

A la fragilidad institucional se añade una fragilidad geopolítica. **Crossref**, el principal agente de registro de **DOI**, está sujeto a las sanciones económicas estadounidenses por ser una organización radicada en ese país. Sus políticas de membresía declaran explícitamente que no puede aceptar solicitudes de organizaciones sujetas a sanciones del Gobierno de los Estados Unidos, Reino Unido o la Unión Europea[^4]. Un investigador en Cuba, Irán, Corea del Norte o Siria no puede, en la práctica, obtener un **DOI** a través de **Crossref**. Su trabajo queda excluido del principal circuito de identificación y citación por razones geopolíticas, ajenas a su calidad científica. En el Sur Global, las barreras son estructurales: en América Latina, según los datos presentados por Lautaro Matas en la reunión anual de **COAR** (2024), solo el 20% de los objetos depositados en repositorios de acceso abierto tienen un **DOI**[^5]; en África, los desafíos son similares.[^6]

Este libro ofrece un recorrido completo por el universo de los identificadores persistentes, abordando tanto sus aspectos técnicos como sus dimensiones políticas y sociales. Constituye un mapa crítico que busca situar los PID en el centro del debate sobre infraestructura del conocimiento, ciencia abierta y equidad global. En el primer capítulo trazaremos la historia y la evolución de los PID, desde los antecedentes predigitales (la nomenclatura botánica, Paul Otlet y su **Mundaneum**) hasta los sistemas contemporáneos. Muestra cómo la necesidad de una identificación persistente es tan antigua como la curiosidad humana, y cómo las soluciones técnicas siempre han venido acompañadas de decisiones institucionales y políticas.

En el segundo capítulo ofrecemos un panorama de los principales tipos de PID, organizados según su función: identificadores para personas y organizaciones, para objetos digitales, para publicaciones seriadas y libros, para datos y muestras, para proyectos y procesos, para contenido descentralizado, para software y para recursos lingüísticos. Su objetivo es proporcionar un mapa conceptual para navegar un ecosistema cada vez más diverso.

En el tercer capítulo, tal como lo anticipamos, profundizamos en la relatividad de la persistencia y en su profundo carácter político. Examinaremos también las intersecciones entre identificadores persistentes, preservación digital y geopolítica, y cómo la infraestructura actual de PIDs reproduce y profundiza las desigualdades globales.

El cuarto capítulo explora las aplicaciones de los PID en distintos campos: investigación académica, bibliotecas y archivos digitales, industria, gobierno, patrimonio cultural, salud, entretenimiento, agricultura y espacio. Muestra cómo los PID han trascendido la esfera académica para convertirse en herramientas de gestión en los más variados dominios, y cómo en cada uno de ellos se reproducen las tensiones entre lo público y lo privado, lo local y lo global.

El quinto capítulo examina los desafíos y limitaciones de los PID: sostenibilidad financiera, interoperabilidad, enlaces rotos, problemas de adopción, obsolescencia tecnológica, brecha digital y vulnerabilidad de la infraestructura. Sostiene que estos desafíos son estructurales, y que su resolución requiere instituciones sólidas, políticas públicas y un compromiso colectivo con la equidad.

El sexto capítulo aborda los *metaresolvedores*, servicios que intentan unificar la resolución de distintos tipos de PID. Analiza el caso del **EOSC PID Meta Resolver** y discute sus promesas y limitaciones en el contexto de una infraestructura global de identificación.

El séptimo capítulo mira hacia el futuro: interoperabilidad global, tecnologías descentralizadas (**blockchain**, **DID**), automatización mediante inteligencia artificial, expansión a nuevos sectores, identificadores cuánticos, metaversos y legislación emergente. Examina también la Hoja de Ruta de Bangalore sobre Acceso Abierto Diamante (2024), que sitúa los PID como «instrumentos de equidad» y exige infraestructuras resilientes, descentralizadas y protegidas de la inestabilidad geopolítica.

A lo largo de todos estos capítulos, el libro mantiene una tesis central: la persistencia es un atributo social. Un identificador persiste en la medida en que la comunidad que lo usa lo reconoce, la institución que lo administra lo mantiene y el marco político que lo regula lo protege. Esta tesis, que recorre desde la nomenclatura botánica del siglo XVIII hasta las infraestructuras blockchain contemporáneas, es el hilo que da coherencia a la obra.

El lector encontrará, en estas páginas, una combinación de historia, técnica, política y crítica. Encontrará también una invitación a pensar los identificadores persistentes como un instrumento de poder que refleja y reproduce las desigualdades del sistema global de conocimiento. Por último, encontrará un argumento a favor de construir infraestructuras de identificación más abiertas, descentralizadas, soberanas y equitativas.

El campo de los PID evoluciona constantemente, y muchas de las iniciativas aquí mencionadas (**dARK**, **PIDsLink**, **DOCiD**, **ARK-CAICYT**) siguen en desarrollo. Este libro aspira a ofrecer un marco para comprender qué está en juego en esa evolución y a proporcionar herramientas para que los lectores (investigadores, bibliotecarios, gestores de datos o responsables de políticas) puedan participar en la discusión con criterio propio.

**Historia y evolución de los identificadores persistentes**

Los identificadores persistentes (PID) tienen sus raíces en la necesidad de organizar, identificar y acceder a los recursos de manera eficiente y duradera. Esta necesidad es tan antigua como la curiosidad humana por nombrar el mundo y fijar esos nombres para que otros puedan encontrarlos.

Mucho antes de que existieran las **URL**, los **DOI** o los sistemas **Handle**, la humanidad ya se enfrentaba a un problema análogo: cómo asignar nombres únicos, estables y universalmente reconocidos a las entidades del mundo natural. La nomenclatura botánica, con su punto de partida en el **Species Plantarum** de Linneo (1753) y su codificación por Alphonse de Candolle (1867), estableció principios como la prioridad, la estabilidad y la tipificación, que todavía resuenan en el diseño de los PID actuales. Su lección fue clara: la persistencia es un atributo social. Un código de nomenclatura es un conjunto de reglas acordadas por una comunidad, y su persistencia deriva del consenso.

En la transición del siglo XIX al XX, Paul Otlet llevó esta intuición un paso más allá. Con el **Repertorio Bibliográfico Universal (RBU)** y la **Clasificación Decimal Universal (CDU),** construyó un sistema para identificar y localizar documentos mediante fichas de cartón. Su **Mundaneum** fue una infraestructura de conocimiento antes de que existiera la **world wide web**, en su “Tratado de documentación” menciona el uso de la tecnología para la diseminación de la información (Otlet, 1934)[^7]. Otlet comprendió que la identificación persistente requiere una institución que la mantenga, una comunidad que la reconozca y un sistema que la actualice.

La era digital transformó el problema sin inventarlo. El **ISBN** (International Standrd Book Number), introducido en 1966 (ISO 2108), y el **ISSN** (International Standard Serial Number), introducido en 1971 (ISO 3297), adaptaron la lógica de la identificación al mundo editorial, pero seguían siendo códigos para objetos físicos. La **world wide web**, con su promesa de acceso universal, trajo consigo una fragilidad inesperada: las **URL** cambiaban, los servidores caían y los enlaces se rompían, lo que hizo urgente el problema de la persistencia. Llegaron entonces los primeros PID específicamente digitales: primero la familia de PID basados en las gramáticas de la **RFC3650[^8]**, es decir, el propio **Handle System** (1994, Kahn & Wilensky, 1995), los **PURL** (1996, Shafer et al., 1996), más tarde el **DOI** (1998, International DOI Foundation) y los **ARK** (2001, Kunze, 2003). Cada uno ofrecía una respuesta diferente a la misma pregunta: cómo hacer que un identificador sobreviva a los cambios de ubicación, formato o tecnología.

Con el tiempo, los PID han evolucionado para adaptarse a nuevas necesidades y contextos. El ecosistema se ha expandido más allá de los objetos documentales para incluir a los agentes que los producen, los proyectos que los financian y las infraestructuras que los sostienen. En 2012 se lanzó **ORCID** (Open Researcher and Contributor ID)[^9], un identificador que permite distinguir de manera unívoca a investigadores y autores, resolviendo así el viejo problema de la homonimia en la atribución de obras académicas. Poco después surgieron otros esquemas complementarios: **RAiD** (Research Activity Identifier)[^10] se centra en identificar proyectos de investigación y sus resultados; **DataCite** impulsó el uso de DOI para conjuntos de datos, facilitando su citación y reutilización en el marco de la ciencia abierta (Cousijn et al., 2021).

El **ISSN** también ha evolucionado para adaptarse al entorno digital. En 2007 se introdujo el **ISSN-L** (Linking ISSN), un identificador que permite vincular distintos formatos de una misma publicación (impreso, en línea, CD-ROM) bajo una única referencia. El **ISSN** se ha integrado además con sistemas PID modernos, como el **DOI**, para facilitar la identificación y el acceso a publicaciones seriadas en línea.

Los límites de lo que puede identificarse de forma persistente siguen expandiéndose. En el campo de la inteligencia artificial han surgido iniciativas que abordan tanto la identificación de los datos que entrenan modelos como la de los modelos y agentes que los ejecutan.

Por un lado, **Croissant**, un formato de metadatos para conjuntos de datos de aprendizaje automático desarrollado por **MLCommons**, estandariza la descripción de conjuntos de datos para hacerlos más localizables y utilizables en distintas herramientas y plataformas (MLCommons, 2023). Croissant no es en sí mismo un esquema de identificadores persistentes, pero puede referenciar identificadores existentes (como **DOI**) dentro de sus campos descriptivos. Su importancia radica en proporcionar una capa común de metadatos que facilita que los conjuntos de datos se localicen y citen de forma fiable, incluso antes de que se les asigne un identificador persistente.

Por otro lado, los Identificadores Descentralizados (**DID**) del **W3C**  están encontrando aplicación en la identificación de agentes de IA autónomos. A diferencia de los PID tradicionales, los **DID** son autosoberanos: no dependen de una autoridad central, son verificables criptográficamente y pueden ser controlados directamente por el agente al que identifican. Proyectos como el Agent Identity Protocol (**AIP**) combinan **DID** con credenciales verificables para permitir que los agentes de IA establezcan relaciones de confianza sin intermediarios. Esta expansión del concepto de identificación persistente hacia entidades no humanas plantea nuevas preguntas sobre gobernanza y soberanía digital que resonarán en capítulos anteriores.Estas iniciativas se suman a otras como las **ModelCards** de Google (Mitchell et al., 2019\) o el **MLflow Model Registry**, que asignan identificadores únicos a algoritmos entrenados.

Durante la pandemia de COVID-19, plataformas como la Base de Datos COVID-19 de la OMS utilizaron **DOI** para rastrear rápidamente estudios y datos epidemiológicos (Razavi et al., 2024), lo que demostró la utilidad de los PID en emergencias científicas.

Más recientemente, proyectos como el **PID Graph** (Cousijn et al., 2021\) y las iniciativas de identificación descentralizada exploran nuevas formas de conectar identificadores entre dominios. La adopción masiva de sistemas descentralizados aún enfrenta desafíos técnicos y de gobernanza significativos.

Esta tensión entre la promesa de persistencia y la fragilidad institucional, que se manifestó tempranamente en la transferencia de los **PURL** de **OCLC** a **Archive.org** (Internet Archive, 2015-2016), y que luego llevó a la Bibliothèque nationale de France a optar por **ARK** para liberarse de la dependencia de servicios comerciales y centralizados (Bermès, 2006), es el hilo que recorre toda la historia de los PID. Cada nuevo sistema promete resolver los problemas de los anteriores, pero cada uno introduce nuevas vulnerabilidades: dependencia de una organización, sujeción a una jurisdicción nacional, exposición a la lógica del mercado.

Los identificadores persistentes siguen evolucionando para abordar desafíos como la interoperabilidad, la preservación a largo plazo y la gestión de grandes volúmenes de datos. Con el avance de tecnologías como la inteligencia artificial y la web semántica, es probable que los PID desempeñen un papel aún más crucial en la organización y el acceso al conocimiento. Su desarrollo no está exento de tensiones profundas: la comercialización de la infraestructura, la concentración de la gobernanza y la exclusión de los actores del Sur Global plantean preguntas fundamentales sobre quién controla los mecanismos de identificación del conocimiento en la era digital, como se verá en el capítulo 3, dedicado a la geopolítica de la preservación.

**TIPOS DE IDENTIFICADORES PERSISTENTES**

El ecosistema de los identificadores persistentes es vasto y heterogéneo. No existe un PID único que resuelva todas las necesidades de identificación, del mismo modo que no existe una herramienta única que sirva para todos los oficios. Cada esquema responde a un dominio específico, a una comunidad particular y a un conjunto de problemas concretos. Algunos identifican personas; otros, objetos digitales; otros, instituciones; otros, muestras físicas; otros, proyectos de investigación. Esta diversidad constituye al mismo tiempo una fortaleza y una fuente de confusión.

Comprender los distintos tipos de PID requiere considerar varios criterios de clasificación: el tipo de entidad que identifican (personas, objetos, instituciones, procesos), la tecnología subyacente (centralizada, descentralizada, basada en blockchain), el modelo de gobernanza (comercial, público, comunitario) y el grado de adopción. Algunos han alcanzado estandarización internacional; otros son proyectos experimentales. Algunos se usan ampliamente en el ámbito académico; otros están restringidos a comunidades muy específicas.

Este capítulo ofrece un panorama de los principales esquemas de identificadores persistentes, organizados según su función primaria. El ecosistema cambia rápidamente y cada año surgen nuevas propuestas, de modo que el panorama no pretende ser exhaustivo. Su objetivo es proporcionar un mapa conceptual para navegar este territorio complejo. Al final de cada bloque temático se incluye una breve reflexión sobre cómo ese conjunto de identificadores se relaciona con las tensiones de gobernanza que recorren el ecosistema.

**Identificadores para personas y organizaciones**
**ORCID (Open Researcher and Contributor ID)**

**ORCID** se lanzó en 2012 y se ha convertido en el estándar de facto para identificar investigadores (Meadows et al., 2019). Su propósito es resolver el problema de la ambigüedad en la atribución de obras académicas: homonimias, cambios de nombre, variaciones en la transcripción del nombre. Un **ORCID** es un código de 16 dígitos que permanece asociado a una persona a lo largo de toda su carrera, con independencia de los cambios en su afiliación institucional o en su nombre.

La adopción de **ORCID** ha crecido rápidamente. En 2025 superó los 16 millones de usuarios registrados (ORCID, 2025). Su integración con sistemas editoriales, repositorios y agencias de financiación lo ha convertido en un requisito casi obligatorio para enviar manuscritos y propuestas de proyectos. Esta adopción masiva también ha generado tensiones: la gobernanza de **ORCID**, aunque formalmente sin ánimo de lucro, está influida por los mismos actores editoriales que dominan el ecosistema del **DOI** (Okune & Chan, 2023). La concentración de influencia, con el mismo grupo de personas vinculadas a Crossref, la **DOI** Foundation y **ORCID**, plantea dudas sobre la supuesta diversidad del ecosistema. La organización **ORCID** ofrece sus servicios en países que no tienen su propio registro de investigadores, evitando así un desarrollo soberano, esta práctica ha suscitado críticas de comunidades académicas del Sur Global.

**ISNI (International Standard Name Identifier)**

**ISNI** es un identificador de 16 dígitos para creadores y entidades: autores, artistas, editores, instituciones (ISNI International Agency, 2025\) tiene un alcance más amplio y abarca todo tipo de creadores intelectuales. Hasta la fecha se han asignado más de 10 millones de identificadores.

**ISNI** se desarrolló como estándar **ISO** (ISO 27.729) y está respaldado por una fundación internacional que incluye bibliotecas nacionales, agencias de derechos de autor y editores. Su estructura permite vincular distintas identidades de una misma persona, por ejemplo un apellido de soltera y uno de casada, bajo un único registro. Su gobernanza, más diversa que la de **ORCID**, incluye actores públicos y privados, lo que lo convierte en un caso híbrido dentro del ecosistema.

**ROR (Research Organization Registry)**

**ROR** es un identificador abierto para instituciones de investigación: universidades, centros de investigación, agencias de financiación (ROR, 2025). Funciona como un registro público y gratuito que permite desambiguar las afiliaciones institucionales de los autores. En 2025 había más de 102.000 organizaciones registradas.

**ROR** se creó en respuesta a la fragmentación de los sistemas de identificación institucional: cada editor, cada repositorio y cada agencia utilizaba su propio código. **ROR** ofrece una base común, interoperable y abierta que puede ser utilizada por cualquier sistema sin coste alguno. Su gobernanza es compartida entre **Crossref**, **DataCite** y **ORCID**, lo que lo sitúa en una posición intermedia: es abierto y gratuito, y su gobernanza está en manos de los mismos actores que dominan el **DOI**.

**LEI (Legal Entity Identifier)**

El **LEI** es un identificador de 20 caracteres para entidades legales, adoptado por el G20 para transacciones financieras (GLEIF, 2025). Se basa en la norma **ISO 17.442** y es un requisito legal para muchas empresas del sistema financiero global. Hay más de 2,5 millones de LEI activos.

Su origen es financiero y regulatorio, y el **LEI** ha comenzado a utilizarse en el ámbito académico para identificar instituciones que reciben financiación para investigación o participan en consorcios internacionales. Su estandarización y respaldo legal lo convierten en un identificador con un alto grado de persistencia institucional, aunque su gobernanza está orientada al cumplimiento normativo más que a la ciencia abierta.

**Reflexión sobre los identificadores para personas e instituciones**

Los PID para personas e instituciones son, en apariencia, los más sencillos de gestionar: identifican a un agente, no a un objeto móvil. Su gobernanza revela las mismas tensiones que recorren el resto del ecosistema. **ORCID**, **ISNI** y **ROR** dependen de organizaciones radicadas en el Norte Global, y su adopción masiva en el Sur Global enfrenta barreras de infraestructura y capacidad. La dependencia de estos identificadores para la evaluación académica y la asignación de financiación convierte a sus sistemas de gobernanza en puntos de control críticos, cuyo control está concentrado en pocas manos.

**Identificadores para objetos digitales**

**DOI (Digital Object Identifier)**

El **DOI** es, con diferencia, el identificador persistente más visible en el mundo académico. Desarrollado a partir del Handle System, el **DOI** se concibió con un propósito comercial: la gestión de derechos de autor en el entorno digital. Su formato (10.xxxx/xxxxx) es fácilmente reconocible y su resolución se realiza a través de doi.org.

En 2025 se habían registrado más de 300 millones de **DOI** (Crossref, 2025). Su adopción está impulsada por las grandes editoriales académicas y por agencias como Crossref y DataCite. El **DOI** es, en el sentido técnico puro, una clave de base de datos comercial. Su persistencia depende de la actualización manual de los registros por parte de los editores y de la continuidad de la infraestructura que lo sostiene.

Este carácter comercial ha sido objeto de críticas recurrentes. En los archivos del **IETF**, el ingeniero Joe Touch señaló que los **DOI** son útiles únicamente cuando la entidad que posee el documento actualiza realmente el **DOI** cuando cambia su ubicación real (Touch, lista de correo del **IETF**, 2000). En la práctica, muchos **DOI** dejan de resolver porque los editores no mantienen actualizados sus registros (Klein & Balakireva, 2020, 2022). John R. Levine, también miembro del **IETF**, fue más lejos y afirmó que el **DOI** es una clave de base de datos (Levine, lista de correo del **IETF**, 2005), una distinción fundamental que a menudo se pasa por alto en las discusiones sobre infraestructura académica.

Estas objeciones apuntan al corazón del problema: la persistencia del **DOI** depende de la voluntad de actores comerciales que pueden cambiar sus políticas, tarifas o niveles de servicio en cualquier momento. El **DOI** representa una paradoja: es el identificador más utilizado porque es el más controlado por la industria editorial, y es el más frágil porque esa misma industria no tiene incentivos para mantener registros de recursos que no generan ingresos directos.

**Handle System**

El **Handle System** es la infraestructura subyacente sobre la que se construye el **DOI**. Desarrollado por la Corporation for National Research Initiatives (**CNRI**), proporciona un servicio de resolución de identificadores único y persistente, independiente de la ubicación física del recurso (Lannom et al., 2003).

Los **Handle** tienen un formato prefijo/sufijo (por ejemplo, 20.500.1234/abcd), donde el prefijo identifica a la institución administradora. El sistema está diseñado para ser descentralizado, de modo que cada institución gestiona sus propios espacios de nombres. La administración técnica recae en **CNRI** y la gobernanza del registro global en la **DONA Foundation** (DONA Foundation, 2025), lo que introduce elementos de centralización. El capítulo sobre geopolítica analiza los actores e intereses representados en los directorios que administran la infraestructura digital global.

La mayoría de los repositorios digitales basados en el software **DSpace** utiliza el **Handle System** para identificar sus objetos digitales, lo que permite la integración con redes nacionales e internacionales.

**ARK (Archival Resource Key)**

Los **ARK** fueron desarrollados en 2001 por John Kunze y R.P. Channing Rodgers como una alternativa al DOI que enfatizaba la transparencia y la responsabilidad institucional (Kunze, 2003; Kunze & Bermès, 2022). Un **ARK** tiene la forma https\://example.org/ark:/12345/x54xz321/s3/f8.05v.tiff, donde el componente ark: indica que es un **ARK**, 12345 identifica a la autoridad de nombres y el resto es el nombre asignado al recurso.

Los **ARK** no requieren el pago de tarifas por su asignación. Su modelo de gobernanza es más abierto y descentralizado. En 2023, más de 1.000 organizaciones utilizaban **ARK** (ARK Alliance, 2023), incluida la Bibliothèque Nationale de France, que eligió este sistema para liberarse de la dependencia de servicios comerciales y centralizados (Bermès, 2006).

En Argentina, el proyecto **ARK-CAICYT,** desarrollado desde 2018 por el Centro Argentino de Información Científica y Tecnológica (CONICET) (Authier et al., 2018), ofrece una alternativa gratuita al **DOI** para las publicaciones científicas argentinas. Utiliza el **ISSN** como identificador de autoridad y se integra con la infraestructura nacional de repositorios.

**PURL (Persistent Uniform Resource Locator)**

Los **PURL** fueron una de las primeras respuestas al problema de la fragilidad de las **URL**. Desarrollados por **OCLC** en la década de 1990, los **PURL** son **URL** que, en lugar de apuntar directamente a la ubicación de un recurso, apuntan a un servicio de resolución que redirige a la **URL** actual (Shafer et al., 1996).

Un **PURL** tiene tres componentes: un protocolo, la dirección del resolutor y un nombre. Por ejemplo, https\://purl.archive.org/help es un **PURL** que resuelve a la página de ayuda del sistema. La gestión de los **PURL** se transfirió de **OCLC** a Archive.org en 2015-2016 (Internet Archive, 2016), lo que ilustra la fragilidad institucional de estos sistemas: la persistencia de un **PURL** depende de que la organización que lo mantiene siga existiendo y mantenga el servicio. Este caso es un recordatorio temprano de que la persistencia es un atributo institucional.

**DOR (Digital Object Recognizer)**

**DOR** es un sistema diseñado para facilitar la recuperación y citación de documentos, con especial énfasis en el contexto de las publicaciones académicas persas. Su desarrollo responde a la necesidad de un identificador adaptado a las particularidades de la producción científica en países donde la adopción del **DOI** es limitada. Es un ejemplo de cómo las necesidades locales impulsan soluciones específicas, aunque su alcance internacional sigue siendo limitado.

**Reflexión sobre los identificadores para objetos digitales**

El contraste entre **DOI**, **Handle** y **ARK** revela la tensión fundamental del ecosistema: la persistencia puede ser comercial (**DOI**), técnica (**Handle**) o institucional (**ARK**). Cada modelo tiene ventajas y desventajas, y todos comparten una vulnerabilidad común: dependen de organizaciones que pueden cambiar sus políticas, desaparecer o ser capturadas por intereses externos. La geopolítica de estos sistemas es una consecuencia de su diseño.

**Identificadores para publicaciones seriadas y libros**

**ISSN (International Standard Serial Number)**

El **ISSN** es un código de ocho dígitos para identificar publicaciones seriadas (revistas, periódicos, anuarios, series) (ISO 3297). Se introdujo en 1971 y está administrado por una red de centros nacionales coordinados desde París. Su formato es ISSN 1853-8126.

El **ISSN** identifica el título de una publicación, no un artículo individual ni un número específico. En el entorno digital, el **ISSN** ha evolucionado con la introducción del **ISSN-L** (2007), que permite vincular distintos formatos de una misma publicación (impreso, en línea, CD-ROM) bajo un único identificador.

El **ISSN** no permite la identificación a nivel de artículo. Por ello se ha integrado con sistemas más modernos como el **DOI**, que proporcionan esta funcionalidad adicional.

**ISBN (International Standard Book Number)**

El **ISBN** es el estándar para identificar libros (ISO 2108). Creado en 1966, es un código numérico que identifica de manera única una edición específica de una obra publicada. En su versión actual, el ISBN tiene 13 dígitos y está administrado por agencias nacionales.

Al igual que el **ISSN**, el **ISBN** identifica el objeto físico (el libro) y no su contenido digital o su ubicación. Su función primaria es el comercio librero, no la resolución en línea. La integración del **ISBN** con sistemas PID modernos permite asociar un libro con su versión digital, su **DOI** y otros metadatos. Su gobernanza, como la del **ISSN**, es pública, aunque su uso está más orientado al mercado que a la preservación.

**Reflexión sobre los identificadores para publicaciones**

El **ISSN** y el **ISBN** son ejemplos de sistemas de identificación que han sobrevivido durante décadas sin necesidad de infraestructuras digitales complejas. Su persistencia deriva de la institucionalización: están respaldados por redes de bibliotecas nacionales y agencias gubernamentales. Esta lección es relevante para los **PID** digitales: la persistencia a largo plazo requiere más que un resolutor; requiere un compromiso institucional sostenido.

**Identificadores para datos, muestras y recursos físicos**

**DataCite**

**DataCite** es una organización internacional que promueve el uso de **DOI** para conjuntos de datos de investigación (DataCite, 2025). Su propósito es facilitar la citación y reutilización de datos, reconociéndolos como productos científicos legítimos. **DataCite** proporciona un conjunto mínimo de metadatos (Identificador, Creador, Título, Editor, Año de publicación, Tipo de recurso) que permite describir y localizar cualquier conjunto de datos.

La labor de **DataCite** ha sido fundamental para el avance de la ciencia abierta: ha transformado los datos de meros apéndices a objetos citables (Cousijn et al., 2021). Su modelo de negocio, basado en tarifas de registro, reproduce las desigualdades del sistema **DOI** en occidente: las instituciones con recursos pueden asignar **DOI** a sus datos; las que no los tienen quedan excluidas. Este es un ejemplo claro de cómo una infraestructura aparentemente abierta puede tener barreras de entrada que perpetúan la desigualdad global.

**IGSN (International Generic Sample Number)**

**IGSN** es un identificador persistente para muestras físicas, utilizado principalmente en geología, biología y ciencias ambientales (IGSN, 2025). Permite rastrear una muestra desde su recolección hasta su análisis, pasando por su almacenamiento y su citación en publicaciones científicas.

La adopción del **IGSN** ha crecido con el reconocimiento de que las muestras físicas son tan importantes como los datos que generan. Su integración con otros **PID** (por ejemplo, vincular una muestra **IGSN** con el artículo que la describe, un **DOI**, y con el investigador que la recolectó, un **ORCID**) permite construir redes de trazabilidad que mejoran la reproducibilidad de la investigación. Su gobernanza es comunitaria y no comercial, lo que lo alinea con los principios de la ciencia abierta.

**RRID (Research Resource Identifiers)**

Los **RRID** son identificadores para recursos de investigación: anticuerpos, líneas celulares, reactivos, organismos modelo (SciCrunch, 2025). Su formato es RRID:AB\_2783747 y son administrados por la plataforma SciCrunch.

El problema que resuelven es la falta de especificidad en la citación de estos recursos en la literatura científica. Un anticuerpo puede ser referido de decenas de formas distintas en distintos artículos, lo que dificulta la reproducibilidad. Los **RRID** proporcionan un identificador único y persistente que permite localizar la información exacta sobre ese recurso. Su adopción, aunque creciente, sigue siendo limitada fuera de la biomedicina.

**UniProt**

**UniProt** es una base de datos de proteínas que asigna identificadores únicos a cada entrada de proteína (UniProt Consortium, 2025). Es un recurso fundamental para la biología molecular y la bioinformática, y su gobernanza es comunitaria y abierta.

**Reflexión sobre los identificadores para datos y muestras**

**DataCite**, **IGSN**, **RRID** y **UniProt** representan un ecosistema diverso que ha surgido para satisfacer las necesidades específicas de distintas comunidades científicas. Todos comparten un rasgo común: su gobernanza es predominantemente no comercial y comunitaria. Su adopción sigue siendo limitada en el Sur Global, donde la falta de infraestructura y de formación dificulta su implementación. Esta brecha refleja las mismas desigualdades que permean el ecosistema de PID en su conjunto.

**Identificadores para proyectos, procesos y actividades**

**RAiD (Research Activity Identifier)**

**RAiD** es un identificador único para proyectos de investigación y sus resultados (ARDC, 2025). Desarrollado por el Australian Research Data Commons (ARDC), **RAiD** permite vincular todos los productos de un proyecto (artículos, datos, software, muestras, informes) bajo un identificador común.

A diferencia de otros **PID**, **RAiD** identifica una actividad dinámica que se despliega en el tiempo. Esta dimensión temporal lo hace especialmente útil para rastrear la producción científica asociada a un proyecto concreto. Su gobernanza es pública y no comercial, aunque su adopción sigue siendo limitada fuera de Australia.

**PIDINST (Persistent Identification of Instruments)**

**PIDINST** proporciona identificadores únicos para instrumentos de investigación (PIDINST, 2025). Los instrumentos, desde un microscopio electrónico hasta un telescopio, desempeñan un papel esencial en la creación de datos de investigación. Su identificación persistente permite evaluar la calidad de los datos producidos y atribuir correctamente los resultados al equipo que los generó.

La gobernanza de **PIDINST** es comunitaria y abierta, con participación de repositorios, instituciones de investigación y fabricantes de instrumentos. Es un ejemplo de cómo la identificación persistente se extiende a nuevos dominios, cada vez más alejados del objeto documental original.

**Reflexión sobre los identificadores para actividades**

**RAiD** y **PIDINST** representan la expansión del ecosistema de PID hacia la identificación de procesos y actividades. Esta expansión es necesaria para construir una red de conocimiento verdaderamente interconectada, y también introduce nuevos desafíos de interoperabilidad y gobernanza. La pregunta sobre quién controla estos identificadores se vuelve cada vez más compleja.

**Identificadores para contenido codificado y estándares**

**ICD-10 (International Classification of Diseases)**

La **CIE-10** es un sistema de codificación médica para diagnósticos, desarrollado por la Organización Mundial de la Salud (OMS, 2025). Utiliza códigos alfanuméricos (por ejemplo, G00-G99 para enfermedades del sistema nervioso) que permiten estandarizar los registros médicos en todo el mundo.

Aunque no es un **PID** en el sentido técnico que hemos definido, la CIE-10 cumple una función análoga en el dominio de la salud: proporciona un lenguaje común para referirse a diagnósticos, facilitando el intercambio de información y la investigación epidemiológica. Su gobernanza es pública y está alineada con los intereses de la salud global.

**COL (Catalogue of Life)**

El Catalogue of Life (**COL**) y el Global Biodiversity Information Facility (**GBIF**) han colaborado en la creación de **ChecklistBank**, una plataforma que soporta la publicación, el análisis y la conservación de listas de especies (COL, 2025). Funciona como un repositorio para todos los conjuntos de datos del **COL** y otras listas de especies. Cada fuente de datos alojada en la infraestructura del **COL** recibe un **DOI** individual. Cada nombre de especie dentro de esas fuentes cuenta con un identificador único y direccionable.

Este sistema proporciona identificadores persistentes para cada especie, facilitando la consulta y el intercambio de información taxonómica a nivel global. Su gobernanza es comunitaria y abierta, aunque su adopción depende de la colaboración entre instituciones de todo el mundo.

**OMIM (Online Mendelian Inheritance in Man)**

**OMIM** es una base de datos que cataloga genes y fenotipos humanos (OMIM, 2025\) que asigna identificadores únicos a cada entrada, lo que permite una referencia precisa en la literatura médica y genética. Su gobernanza es académica y no comercial.

**LCCN (Library of Congress Control Number)**

Los **LCCN** son enlaces persistentes a registros bibliográficos en el catálogo de la Biblioteca del Congreso de Estados Unidos y a registros de autoridad (Library of Congress, 2025). Se construyen utilizando el número de control LCCN, un identificador asignado por la Biblioteca del Congreso a cada registro. El formato típico es https\://bioregistry.io/reference/lccn:/xxxxxxxxxx.

Su alcance es primordialmente bibliotecario, y los **LCCN** ofrecen una vía de acceso persistente a registros de autoridad y catálogos de referencia. Su gobernanza es pública, y su alcance está limitado a las colecciones de la Biblioteca del Congreso.

**Reflexión sobre los identificadores codificados**

La **CIE-10**, **COL**, **OMIM** y **LCCN** son ejemplos de cómo la identificación persistente puede funcionar sin necesidad de infraestructuras digitales complejas. Su persistencia deriva de la autoridad institucional que los respalda, no de un protocolo técnico. Esta lección es aplicable a todo el ecosistema de PID.

**Identificadores para contenido descentralizado y blockchain**

**DID (Decentralized Identifiers)**

Los identificadores descentralizados (**DID**) son un nuevo tipo de identificador, desarrollado por el **W3C**, que permite una identidad digital descentralizada y verificable (W3C, 2022). Un **DID** puede referirse a cualquier sujeto (persona, organización, cosa, modelo de datos, entidad abstracta) según lo determine su controlador.

A diferencia de los identificadores federados típicos, los **DID** están diseñados para poder desacoplarse de registros centralizados, proveedores de identidad y autoridades de certificación. El controlador puede probar el control sobre el **DID** sin necesidad de permiso de ninguna otra parte. Los **DID** son **URI** que asocian un sujeto con un documento específico, lo que permite interacciones confiables asociadas a ese sujeto.

La adopción de **DID** aún es incipiente, y su potencial para superar las limitaciones de los sistemas centralizados (como el **DOI** o **Handle**) es significativo, especialmente en contextos donde la soberanía digital es una preocupación central. Su gobernanza sigue siendo un tema abierto: quién define los estándares, quién garantiza la interoperabilidad, cómo se resuelven los conflictos.

**dARK (decentralized ARK)**

**dARK** es una implementación descentralizada de **ARK** que utiliza **blockchain** para lograr mayor autonomía y flexibilidad en la gestión de **PID** (Segundo et al., 2022; Marques et al., 2025). Elimina la dependencia de servidores centralizados, reduciendo así los puntos únicos de fallo. En 2024, **dARK** pasó del concepto a la implementación en producción, integrándose con **Oasisbr**, una plataforma federada que agrega más de 5 millones de objetos digitales. Durante la fase piloto, 400.000 objetos recibieron identificadores **dARK** (Marques et al., 2025).

El enfoque de **dARK** busca combinar las ventajas de los **ARK** (transparencia, responsabilidad institucional, ausencia de tarifas) con la descentralización de la tecnología blockchain. Su éxito dependerá de la adopción comunitaria y de la madurez de la infraestructura técnica.

**ISCC (International Standard Content Code)**

**ISCC** es un código descentralizado para contenido digital (texto, imagen, audio) basado en **blockchain** (ISCC, 2025). Su demostración está disponible en https\://demo.iscc.io. La plataforma Artory utiliza **ISCC** para certificar la autenticidad de obras de arte NFT y combatir el plagio.

A diferencia de otros **PID**, que asignan un identificador en el momento del registro, **ISCC** se genera a partir del propio contenido mediante técnicas de hashing. Esto significa que el identificador es una propiedad intrínseca del contenido, no una asignación externa. Esta característica lo hace especialmente útil para la verificación de autenticidad y la detección de duplicados. Su gobernanza sigue siendo un tema en desarrollo.

**Reflexión sobre los identificadores descentralizados**

**DID**, **dARK** e **ISCC** representan una dirección prometedora para superar las limitaciones de los sistemas centralizados. Su adopción enfrenta desafíos significativos: complejidad técnica, falta de estándares maduros y necesidad de construir comunidades que confíen en estos sistemas. La descentralización requiere una gobernanza igualmente descentralizada para ser efectiva.

**Identificadores para software y código fuente**

**SWHID (Software Heritage Persistent Identifiers)**

Los **SWHID** son identificadores para código fuente archivado en Software Heritage, la biblioteca universal de código fuente (Software Heritage, 2025). Su formato es swh:1:cnt:94a9ed024d3859793618152ea559a168bbcbb5e2, donde cada componente especifica la versión, el tipo de objeto y el hash del contenido.

Software Heritage archiva más de 12.000 millones de archivos de código fuente, proporcionando un repositorio persistente y público para el software. Los **SWHID** permiten citar código fuente de manera precisa y estable, lo que es fundamental para la reproducibilidad de la investigación computacional. Su gobernanza es comunitaria y abierta, respaldada por instituciones académicas y de investigación.

**Identificadores para recursos lingüísticos y culturales**

**ISLRN (International Standard Language Resource Number)**

**ISLRN** es un identificador persistente único para recursos lingüísticos (corpus, lexicones, bases de datos de voz) (ISLRN, 2025). Su formato es 998-955-495-545-5. Está administrado por una red de centros nacionales coordinada por el Instituto de Tecnologías del Lenguaje (ILC) de Italia. Su gobernanza es pública y académica.

**Iniciativas transversales**

**ePIC (Persistent Identifiers for eResearch)**

**ePIC** fue fundado en 2009 por un consorcio de socios europeos para proporcionar servicios de PID a la comunidad investigadora europea, basados en el **Handle System** (ePIC, 2025). Su sitio web es https\://www\.pidconsortium.net/.

**Perma.cc**

**Perma.cc** es un servicio que archiva páginas web para prevenir enlaces rotos (Perma.cc, 2025). Cuando un usuario crea un enlace Perma, el servicio captura y almacena una copia de la página, asignándole una **URL** persistente que permanecerá accesible incluso si la página original desaparece. Es ampliamente utilizado en la comunidad legal y académica para preservar referencias web.

**Open Citations**

**Open Citations** es un proyecto que publica datos abiertos de citas bibliográficas (OpenCitations, 2025). Su objetivo es hacer accesible libremente el conocimiento sobre las relaciones entre publicaciones científicas, rompiendo el control de las grandes editoriales sobre estos datos.

**Consideraciones finales del capítulo**

El panorama de los identificadores persistentes es extraordinariamente diverso. No existe un **PID** único que sirva para todos los propósitos, ni uno que pueda reclamar superioridad absoluta sobre los demás. Cada esquema ha sido diseñado para resolver un conjunto específico de problemas en un dominio concreto para una comunidad particular. La elección de un **PID** sobre otro depende de factores como la interoperabilidad, los costes, el respaldo institucional y las necesidades específicas de cada proyecto.

Esta diversidad oculta tensiones subyacentes. El **DOI**, el identificador más visible y adoptado, es también el más problemático desde la perspectiva de la ciencia abierta: su carácter comercial, su centralización y su fragilidad institucional contradicen los principios de acceso libre y equitativo al conocimiento. Alternativas como **ARK**, **dARK** y **DID** ofrecen caminos más descentralizados y abiertos, y su adopción aún es limitada.

La innovación tecnológica promete resolver algunos de los desafíos actuales (descentralización vía **blockchain**, verificación criptográfica de identidad, integración con la web semántica), y conviene recordar la lección que recorre este libro: la persistencia es un problema social. Los **PID** más sofisticados no serán persistentes si no tienen una comunidad que los sostenga, una gobernanza que los garantice y una financiación que los mantenga. Esta lección es especialmente relevante al examinar la geopolítica de los identificadores persistentes y su papel en la preservación digital.

**PRESERVACIÓN Y GEOPOLÍTICA**

**Los identificadores persistentes y sus contratos sociales subyacentes**

Toda infraestructura construida por humanos para otros humanos tiene un componente social. Los identificadores persistentes son, sobre todo, promesas: un objeto digital dado, sea un artículo, un conjunto de datos, una imagen o un archivo de código, debería poder encontrarse, citarse y recuperarse en el futuro, con independencia de cambios tecnológicos, institucionales o de ubicación. Esta garantía social es el fundamento de la preservación digital. Sin identificadores que perduren, la preservación es incompleta; sin preservación, los identificadores son meras etiquetas sin objeto. Desde un punto de vista general, el contrato social subyacente al identificador persistente podría formularse como una declaración de responsabilidad sobre la persistencia, validez y resolubilidad de un conjunto dado de identificadores, sus algoritmos subyacentes, su infraestructura y el mantenimiento de la maquinaria relacionada, los sistemas legales y sociales. Al proclamar este contrato sobre la infraestructura mantenida, el proveedor hace en efecto lo siguiente:

* Se declara como entidad social, política, legal y técnica;
* Establece una política de conocimiento sobre los algoritmos e infraestructuras seleccionados;
* Asume la responsabilidad del acto singular de resolución;
* Promete la provisión a largo plazo y la aplicación del conjunto dado y conocido de reglas, públicas o clasificadas, sobre la resolución y formulación del conjunto controlado de identificadores;
* Proclama la capacidad de asegurar la persistencia, inmutabilidad y sostenibilidad de sí mismo sin un fin de vida predecible.

La persistencia no es, sin embargo, un atributo inherente a un código. Es un atributo social, institucional y político. Un identificador persiste en la medida en que persiste la infraestructura que lo sostiene. Esa infraestructura, lejos de ser neutra, está atravesada por tensiones geopolíticas, económicas y culturales que determinan quién puede identificar, quién puede ser identificado y en qué condiciones.

Este capítulo explora las intersecciones entre identificadores persistentes, preservación digital y geopolítica. Sostiene que la infraestructura actual de **PID**, dominada por actores comerciales del Norte Global, reproduce y profundiza las desigualdades en el ecosistema global del conocimiento. Examina también iniciativas emergentes que buscan construir alternativas más equitativas, descentralizadas y soberanas.

**La fragilidad de la infraestructura centralizada**

La preservación digital requiere más que almacenar bits. Requiere que esos bits permanezcan localizables, interpretables y verificables a lo largo del tiempo. Los **PID** son el mecanismo que permite esa localización. Si el sistema de resolución deja de funcionar, o si la organización que lo administra cambia sus políticas, o si una sanción económica bloquea el acceso, el identificador se vuelve inútil.

Los sistemas de **PID** centralizados, como el **DOI**, el **Handle System** o los **PURL**, tienen vulnerabilidades estructurales que comprometen su propia promesa de persistencia. Dependen de servidores centrales, de instituciones radicadas en un solo país y de decisiones de gobernanza tomadas por un grupo reducido de actores. Esta centralización introduce puntos únicos de fallo: si el resolutor central cae, todos los identificadores que dependen de él dejan de resolver. Si la organización que lo administra decide suspender el servicio, los identificadores desaparecen.

La historia reciente ofrece ejemplos elocuentes. La gestión de los **PURL**, originalmente a cargo de **OCLC**, se transfirió en 2015-2016 a **Archive.org** (Internet Archive, 2016). Los identificadores permanecieron, y la infraestructura cambió. ¿Qué habría pasado si **Archive.org** hubiera decidido no asumir la responsabilidad? ¿Qué pasará si, en el futuro, una decisión similar afecta al **Handle System** o al **DOI**?

La fragilidad tiene también carácter institucional y político. Un informe de un grupo de trabajo de Knowledge Exchange sobre riesgos señala que “las políticas de preservación y acceso a los datos pueden cambiar de la noche a la mañana, dictadas por las agendas de gobiernos irracionales o autoritarios” (Bequet et al., 2021, p. 12). Un identificador persistente no garantiza que el objeto al que se refiere siga siendo accesible; solo garantiza que, si el objeto sigue existiendo y el sistema de resolución sigue operando, puede localizarse.

**La geopolítica de los identificadores**

La infraestructura de **PID** tiene una ubicación geopolítica definida. Está arraigada en el Norte Global, controlada por actores radicados en Estados Unidos y Europa, y sujeta a las leyes y políticas de esos países. Esta ubicación tiene consecuencias concretas.

Crossref, el principal registrador de **DOI** para publicaciones académicas, es una organización radicada en Estados Unidos. Como tal, está sujeta a las sanciones económicas impuestas por ese país. Su política de membresía declara que no puede aceptar solicitudes de organizaciones que formen parte del gobierno ruso o estén sujetas a sanciones de Estados Unidos, Reino Unido o la Unión Europea. Tampoco puede aceptar membresías de organizaciones ubicadas en las regiones en disputa de Crimea, Donetsk, Jersón, Lugansk o Zaporizhzhia. Las solicitudes de organizaciones radicadas en Rusia o Bielorrusia están sujetas a revisiones adicionales. El servicio de **Similarity Checking** no está disponible para miembros radicados en Rusia (Crossref, 2025).

Esta es una manifestación directa de la geopolítica en la infraestructura del conocimiento. Un investigador en Cuba, Irán, Corea del Norte o Siria no puede, en la práctica, obtener un **DOI** a través de Crossref. Su trabajo queda excluido del principal circuito de identificación y citación por decisiones políticas ajenas a su calidad científica.

Angela Okune señala que la gobernanza del DOI es “centralizada, comercial y geopolíticamente sesgada” (Okune & Chan, 2023, p. 282). Este sesgo tiene carácter estructural. La infraestructura de **PID** se diseñó en el Norte Global, para el Norte Global, y las necesidades del Sur Global son, en el mejor de los casos, una consideración secundaria.

**El coste de la exclusión**

Las barreras de acceso a los **PID** tienen también carácter económico. Asignar un **DOI** tiene un coste. Para una revista académica en América Latina, África o el Sudeste Asiático, ese coste puede ser prohibitivo. Como resultado, solo el 20% de los objetos depositados en repositorios de acceso abierto en América Latina tienen un **DOI** (Matas, 2024). La ciencia producida en la región no es de menor calidad; la región no puede pagar el precio de la visibilidad.

Esta exclusión económica tiene efectos acumulativos. Los sistemas de indexación y descubrimiento que rastrean el impacto académico, y que determinan en gran medida la visibilidad y el prestigio de investigadores e instituciones, dependen cada vez más de los metadatos asociados a los **PID**. Un artículo sin **DOI** es, en muchos sistemas, un artículo invisible. Una revista sin **DOI** es una revista que no existe para los principales agregadores.

El resultado es un ciclo de extractivismo académico. Las instituciones del Sur Global producen conocimiento y no pueden identificarlo de forma persistente. Para obtener visibilidad, se ven obligadas a depositar sus artículos en repositorios del Norte Global, como Zenodo o Figshare, que les asignan **DOI** gratuitos. El conocimiento fluye hacia el Norte, donde se indexa, se cita y se capitaliza. El Sur pierde el control sobre sus propios productos científicos.

La situación en África es particularmente crítica. Muchas instituciones enfrentan “altos costes y falta de infraestructura para asignar y gestionar identificadores persistentes” (UNESCO, 2022, p. 15). La dependencia de sistemas centralizados y basados en tarifas “impone tarifas recurrentes y control externo sobre infraestructura crítica de investigación”(UNESCO, 2022, p. 18). Esta dependencia tiene también una dimensión epistemológica: quien controla los identificadores controla en última instancia qué cuenta como conocimiento y quién puede reclamarlo.

**Iniciativas desde el Sur Global**

Frente a estas asimetrías, han surgido iniciativas en diversas regiones del Sur Global que buscan construir infraestructuras de **PID** más equitativas, descentralizadas y soberanas. Estas iniciativas no rechazan la interoperabilidad con los sistemas existentes; buscan ofrecer alternativas que permitan a las instituciones locales recuperar el control sobre sus propios productos científicos.

**ARK-CAICYT (Argentina)**

Desarrollado desde 2018 por el Centro Argentino de Información Científica y Tecnológica (CONICET), **ARK-CAICYT** es un servicio de asignación de identificadores persistentes basado en el estándar **ARK** (Authier et al., 2018). Su rasgo distintivo es el uso del **ISSN** como Autoridad de Nombres (**NAAN**), lo que integra la identificación de recursos con el registro formal de publicaciones seriadas en Argentina.

**ARK-CAICYT** es gratuito para las instituciones argentinas. No requiere el pago de tarifas de asignación ni el cumplimiento de requisitos comerciales. Su gobernanza es nacional y pública, lo que garantiza que las decisiones sobre la infraestructura respondan a las necesidades de la comunidad científica local, no a los intereses de las editoriales comerciales. El proyecto ha servido de modelo para otras iniciativas en la región y ha demostrado que es posible construir infraestructuras de PID soberanas, interoperables y sostenibles sin depender de actores externos (Authier & Ferreyra, 2023).

**dARK (Brasil)**

El proyecto **dARK**, decentralized **ARK**, representa una evolución del modelo **ARK** hacia la descentralización mediante tecnología blockchain. Desarrollado por el Instituto Brasileño de Información en Ciencia y Tecnología (**IBICT**) con apoyo de La Referencia, **dARK** opera sobre una infraestructura basada en blockchain que elimina la dependencia de servidores centralizados (Segundo et al., 2022; Marques et al., 2025).

En 2024, **dARK** pasó del concepto a la implementación en producción, integrándose con **Oasisbr**, una plataforma federada que agrega más de 5 millones de objetos digitales. Durante la fase piloto, 400.000 objetos recibieron identificadores **dARK** (Marques et al., 2025). La integración con el resolutor global de la **ARK** Alliance garantiza la interoperabilidad con otros sistemas **PID**, mientras que la infraestructura descentralizada asegura redundancia y resiliencia.

**dARK** tiene también una dimensión política. Sus desarrolladores señalan que combina “el estándar abierto ARK con un registro blockchain distribuido \[para\] ampliar la viabilidad de la identificación persistente en entornos heterogéneos y reforzar la perspectiva de bien público digital para la Ciencia Abierta” (Marques et al., 2025, p. 3).

**PIDsLink (África)**

En África, la iniciativa **PIDsLink**, desarrollada por **WACREN** (West and Central African Research and Education Network), ofrece un servicio de asignación y gestión de **ARK** para las redes nacionales de investigación y educación del continente (WACREN, 2025).

**WACREN[^11]** eligió los **ARK** tras un análisis de las opciones disponibles, documentado en la “Hoja de Ruta para la Implementación de PID en África” de la iniciativa **LIBSENSE** (LIBSENSE, 2023). Los **ARK** ofrecen una “opción abierta, rentable y globalmente interoperable con una gobernanza transparente que responde a las necesidades específicas de la comunidad investigadora africana” (LIBSENSE, 2023, p. 24).

**PIDsLink** proporciona un panel de gestión que permite a las instituciones asignar y rastrear **ARK** sin necesidad de conocimientos técnicos especializados. La plataforma incluye una API para la integración con otros sistemas, lo que facilita su adopción en flujos de trabajo existentes.

**Africa PID Alliance y DOCiD**

La **Africa PID Alliance[^12]**, una coalición de organizaciones del continente, ha desarrollado **DOCiD** (Digital Object Container Identifier), un sistema de identificación persistente diseñado para el contexto africano (Africa PID Alliance, 2025). **DOCiD** aspira a “empoderar a las instituciones africanas para que tomen el control de sus datos, asegurando el control local, fomentando la colaboración global y amplificando la voz de África en el panorama investigador global” (Africa PID Alliance, 2025).

La alianza ha establecido asociaciones estratégicas con la **ARK** Alliance para fortalecer la infraestructura de **PID** en el continente, lo que demuestra una estrategia de construcción de capacidades locales sin renunciar a la interoperabilidad global.

**La respuesta de las organizaciones internacionales**

El reconocimiento de las asimetrías en el ecosistema de **PID** ha llevado a algunas organizaciones internacionales a lanzar programas para mejorar el acceso en regiones subrepresentadas.

**DataCite**, uno de los principales registradores de **DOI** para conjuntos de datos, ha implementado el **Global Access Program** (GAP) para “mejorar la equidad, el acceso y la adopción de la infraestructura de PID para comunidades de países subrepresentados” (DataCite, 2025). El programa se centra en Asia, África y otras regiones donde la adopción de PID es limitada.

Estos programas no abordan el problema estructural. Siguen dependiendo de infraestructura controlada por actores del Norte Global. Siguen requiriendo el pago de tarifas, aunque sean subsidiadas. Siguen sujetando a las instituciones del Sur Global a las decisiones y políticas de organizaciones radicadas en otros países.

**COAR** (Confederation of Open Access Repositories) ha lanzado un grupo de trabajo sobre “modelos de PID sostenibles e interoperables” que busca abordar estas limitaciones (COAR, 2024). El objetivo es desarrollar “un modelo conceptual para un entorno de PID más distribuido que (1) soporte las necesidades de una variedad de regiones y (2) sea internacionalmente interoperable con otras iniciativas de PID” (COAR, 2024). Este reconocimiento de la necesidad de un enfoque más distribuido es un paso importante, aunque su implementación aún está en desarrollo.

**Preservación digital y PID: una relación problemática**

La preservación digital y los identificadores persistentes mantienen una relación paradójica. Los PID son esenciales para la preservación: sin ellos, los objetos digitales no pueden localizarse ni citarse a largo plazo. La infraestructura actual de **PID** no está diseñada para garantizar la preservación; está diseñada para gestionar derechos, rastrear usos y generar ingresos.

Un identificador persistente no preserva el objeto al que se refiere. Solo proporciona un mecanismo para localizarlo. Si el objeto desaparece, porque el repositorio cerró, porque el editor retiró el artículo o porque el servidor se perdió, el identificador sigue resolviendo a un error. La persistencia del identificador no garantiza la persistencia del objeto.

Esta desconexión entre identificación y preservación es particularmente problemática en el contexto de la ciencia abierta. La promesa de la ciencia abierta es que el conocimiento será accesible y reutilizable a largo plazo. Si la infraestructura de identificación está controlada por actores comerciales que pueden cambiar sus políticas en cualquier momento, y si la infraestructura de preservación está fragmentada y subfinanciada, esa promesa se vuelve frágil.

Las iniciativas del Sur Global ofrecen un enfoque diferente. **ARK-CAICYT**, **dARK** y **PIDsLink** no solo asignan identificadores; se integran en ecosistemas de preservación que buscan garantizar la accesibilidad a largo plazo de los objetos identificados. dARK, por ejemplo, se integra con **Oasisbr**, que a su vez forma parte de una red de repositorios que comparten prácticas de preservación. PIDsLink está diseñado para «preservar el valor a largo plazo de los archivos digitales» (WACREN, 2025).

Esta integración entre identificación y preservación es crucial. Un PID sin un objeto preservado es una promesa vacía. Una preservación sin PID es un archivo mudo. La ciencia abierta requiere ambas cosas, y requiere que ambas estén bajo el control de la comunidad que produce el conocimiento, no de actores externos con intereses comerciales o geopolíticos.

**Hacia una infraestructura de PID soberana y resiliente**

La descentralización de los identificadores persistentes tiene una dimensión de soberanía digital. Para las instituciones del Sur Global, controlar su propia infraestructura de identificación significa controlar su propia visibilidad en el ecosistema global del conocimiento. Significa poder decidir qué se identifica, cómo se identifica y quién puede acceder a esa identificación.

La descentralización es también una cuestión de resiliencia. Un sistema distribuido, donde múltiples nodos mantienen copias de los registros de identificación, es más resistente a fallos, censura y cambios políticos que uno centralizado. Una presentación reciente sobre el tema señala que “la descentralización se enmarca no solo como una solución técnica sino como un compromiso sociopolítico con la apertura, la transparencia y el acceso equitativo al conocimiento” (Marques et al., 2025, p. 5).

La resiliencia de la infraestructura digital, y con ella la de los sistemas de identificación que dependen de ella, enfrenta amenazas que trascienden lo técnico y lo institucional. El cambio climático, el creciente conflicto global y la conversión de los centros de datos en objetivos militares están reconfigurando el mapa de riesgos de la infraestructura digital de formas que ningún diseño de **PID** puede ignorar.

**Cambio climático: la fragilidad de los centros en un mundo de eventos extremos**

Los centros de datos son la infraestructura física sobre la que se apoyan los sistemas de identificación persistente. Un **DOI** o un **ARK** son una cadena de caracteres si el resolutor que los procesa no tiene electricidad, o si el servidor que aloja los metadatos ha sido dañado por una inundación o una ola de calor.

El cambio climático está convirtiendo esta infraestructura en un blanco móvil. Los eventos climáticos extremos, como olas de calor, inundaciones y tormentas, se han vuelto “significativamente más comunes y severos en los últimos años, un patrón que probablemente continúe” (IPCC, 2023). Los centros de datos, que requieren enormes cantidades de energía para operar y refrigerarse, son particularmente vulnerables a las perturbaciones climáticas. Una ola de calor que estresa las redes eléctricas puede estresar simultáneamente a los centros de datos que dependen de ellas.

Esta vulnerabilidad no es abstracta. Un análisis reciente señala que “el cambio climático, los conflictos geopolíticos y los riesgos de ciberseguridad se entrelazan, constituyendo una amenaza a largo plazo que no puede fragmentarse” (Economist Enterprise, 2025). En Oriente Medio, una de las regiones más calurosas del planeta, las temperaturas están aumentando a “aproximadamente el doble del promedio global”(World Bank, 2023). Los centros de datos construidos allí, muchos en zonas costeras expuestas a la subida del nivel del mar, son objetivos militares y víctimas potenciales de un clima cada vez más hostil.

La lección para los sistemas de **PID** es clara: la persistencia de un identificador no puede garantizarse si la infraestructura física que lo sostiene es frágil frente al cambio climático. Un sistema de identificación que concentra sus resolutores en unas pocas ubicaciones geográficas, como hace el **Handle System** con su registro global, está poniendo todos sus recursos en una ubicación que podría quemarse, inundarse o derretirse.

**Conflicto global y centros de datos como objetivos militares**

La vulnerabilidad de los centros de datos a los ataques militares ha sido dramáticamente ilustrada por los recientes acontecimientos en Oriente Medio. En marzo de 2026, drones y misiles iraníes alcanzaron tres centros de datos de Amazon Web Services en los Emiratos Árabes Unidos y Bahréin, forzando su desconexión y causando «perturbaciones en la banca, los pagos, las aplicaciones de reparto y el software empresarial en toda la región» (Reuters, 2026). El Cuerpo de la Guardia Revolucionaria Islámica de Irán publicó una lista de “nuevos objetivos” que incluía centros de datos y oficinas de empresas tecnológicas estadounidenses. Google, Microsoft, Palantir, IBM, Nvidia y Oracle fueron declarados “objetivos legítimos” (The Guardian, 2026).

El mensaje estratégico fue inequívoco: atacar un centro de datos puede significar presionar a una economía entera (Murphy, citado en Financial Times, 2026). Patrick J. Murphy, director ejecutivo de la unidad geopolítica de Hilco Global, señaló que estos ataques demuestran que los centros de datos “ahora se consideran infraestructura crítica”. La consecuencia, advirtió Murphy, es que más gobiernos podrían “integrarlos en los marcos de planificación de seguridad nacional junto con instalaciones energéticas, redes de telecomunicaciones, plantas de tratamiento de agua y nodos de transporte” (Murphy, citado en Financial Times, 2026).

La vulnerabilidad de estos centros tiene carácter estructural. En Oriente Medio, más de 300 centros de datos concentran “la columna vertebral efectiva de los servicios digitales regionales” en “un pequeño número de instalaciones muy grandes, a menudo en estrecha proximidad geográfica” (Economist Enterprise, 2025). Este modelo de concentración es “legible, financiable y fácil de fotografiar para notas de prensa, e increíblemente frágil cuando las condiciones se vuelven adversas” (Economist Enterprise, 2025).

Los sistemas de identificación persistente no son inmunes a esta fragilidad. El **Handle System**, el **DOI** y otros esquemas centralizados dependen de resolutores y registros alojados en infraestructuras físicas que, como ha demostrado el conflicto entre Irán y Estados Unidos, pueden ser objetivos de ataques cinéticos. Un resolutor central alcanzado por un misil es una posibilidad real en un mundo donde “la guerra moderna ha pasado de la confrontación tradicional de fuego a la guerra de destrucción de capacidad de cómputo” (The Economist, 2026).

**La convergencia de riesgos: un escenario de fragilidad sistémica**

El cambio climático, el conflicto global y la vulnerabilidad de los centros de datos se amplifican mutuamente. Un informe de Economist Enterprise identifica cuatro riesgos sistémicos que amenazan la resiliencia de los centros de datos y la infraestructura digital: tensiones comerciales y seguridad nacional, cambio climático, inestabilidad política y conflicto híbrido, y avances tecnológicos (Economist Enterprise, 2025).

Estos riesgos, advierte el informe, “actúan como catalizadores que interactúan y amplifican una gama más amplia de vulnerabilidades en el ecosistema de los centros de datos. Sus efectos en cascada se extienden por dominios tecnológicos, ambientales y económicos, agravando la complejidad operativa y exponiendo fragilidades” (Economist Enterprise, 2025, p. 8).

Para los sistemas de PID, esta convergencia plantea un escenario inquietante: un centro de datos vulnerable al cambio climático por su ubicación en una zona de riesgo y, a la vez, objetivo militar por su papel en la infraestructura digital de un país en conflicto puede fallar por múltiples razones simultáneas. Cuando falla, no solo caen los servicios que aloja; también caen los sistemas de identificación que dependen de él.

La respuesta a esta fragilidad sistémica tiene una dimensión arquitectónica. Un análisis de la arquitectura de centros de datos en Oriente Medio señala que “los sistemas distribuidos son más resilientes que los centralizados; esto es fundamental para el diseño original de Internet” (Economist Enterprise, 2025, p. 15). La distribución geográfica de los nodos de cómputo, “en nodos geográficamente diversos, con energía independiente y refrigeración independiente”, hace “más difícil derribar todo el sistema a través de un único punto de fallo” (Economist Enterprise, 2025, p. 16).

Esta lógica de distribución geográfica y redundancia, fundamental en el diseño de Internet, debería aplicarse también a la infraestructura de identificadores persistentes. Un sistema de PID que opere con resolutores distribuidos en múltiples regiones, con copias de los registros alojadas en ubicaciones geopolíticamente diversas, es más resistente tanto a los caprichos del clima como a los de la guerra.

**Implicaciones para la infraestructura de PID**

Las iniciativas del Sur Global, como **ARK-CAICYT**, **dARK**, **PIDsLink** y **DOCiD**, ofrecen modelos concretos de cómo podría ser esta infraestructura descentralizada y resiliente. **ARK-CAICYT** demuestra que es posible construir un sistema soberano a escala nacional. dARK demuestra que es posible integrar tecnologías descentralizadas para eliminar puntos únicos de fallo. **PIDsLink** demuestra que es posible construir capacidad regional sin renunciar a la interoperabilidad global.

Estas iniciativas no son suficientes si la infraestructura física sobre la que operan sigue siendo tan vulnerable como la que fue atacada en Oriente Medio. La soberanía digital tiene también una dimensión física: dónde se alojan los resolutores, cómo se protegen frente a amenazas climáticas y militares, y cómo se garantiza la redundancia y la distribución geográfica.

La lección de los recientes acontecimientos en Oriente Medio es clara: los centros de datos son ahora objetivos de guerra. Si los centros de datos son objetivos, también lo son los sistemas de identificación que dependen de ellos. Un **PID** que solo puede resolverse a través de un resolutor central alojado en una zona de conflicto es un **PID** que puede dejar de funcionar en cualquier momento.

La descentralización, en este contexto, tiene carácter estratégico. Los desarrolladores de **dARK** señalan que “la descentralización se enmarca no solo como una solución técnica sino como un compromiso sociopolítico con la apertura, la transparencia y el acceso equitativo al conocimiento” (Marques et al., 2025, p. 5). A esta afirmación conviene añadir una consideración de supervivencia: en un mundo donde la infraestructura digital se ha convertido en un campo de batalla, la distribución geográfica y la redundancia de los sistemas de identificación persistentes dejan de ser una opción de diseño para convertirse en una condición de continuidad.

**La red de gobernanza: quién decide en la infraestructura de identificadores**

El análisis de la geopolítica de los PID gana precisión cuando se examina la composición de los consejos que gobiernan las principales infraestructuras. Las páginas de gobernanza de Crossref, DataCite, la DOI Foundation, la DONA Foundation, ORCID y ROR permiten reconstruir un mapa de personas y organizaciones que ocupan puestos de decisión en varias de estas entidades. El mapa confirma con datos lo que la cita de Okune anticipaba: “la gobernanza de la infraestructura de identificación persistente está concentrada en un grupo reducido de actores.” (Okune & Chan, 2023\)

**Composición de los consejos**

**Crossref** se registra como Publishers International Linking Association, Inc. (**PILA**), una entidad con sede en Nueva York y estatus fiscal 501(c)6 en Estados Unidos. Su consejo lo eligen los miembros y se renueva parcialmente cada año. En 2026, los oficiales son Marin Dacos (Chair, Ministerio francés de Educación Superior e Investigación, y Open Edition), James Phillpotts (Treasurer, Oxford University Press), Lucy Ofiesh (Secretary, Crossref) y Ed Pentz (Assistant Secretary, Crossref). Entre los miembros del consejo figuran representantes de American Psychological Association, Austrian Science Fund, Pan Africa Science Journal, Elsevier y California Digital Library. La incorporación de Oscar Donde, de Pan Africa Science Journal, en marzo de 2026, para ocupar el escaño vacante de Lisa Schiff, constituye el cambio reciente más visible en una composición dominada por editoriales comerciales, sociedades científicas y agencias de financiación del Norte Global.

**DataCite** se gobierna por sus miembros y un Executive Board de doce personas. El consejo incluye a Jamie Wittenberg (President, Loyola University Chicago), Irina Sens (Deputy President, German National Library of Science and Technology), Bessem Aamira (CNUDST, Túnez), John Aspler (Canadian Research Knowledge Network), Paola Carolina Bongiovani (Universidad Nacional de Rosario, Argentina), Jose Benito Gonzalez Lopez (CERN), Owen Iyoha (Eko-Konnect, Nigeria), Merilen Ivask-Oprelianska (University of Tartu Library) y Rachael Kotarski (University of Chicago). La presencia de instituciones africanas y latinoamericanas es mayor que en Crossref, y el consejo incorpora a la propia comunidad de repositorios y bibliotecas. Matt Buys es el Executive Director y también ocupa un puesto en la DOI Foundation.

La **DOI Foundation** se gobierna por un Board of Directors formado por Registration Agencies y Members. No es un consejo de personas a título individual, sino de organizaciones representadas. Entre los miembros del consejo figuran Airiti (Taiwán), BSI Identify (Reino Unido), Chinese DOI (China), CNKI (China), Crossref y DataCite. Los oficiales del consejo incluyen a Ed Pentz (Treasurer, Crossref), Ginny Hendricks (Treasurer, Crossref) y Matt Buys (Vice-Chair, DataCite). La estructura de la fundación refleja la dependencia mutua entre la fundación y sus agencias de registro: Crossref y DataCite son miembros del consejo y, a la vez, los principales registradores de DOI en el mundo académico.

La **DONA Foundation** tiene su sede en Ginebra y administra el Global Handle Registry. Su consejo se renueva por designación y, en julio de 2025, experimentó una transición de liderazgo: Robert Kahn (CNRI) pasó a Chair Emeritus, Ed Pentz (Crossref) fue elegido Chair, y Xihui Zhen (Content Digital Innovation Technology, China) fue elegido Vice-Chair. El consejo actual incluye a Robert Kahn (CNRI, Estados Unidos), Ed Pentz (Crossref, Reino Unido), Xihui Zhen (CDI, China), Stefan Eberhard (Oberson Abels SA, Ginebra) y Jonathan Clark (abogado, Ginebra). La presencia de dos representantes de CNRI y de un abogado suizo refleja el origen de la fundación y su estatus legal en Suiza.

**ORCID** se gobierna por un consejo cuyos miembros varían según la fecha del acta. Entre los nombres que aparecen de forma recurrente figuran Heath Marks (Chair), Clare Appavoo, Nicolas Fressengeas, Lasith Gunawardena, Lisa Janicke Hinchliffe, Devika Madalli, Steve Pinchotti, Simon Porter, Cesar Rendon, Carly Robinson, Lori Schultz, Mercury Shitindo y Ellen Tise. Las afiliaciones incluyen University of Illinois, Canadian Research Knowledge Network, University of Lorraine, University of Sri Jayewardenepura, Digital Science, CINCEL/ANID Chile, Consortia SAS Colombia y Stellenbosch University. La representación del Sur Global es mayor que en Crossref, aunque la presidencia y los puestos clave siguen concentrados en instituciones del Norte Global.

**ROR** no es una organización independiente ni una entidad legal propia. Se opera como iniciativa colaborativa de California Digital Library, Crossref y DataCite. Las tres organizaciones gobernantes comparten responsabilidad sobre la gobernanza, las operaciones, los recursos y la toma de decisiones, según un Memorandum of Agreement. ROR no puede ser gobernado, comprado, controlado ni vendido a una entidad comercial. La gobernanza de ROR es, por tanto, indirecta: quienes gobiernan Crossref y DataCite gobiernan ROR. No existe un consejo propio de ROR con miembros independientes.

**Interconexiones personales**

El cruce de los nombres que aparecen en cada consejo revela un patrón de concentración. La tabla siguiente recoge las personas que ocupan puestos en más de una de estas infraestructuras.

| Persona | Crossref | DataCite | DOI Foundation | DONA | ORCID | ROR |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **Ed Pentz** | Assistant Secretary | — | Treasurer | Chair | Ex-Chair (2014-2017) | Vía Crossref |
| **Ginny Hendricks** | Chief Program Officer | — | Treasurer | — | — | Vía Crossref |
| **Matt Buys** | — | Executive Director | Vice-Chair | — | Ex-Director de Engagement | Vía DataCite |
| **Lisa Schiff** | Miembro (CDL) | — | — | — | — | Vía CDL |
| **John Chodacki** | Representa a CDL | Representa a CDL | — | — | Vínculo vía Org ID | Advisory Group |

Cuatro personas aparecen en más de un consejo. Ed Pentz ocupa puestos simultáneos en Crossref, la DOI Foundation y DONA, y presidió ORCID entre 2014 y 2017\. Ginny Hendricks es Chief Program Officer en Crossref y comparte el puesto de Treasurer en la DOI Foundation con Ed Pentz. Matt Buys dirige DataCite y es Vice-Chair de la DOI Foundation. John Chodacki representa a California Digital Library en los consejos de Crossref y DataCite, participó en la iniciativa Org ID que dio origen a ROR, y forma parte del Advisory Group de la ARK Alliance.

La concentración no es anecdótica. Estos puestos deciden las políticas de resolución, las tarifas, los estándares de metadatos y la relación con los registradores nacionales. La coincidencia de nombres en varios consejos constituye la estructura misma de la gobernanza.

**Interconexiones organizacionales**

Además de las personas, hay organizaciones que se sientan en varios consejos a la vez.

| Organización | Crossref | DataCite | DOI Foundation | DONA | ROR |
| :---- | :---- | :---- | :---- | :---- | :---- |
| **Crossref** | — | — | Miembro | — | Gobernante |
| **DataCite** | — | — | Miembro | — | Gobernante |
| **California Digital Library** | Miembro | Miembro (vía Chodacki) | — | — | Gobernante |
| **CNRI** | — | — | — | Dos representantes | — |

Las organizaciones que aparecen en más de un consejo son **Crossref**, **DataCite** y **California Digital Library**. **Crossref** y **DataCite** son miembros de la **DOI Foundation** y, a la vez, dos de las tres organizaciones gobernantes de **ROR**. **California Digital Library** tiene un escaño en el consejo de **Crossref**, otro en **DataCite**, y es la tercera organización gobernante de **ROR**. **CNRI** tiene dos representantes en el consejo de **DONA**.

**California Digital Library como nodo de la red**

La posición de CDL ilustra la arquitectura en capas que este capítulo describe. CDL es una de las tres organizaciones gobernantes de ROR, junto con Crossref y DataCite. Tiene un escaño en el consejo de Crossref y otro en DataCite. Participó en la iniciativa Org ID, junto con Crossref, DataCite y ORCID, que condujo a la creación de ROR. Y administra, a través del University of California Curation Center (UC3), la infraestructura de ARK.

La consecuencia doble, por un lado, confirma la concentración: una misma institución, CDL, participa en la gobernanza de Crossref, DataCite, ROR y ARK. Por otro, matiza la lectura de ARK como alternativa soberana al DOI. ARK nació como una respuesta abierta y descentralizada al DOI, y su gobernanza global se apoya en la ARK Alliance, el consorcio que mantiene la especificación. La transición hacia “ARKs in the Open”, impulsada por Chodacki tras la jubilación de John Kunze en 2022, trasladó responsabilidades operativas de CDL a una coalición más amplia, con organizaciones como Lyrasis. Esa coalición sigue radicada en Estados Unidos y mantiene vínculos con las mismas instituciones que gobiernan el ecosistema del DOI.

Esta observación no invalida el argumento del capítulo, lo precisa. Las alternativas al DOI, como **ARK**, **dARK**, **ARK-CAICYT** o **PIDsLink**, ofrecen modelos técnicos y financieros distintos, y su gobernanza global tiende a reproducir la concentración del ecosistema dominante. La descentralización técnica de ARK y de sus implementaciones regionales coexiste con una gobernanza global que se apoya en instituciones del Norte Global. La construcción de alternativas soberanas en el Sur Global, como **ARK-CAICYT** o **dARK**, ocurre dentro de un marco cuyas reglas de interoperabilidad se deciden en esos mismos foros.

CDL endorsó la Declaración de Barcelona sobre Información de Investigación Abierta en abril de 2025, bajo la dirección de Chodacki. La declaración promueve la apertura de los metadatos de investigación y se opone a su privatización por parte de las grandes editoriales. La adhesión de CDL sitúa a la institución en una posición intermedia: participa en la gobernanza de las infraestructuras comerciales e impulsa iniciativas que buscan abrir sus metadatos.

**Lectura crítica: Tres observaciones se desprenden del mapa.**

La primera es la concentración de personas. Ed Pentz ocupa simultáneamente puestos en Crossref, la DOI Foundation, DONA y, hasta 2017, ORCID. Ginny Hendricks es Chief Program Officer en Crossref y Treasurer en la DOI Foundation. Matt Buys dirige DataCite y es Vice-Chair de la DOI Foundation. John Chodacki representa a CDL en Crossref y DataCite y participa en la gobernanza de ARK. La coincidencia de nombres en varios consejos no es un detalle administrativo; es la estructura de la gobernanza.

La segunda es la arquitectura en capas. ROR no tiene consejo propio: su gobernanza la ejercen Crossref y DataCite, que a su vez tienen representación en la DOI Foundation. La DOI Foundation, por su parte, es miembro de DONA. Las decisiones sobre el registro de organizaciones de investigación pasan por las mismas personas que deciden sobre el DOI y sobre el Handle System. La cadena de dependencias es vertical.

La tercera es la distribución geográfica de los consejos. Los puestos de presidencia, tesorería y secretaría están ocupados por personas radicadas en Estados Unidos, Reino Unido, Francia, Suiza y Alemania. La representación del Sur Global existe en los consejos de DataCite, ORCID y Crossref, y no alcanza los puestos de dirección. La incorporación de Oscar Donde al consejo de Crossref en 2026 es un avance, y no altera la composición estructural del poder de decisión.

Estas observaciones tienen consecuencias para el argumento del capítulo. La infraestructura de identificación persistente no es un conjunto de sistemas técnicos independientes, sino una red de organizaciones y personas que comparten puestos de decisión. Quien controla el DOI controla también, en la práctica, el Handle System, el registro de organizaciones de investigación y, en gran medida, el registro de investigadores. La centralización que Okune describía como “comercial y geopolíticamente sesgada” se materializa en una lista concreta de nombres que se repiten de un consejo a otro.

Esta concentración tiene una consecuencia adicional. Las iniciativas del Sur Global que se examinaron antes, como **ARK-CAICYT**, **dARK**, **PIDsLink** y **DOCiD**, operan en un ecosistema donde las reglas de interoperabilidad, los estándares de metadatos y las políticas de resolución se deciden en foros a los que esas iniciativas no tienen acceso directo. La construcción de alternativas soberanas es posible, y su integración con el ecosistema global depende de decisiones que se toman en consejos donde la representación del Sur Global es minoritaria y no alcanza los puestos de dirección. La descentralización técnica que proponen estas iniciativas tiene, por tanto, un límite estructural: la gobernanza de la infraestructura con la que deben interoperar sigue concentrada en un grupo reducido de actores del Norte Global.

## **APLICACIONES DE LOS PID EN DISTINTOS CAMPOS**

Los identificadores persistentes no son un fin en sí mismos. Son herramientas al servicio de un propósito más amplio: hacer que el conocimiento, en todas sus formas, sea localizable, citable y reutilizable a lo largo del tiempo. Su utilidad trasciende la esfera académica para extenderse a la industria, el gobierno, la salud, la cultura y, cada vez más, la vida cotidiana.

Este capítulo ofrece un panorama de aplicaciones concretas de los PID en distintos dominios. Examina cómo la identificación persistente resuelve problemas específicos (ambigüedad, obsolescencia, falta de interoperabilidad) y cómo, en cada caso, las decisiones sobre qué identificar y cómo hacerlo reflejan tensiones más amplias entre lo público y lo privado, lo centralizado y lo distribuido, lo local y lo global.

**Investigación académica y científica**

La esfera académica es, con diferencia, el ecosistema donde los PID han alcanzado mayor visibilidad y adopción. Aquí, los identificadores persistentes constituyen la infraestructura invisible que sostiene la comunicación científica: permiten citar un artículo, localizar un conjunto de datos, reconocer a un investigador y acreditar a una institución.

**Publicaciones científicas**

El **DOI** es, en este dominio, el identificador dominante. Se asigna a artículos, capítulos de libros, actas de congresos y otros productos editoriales, y garantiza que una publicación pueda encontrarse incluso si cambia de ubicación física en la web. **Crossref**, el principal registrador de **DOI** para publicaciones académicas, procesa más de 40 millones de **DOI** y facilita la citación en millones de artículos cada año (Crossref, 2025).

El **ISSN** cumple una función complementaria: identifica las publicaciones seriadas (revistas, periódicos, anuarios) en las que aparecen esos artículos. Su integración con bases de datos como **PubMed** o **Scopus** permite rastrear, evaluar y clasificar una revista, lo que a su vez influye en su visibilidad y prestigio.

El impacto de estos identificadores en la accesibilidad de la literatura científica es significativo. Los estudios han demostrado que el uso de **DOI** reduce la pérdida de acceso a los artículos en aproximadamente un 30%, en comparación con sistemas que dependen únicamente de URL (Klein & Balakireva, 2020, 2022). Esta reducción no es uniforme: depende de que los editores mantengan actualizados sus registros, lo que no siempre ocurre, como señalan las críticas del **IETF** (Touch, lista de correo del IETF, 2000).

Esta dependencia de la actualización manual es uno de los puntos débiles del sistema. Un **DOI** no garantiza la accesibilidad del artículo; solo garantiza que, si el editor mantiene actualizado el registro, el artículo puede localizarse. En la práctica, muchos editores no actualizan los registros cuando los artículos cambian de ubicación, lo que convierte al DOI en un enlace roto con una promesa incumplida (Klein & Balakireva, 2022).

**Conjuntos de datos**

La ciencia abierta ha impulsado el reconocimiento de los datos de investigación como productos científicos legítimos, merecedores de citación y atribución. **DataCite**, una organización internacional sin ánimo de lucro, ha sido fundamental en este proceso, pues promueve el uso de **DOI** para conjuntos de datos depositados en repositorios como **Zenodo**, **Figshare** y **Dryad** (DataCite, 2025).

Un **DOI** para datos permite citar un conjunto de datos de la misma manera que un artículo, lo que incentiva su compartición y reutilización (Cousijn et al., 2021). Además, el **DOI** proporciona un registro persistente de la existencia del conjunto de datos, incluso si el repositorio original cambia de políticas o desaparece, siempre que el resolutor de **DOI** siga funcionando y los metadatos permanezcan actualizados.

El modelo de **DataCite** reproduce las mismas barreras que el **DOI** académico: las tarifas de registro excluyen a las instituciones con recursos limitados. Como resultado, los datos producidos en el Sur Global, donde la capacidad de pago es menor, tienen menos probabilidades de recibir un **DOI** y, por tanto, de ser citados y reutilizados. Es otra manifestación de la brecha que recorre todo el ecosistema de **PID**.

Los **RRID** (Research Resource Identifiers) complementan esta funcionalidad en el dominio de los recursos biológicos. Un anticuerpo, una línea celular o un modelo animal pueden identificarse de manera única, lo que permite a otros investigadores reproducir experimentos con el mismo material. El Antibody Registry, por ejemplo, asigna **RRID** a más de 2 millones de anticuerpos (SciCrunch, 2025), lo que facilita la transparencia en la investigación biomédica.

**Autores e instituciones**

La atribución correcta es uno de los problemas más persistentes en la comunicación académica. Las homonimias, los cambios de nombre y las variaciones en la transcripción del nombre han dificultado durante mucho tiempo el seguimiento de la producción científica. **ORCID**, lanzado en 2012, ofrece una solución: un identificador de 16 dígitos que permanece asociado a un investigador a lo largo de toda su carrera (Meadows et al., 2019).

La adopción de **ORCID** se ha acelerado por las políticas de revistas y agencias de financiación. Más del 90% de las revistas científicas exigen **ORCID** para publicar (ORCID, 2025), y muchas agencias de financiación, como la Comisión Europea o los NIH, lo requieren para presentar proyectos. La integración de **ORCID** con sistemas editoriales y repositorios ha reducido los errores de atribución y ha facilitado el seguimiento de la producción científica.

La dependencia de **ORCID** para la evaluación académica y la asignación de financiación convierte a su sistema de gobernanza en un punto de control crítico. **ORCID**, aunque sin ánimo de lucro, está gobernado por un consejo en el que las grandes editoriales tienen una influencia significativa (Okune & Chan, 2023). Esto plantea dudas sobre la neutralidad del sistema y su capacidad para servir a los intereses de la comunidad científica en su conjunto, más allá de los de la industria editorial.

Las instituciones, por su parte, han encontrado en **ROR** (Research Organization Registry) un estándar común para identificar organizaciones (ROR, 2025). **ROR** permite desambiguar las afiliaciones institucionales en publicaciones y proyectos, y su integración con **ORCID** y **CrossRef** facilita el seguimiento de la producción científica por institución, país o región.

**Repositorios institucionales**

Los repositorios institucionales, que las universidades y centros de investigación mantienen para depositar y preservar su producción científica, dependen de los **PID** para garantizar la accesibilidad y citación de los objetos que albergan. El **Handle System** se utiliza ampliamente en repositorios construidos sobre plataformas como **DSpace**, lo que proporciona identificadores persistentes que permiten la integración con redes nacionales e internacionales (Sayão, 2007).

En América Latina, la Red Federada de Repositorios Institucionales de Publicaciones Científicas (**LA Referencia**) ha promovido el uso de identificadores persistentes como condición para la interoperabilidad entre repositorios de la región (LA Referencia, 2025). La dependencia del DOI para la indexación ha generado tensiones: muchas revistas latinoamericanas no pueden pagar las tarifas de **Crossref**, lo que las excluye de los principales circuitos de visibilidad (Authier & Tavella, 2024).

**Bibliotecas y archivos digitales**

Las bibliotecas han sido siempre instituciones dedicadas a organizar y preservar el conocimiento. No es casual que los primeros sistemas de identificación persistente (PURL, Handle, ARK) surgieran en entornos bibliotecarios y archivísticos. La experiencia de las bibliotecas nacionales de distintos continentes ofrece lecciones valiosas sobre cómo la identificación persistente puede articularse con las funciones tradicionales de estas instituciones, como la compilación de la bibliografía nacional. Estas experiencias no son homogéneas: en Europa predomina un modelo público basado en estándares abiertos, mientras que en otras regiones se observa una mayor diversidad de enfoques, que van desde la adopción de estándares comerciales hasta el desarrollo de sistemas propios.

**Europa: el modelo URN:NBN y sus variantes**

**Finlandia: URN como servicio público**

La Biblioteca Nacional de Finlandia ha sido pionera en la prestación de servicios de identificadores persistentes. Desde finales de la década de 1990, ofrece el identificador **URN** (Uniform Resource Name) de forma gratuita a instituciones de educación superior y organizaciones de patrimonio cultural (National Library of Finland, 2025). Este identificador, basado en el estándar **URN:NBN** (National Bibliography Number), es un servicio público que permite a cualquier institución finlandesa asignar identificadores persistentes a sus objetos digitales.

El servicio de resolución de la Biblioteca Nacional de Finlandia, operativo en [urn.fi](https://urn.fi/) desde 2007, resuelve identificadores URN y los convierte en direcciones web persistentes. La Biblioteca es uno de los trece operadores de la red internacional URN:NBN (Hakala, 2025), que agrupa a bibliotecas nacionales europeas. En el ámbito académico finlandés, los URN son el sistema de PID más utilizado en los repositorios institucionales.

La decisión de la Biblioteca Nacional de Finlandia de ofrecer este servicio sin coste y como parte de sus funciones institucionales refleja una concepción de la identificación persistente como bien público, no como producto comercial. Este enfoque contrasta con el modelo del DOI, que requiere el pago de tarifas por cada identificador asignado, y demuestra que es posible construir infraestructuras de identificación sobre bases no comerciales.

**Suecia: URN:NBN y el repositorio DiVA**

La Biblioteca Nacional de Suecia (Kungliga biblioteket) ha adoptado un enfoque similar, pues proporciona servicios de registro para el espacio de nombres urn:nbn:se (National Library of Sweden, 2025). Este identificador se ha integrado estrechamente con el repositorio académico sueco DiVA, que asigna un URN:NBN a todas las publicaciones depositadas.

La robustez de este modelo fue reconocida formalmente en octubre de 2001, cuando el espacio de nombres **URN:NBN** se registró ante el IETF mediante la RFC 3188, actualizada posteriormente en la RFC 8458 (2018). El registro fue gestionado por la Biblioteca Nacional de Finlandia en nombre de la Conference of European National Librarians (CENL) y la Conference of Directors of National Libraries (CDNL). Desde entonces, se han asignado decenas de millones de URN:NBN, y el espacio de nombres está disponible de forma gratuita para las bibliotecas nacionales, que pueden permitir a otras organizaciones asignar identificadores y utilizar sus servicios de resolución sin coste o mediante tarifas que cubren el mantenimiento (Hakala, 2025). Este dato no es anecdótico: muestra que la identificación persistente puede sostenerse mediante acuerdos institucionales y cooperación internacional, sin necesidad de recurrir a modelos comerciales.

Este modelo, compartido por las bibliotecas nacionales de Alemania, Finlandia, Noruega, Países Bajos y otros países europeos, demuestra que es posible construir infraestructuras de identificación persistente sobre bases no comerciales. El espacio de nombres NBN está disponible de forma gratuita para las bibliotecas nacionales, que pueden permitir a otras organizaciones asignar URN:NBN y utilizar sus servicios de resolución sin coste.

**Francia: la apuesta por ARK**

La Bibliothèque nationale de France (BnF) constituye un caso particularmente ilustrativo. En 2006, la BnF realizó un análisis de requisitos basado en riesgos para adoptar un sistema de identificación persistente (Bermès, 2006). Dos criterios fueron decisivos: la independencia financiera de la autoridad de asignación, que descartó los identificadores sujetos a tarifas como los DOI, y la independencia técnica, que descartó los identificadores que dependían de software especializado o servicios externos como Handle o PURL (Bermès, 2006).

La BnF optó por ARK (Archival Resource Key), un sistema creado en 2001 por la California Digital Library que permite identificar todo tipo de recursos (físicos, digitales o incluso intangibles) sin depender de servicios de resolución centralizados (Kunze, 2003). La implementación de ARK en la BnF, que comenzó en 2014, ha permitido asignar identificadores persistentes a las noticias del Catálogo General, a los documentos digitales de Gallica y a otras colecciones (BnF, 2025).

La decisión de la BnF fue estratégica: los ARK pueden implementarse directamente en un servidor web local, sin necesidad de recurrir a un punto de resolución DNS como [dx.doi.org](https://dx.doi.org/) o [handle.net](https://handle.net/). La propia BnF señala que la fragilidad de estos puntos de resolución es comparable a la de cualquier nombre DNS, y que ninguno de ellos ha demostrado ser tan longevo como [bnf.fr](https://bnf.fr/) (Bermès, 2006). Esta autonomía técnica y financiera ha permitido a la BnF garantizar la persistencia de sus identificadores sin depender de actores externos.

**Luxemburgo: [Persist.lu](https://persist.lu/)**

La Biblioteca Nacional de Luxemburgo (BnL) ha implementado un sistema de identificadores persistentes basado en el formato ARK, denominado [persist.lu](https://persist.lu/) (BnL, 2020). Lanzado en julio de 2020, el servicio ofrece a cualquier organización establecida en Luxemburgo la posibilidad de crear sus propios identificadores ARK, siempre que cumpla ciertos requisitos técnicos y organizativos. La BnL asigna estos identificadores a contenido digitalizado y a todas las publicaciones digitales, lo que garantiza su accesibilidad a largo plazo. El servicio se enmarca en la misión legal de la BnL de perpetuar el patrimonio escrito y garantizar el acceso permanente a los recursos digitales nacionales. Un ARK asignado a una publicación en 2020 permanecerá accesible con la misma URL en 2040, incluso si las plataformas y los soportes digitales han cambiado o dejado de existir.

La BnL, que es también la agencia nacional de asignación de ISBN, ISSN e ISMN, participa en la comunidad internacional *ARKs-in-the-Open* y en su grupo de trabajo técnico, que supervisa el desarrollo y mantenimiento de las especificaciones, el software y los servidores que sustentan la infraestructura ARK (BnL, 2020). La decisión de la BnL de adoptar ARK responde a un análisis de los esquemas existentes (ARK, DOI, Handle, PURL y URN:NBN) y a la necesidad de un sistema que garantice la interoperabilidad y la reutilización.

**Otros países europeos**

Además de los casos ya mencionados, existen otras bibliotecas nacionales europeas que mantienen servicios de identificadores persistentes:

* **Alemania**: La Deutsche Nationalbibliothek utiliza el identificador URN:NBN:DE para sus publicaciones en línea, lo que proporciona direcciones permanentes independientes de su ubicación en internet (DNB, 2025). Durante varios años, fue obligatorio utilizar **URN:NBN:DE** para depositar tesis doctorales y otras publicaciones digitales en la Biblioteca Nacional de Alemania.
* **Países Bajos**: La Koninklijke Bibliotheek (KB) es un usuario activo de URN:NBN y asigna identificadores URN:NBN:NL a todos los elementos de sus colecciones digitales (KB, 2025).
* **Noruega**: La Nasjonalbiblioteket utiliza el sistema URN:NBN, con un resolutor disponible en urn.nb.no (National Library of Norway, 2025).
* **Italia**: El proyecto NBN Italia (NBN:IT) ha implementado un servicio de identificación persistente basado en el estándar NBN, que asigna a las bibliotecas nacionales la responsabilidad exclusiva de gestionar el subdominio nacional (NBN Italia, 2025).
* **Austria**: La Österreichische Nationalbibliothek opera un resolutor para URN:NBN en [resolver.obvsg.at](https://resolver.obvsg.at/) (ONB, 2025).
* **Suiza**: La Schweizerische Nationalbibliothek también utiliza el sistema URN:NBN (NL, 2025).

Estos sistemas, basados en el estándar URN:NBN, están actualmente en uso activo en al menos trece países europeos, y la biblioteca nacional suele proporcionar los servicios y la coordinación (Hakala, 2025). El espacio de nombres NBN está disponible de forma gratuita para las bibliotecas nacionales, que pueden permitir a otras organizaciones asignar URN:NBN y utilizar sus servicios de resolución sin coste, según el modelo descentralizado y público que caracteriza a estas iniciativas.

La Conference of European National Librarians (CENL) ha promovido activamente el uso de identificadores persistentes entre las bibliotecas nacionales europeas, con un grupo de trabajo que recomienda la implementación de un *National Libraries Resolver Discovery Service* (CENL, 2023).

**Asia: sistemas nacionales y estándares internacionales**

En Asia, la adopción de PID por parte de las bibliotecas nacionales es más diversa que en Europa, donde el estándar URN:NBN está ampliamente coordinado, y a menudo se apoya en DOI o en sistemas nacionales propios, en lugar de un estándar regional unificado.

**Japón: la Biblioteca Nacional de la Dieta (NDL) y sus identificadores persistentes**

La Biblioteca Nacional de la Dieta de Japón (NDL) es un caso paradigmático en Asia. La NDL asigna identificadores persistentes **NDL** (info:ndljp/pid/) a todos los libros electrónicos y revistas electrónicas de la Bibliografía Nacional, así como a los objetos digitales adquiridos (NDL, 2025). Además, la NDL asigna DOI a las reproducciones digitales de sus colecciones y a otros objetos digitales como medio para garantizar su accesibilidad permanente (NDL, 2025).

Esta combinación de un sistema propio y la adopción del DOI refleja una estrategia pragmática: el identificador NDL garantiza el control local sobre la identificación, mientras que el DOI asegura la interoperabilidad con el ecosistema editorial internacional. La NDL también ha vinculado el identificador NDL con el estándar ISNI y ORCID, lo que integra sus sistemas de identificación con las infraestructuras globales de autoría.

**China: el Identificador de Objeto Digital Chino (CDOI)**

La Biblioteca Nacional de China ha desarrollado su propio sistema de identificación persistente, denominado Chinese Digital Object Identifier (**CDOI**) (NLC, 2025). Este sistema se basa en el Handle System y mantiene la compatibilidad con él, pues reserva el prefijo 108 en Handle. El CDOI está orientado a los recursos de las bibliotecas públicas del país. El desarrollo de un sistema propio refleja las preocupaciones por la soberanía digital que también se observan en otras regiones: China opta por una infraestructura nacional que no dependa de actores externos.

**Corea del Sur: ISNI y vínculos con el ecosistema científico**

La Biblioteca Nacional de Corea ha sido particularmente activa en la adopción de estándares internacionales. En 2016, estableció el consorcio ISNI-KOREA en cooperación con 14 instituciones para la asignación del ISNI (International Standard Name Identifier) (NLK, 2025). Posteriormente, en 2021, firmó un acuerdo con el Korea Institute of Science and Technology Evaluation and Planning (KISTEP) para vincular el ISNI con los sistemas de información de investigadores. La biblioteca también gestiona su propio identificador para registros de autoridad, conocido como National Library of Korea ID (NLK ID / KAC ID). Este enfoque combina la adopción de estándares internacionales (ISNI) con el mantenimiento de un sistema de autoridad nacional.

**Taiwán: identificadores de la Biblioteca Nacional Central**

La Biblioteca Nacional Central de Taiwán (NCL) mantiene su propio sistema de identificadores persistentes para el control de autoridades, pues asigna códigos de identificación a sus registros (NCL, 2025).

**Tailandia: impulso hacia los PID y los metadatos abiertos**

La Biblioteca Nacional de Tailandia ha mostrado un interés creciente en los identificadores persistentes. En 2025 organizó una sesión titulada *Advancing Open Science with PIDs and Metadata*, en la que exploró el papel crucial de los PID y los metadatos abiertos para mejorar la visibilidad y el impacto de la investigación (NLT, 2025). Esta iniciativa refleja una conciencia creciente en el Sudeste Asiático sobre la importancia de los PID para la ciencia abierta.

**África: el modelo panafricano y las iniciativas regionales**

En África, el panorama de los PID gestionados por bibliotecas nacionales es más incipiente que en Europa o Asia, y han surgido iniciativas regionales relevantes que trascienden el ámbito de las bibliotecas nacionales individuales.

**La iniciativa panafricana: Africa PID Alliance y DOCiD**

Más allá de las bibliotecas nacionales individuales, en África ha surgido una iniciativa regional de gran relevancia: la Africa PID Alliance (Africa PID Alliance, 2025). Esta alianza, una comunidad de especialistas en PID en y desde África, tiene la misión de «asegurar el futuro de la innovación africana, el conocimiento indígena y el patrimonio cultural».

Su proyecto insignia es **DOCiD™** (Digital Object Container Identifier), un sistema de identificadores persistentes «construido en África, para África» (Africa PID Alliance, 2025). DOCiD está diseñado para conectar y preservar la producción académica del continente y el conocimiento indígena. La iniciativa enfatiza que los PID no son solo herramientas técnicas, sino que son «clave para proteger la soberanía de los datos, asegurar la visibilidad y permitir la reutilización del conocimiento africano en términos africanos» (Africa PID Alliance, 2025). Este enfoque refleja las mismas preocupaciones sobre soberanía digital y equidad que se observan en iniciativas como ARK-CAICYT en América Latina.

La Africa **PID** Alliance ha establecido alianzas estratégicas con organizaciones como la African Library and Information Associations and Institutions (AfLIA) para promover la adopción de PID en el continente (AfLIA, 2025). **AfLIA**, a su vez, ha recibido apoyo de DataCite a través de su Global Access Fund para ofrecer cursos de formación sobre el papel crucial de los PID (como DOI, ORCID iD y ROR) en la mejora de la visibilidad de la producción académica africana (DataCite, 2025). DataCite también ha participado en foros como el African National Libraries Forum para destacar el papel de los PID en la visibilidad de las colecciones de las bibliotecas nacionales africanas.

**Sudáfrica: Biblioteca Nacional de Sudáfrica**

La Biblioteca Nacional de Sudáfrica (NLSA) es la agencia nacional de asignación de ISBN, y no se ha documentado la implementación de un sistema de identificación persistente más allá de los estándares internacionales tradicionales (NLSA, 2025).

**Egipto: Biblioteca y Archivos Nacionales de Egipto**

La Biblioteca y Archivos Nacionales de Egipto (Dar el-Kutob) cuenta con un identificador persistente, aunque su uso parece más vinculado a sistemas de autoridad, como el *Thesaurus Linguae Aegyptiae*, que a un servicio de identificación público generalizado (NLAE, 2025).

**Kenia: Servicio de Bibliotecas Nacionales de Kenia**

El Kenya National Library Service (KNLS) mantiene el control bibliográfico nacional mediante la asignación de **ISBN** y la publicación de la Kenya National Bibliography (KNLS, 2025). No se ha identificado un sistema digital de **PID** más allá de estos mecanismos tradicionales.

**Oriente Medio: adopción de estándares y sistemas de autoridad**

En Oriente Medio, la adopción de **PID** por parte de las bibliotecas nacionales es diversa y, en general, menos extendida que en Europa. Las iniciativas más destacadas incluyen la adopción de estándares internacionales y el desarrollo de sistemas de autoridad para el control bibliográfico.

**Emiratos Árabes Unidos: Biblioteca y Archivos Nacionales de los EAU y DataCite**

En enero de 2025, la Biblioteca y Archivos Nacionales de los Emiratos Árabes Unidos (NLA) se unió a la comunidad **DataCite** y estableció un Consorcio **DOI** en los EAU (NLA, 2025). Este consorcio permite a organizaciones de todo el país asignar DOI a una amplia gama de recursos. La iniciativa busca alinear la infraestructura de investigación abierta del país con los estándares globales de ciencia abierta. Es un ejemplo de adopción nacional del estándar DOI, en lugar de desarrollar un sistema propio.

**Israel: Biblioteca Nacional de Israel**

La Biblioteca Nacional de Israel (NLI) utiliza identificadores persistentes para el control de autoridades. Históricamente, utilizó el NLI ID, que ha sido reemplazado por un nuevo identificador conocido como J9U entity ID, también denominado National Library of Israel **J9U ID** (NLI, 2025). Este identificador se utiliza en plataformas como Wikidata para referenciar entidades de autoridad controladas por la biblioteca. Es un sistema de identificación para registros de autoridad, similar al que utilizan otras bibliotecas nacionales para sus catálogos.

**Catar: Biblioteca Nacional de Catar**

La Biblioteca Nacional de Catar (QNL) actúa como guardiana del patrimonio documental del país. Aunque se ha documentado el uso de identificadores como **ROR** (Research Organization Registry) y **VIAF** (Virtual International Authority File) para identificar a la propia biblioteca como entidad, no se ha encontrado evidencia de que la QNL gestione su propio sistema de PID para sus colecciones digitales (QNL, 2025). Recientemente, la biblioteca lanzó la Qatar Research Collection (MANARA), una base de datos nacional para documentar la producción investigadora relacionada con Catar, y no se especifica el tipo de identificador persistente utilizado.

**Industria y tecnología**

El sector privado ha adoptado los PID con una lógica diferente: no tanto para la preservación, sino para la optimización de procesos, la gestión de activos digitales y la trazabilidad en las cadenas de valor.

**Propiedad intelectual y gestión de activos**

**ISNI** (International Standard Name Identifier) ha sido adoptado por la industria editorial y musical para identificar a autores, compositores e intérpretes. Plataformas como Amazon Books utilizan ISNI para desambiguar autores y facilitar la catalogación de sus catálogos (ISNI, 2025). En el ámbito musical, ISNI permite distinguir entre artistas con nombres idénticos, un problema recurrente en las plataformas de streaming, y vincular correctamente las obras con sus creadores.

El **DOI** se ha extendido más allá de las publicaciones académicas para abarcar software, patentes y otros activos digitales. Asignar un DOI a una versión específica de software permite citarla de manera precisa en publicaciones científicas, lo que es fundamental para la reproducibilidad de la investigación computacional.

Esta expansión del **DOI** hacia la esfera comercial plantea una pregunta incómoda: ¿quién controla los identificadores de los activos digitales? En la industria, el control de los PID suele recaer en las mismas corporaciones que gestionan los activos, lo que crea un ecosistema cerrado donde la persistencia depende de la continuidad de la empresa. Esto contrasta con el modelo público de las bibliotecas nacionales y subraya la tensión entre la identificación como bien público y como herramienta de mercado.

**Gestión de datos empresariales**

Las empresas que operan en ecosistemas de innovación abierta utilizan identificadores como ROR para vincular sus actividades con instituciones de investigación y agencias de financiación. Grandes corporaciones como Sony han adoptado el Handle System para la gestión de activos digitales, pues aprovechan su capacidad de resolución persistente para mantener la trazabilidad de productos y documentos a lo largo de su ciclo de vida.

**Gobierno y datos abiertos**

Los gobiernos de todo el mundo están adoptando políticas de datos abiertos que exigen la identificación persistente de la información pública. Los PID garantizan que los ciudadanos, los investigadores y los responsables de políticas puedan acceder y citar de forma fiable los datos gubernamentales.

**Datos gubernamentales y transparencia**

El DOI de DataCite se utiliza para identificar conjuntos de datos estadísticos en plataformas como [Data.gov](https://data.gov/), el portal de datos abiertos del gobierno de Estados Unidos ([Data.gov](https://data.gov/), 2025). Los ARK, por su parte, han sido adoptados por sistemas como HathiTrust para archivar documentos legales y garantizar su accesibilidad a largo plazo (HathiTrust, 2025).

En el ámbito de la transparencia institucional, ORCID ha comenzado a utilizarse para vincular a funcionarios y responsables de políticas con informes técnicos y publicaciones. La NASA, por ejemplo, utiliza ORCID para rastrear la producción científica de su personal y vincularla con los proyectos y misiones en los que participa (NASA, 2025).

**Patrimonio cultural**

Los museos, archivos y bibliotecas nacionales utilizan PID para preservar y compartir el patrimonio cultural en formato digital.

**Colecciones digitales y catalogación**

Los **ARK** han sido adoptados por instituciones culturales como el Smithsonian, que los utiliza para identificar objetos de sus colecciones digitales (Smithsonian, 2025). ISNI, por su parte, se utiliza para catalogar artistas históricos en bases de datos como VIAF (Virtual International Authority File), que integra registros de autoridad de bibliotecas de todo el mundo (VIAF, 2025).

La integración de **PID** en el patrimonio cultural no solo facilita la catalogación y la búsqueda; también permite vincular objetos culturales con publicaciones académicas, exposiciones y proyectos de investigación, lo que crea una red de conocimiento que trasciende las fronteras institucionales.

La identificación del patrimonio cultural también plantea preguntas sobre quién tiene el derecho de nombrar y describir los objetos culturales. Los PID, al ser asignados por instituciones del Norte Global, pueden reflejar sesgos culturales y epistémicos que excluyen las perspectivas de las comunidades de origen. Este es un tema que merece atención, aunque excede el alcance de este libro.

**Salud y biomedicina**

**Investigación clínica y recursos biológicos**

Los **RRID** se utilizan ampliamente en la investigación biomédica para identificar reactivos, líneas celulares y modelos animales (SciCrunch, 2025). Su uso en publicaciones permite a otros investigadores localizar y adquirir exactamente los mismos recursos, lo que es fundamental para la reproducibilidad de los experimentos.

Los **DOI**, por su parte, vinculan los estudios publicados con los conjuntos de datos clínicos depositados en repositorios como Figshare, lo que facilita el acceso a la evidencia que respalda las conclusiones de un artículo. Esta vinculación es particularmente importante en el contexto de la medicina basada en la evidencia, donde la transparencia y la verificabilidad son esenciales.

**Industria del entretenimiento**

La industria del entretenimiento ha descubierto en los PID una herramienta para resolver problemas de catalogación, atribución y gestión de metadatos en un ecosistema cada vez más complejo.

**Música y streaming**

Spotify utiliza **ISNI** para identificar artistas y evitar duplicados en su catálogo (Spotify, 2025). El problema es real: dos bandas pueden llamarse «The Midnight», o un mismo artista puede tener múltiples perfiles debido a variaciones en la grafía de su nombre. ISNI proporciona un identificador único que permite consolidar toda la obra de un artista bajo una única referencia, lo que mejora la experiencia del usuario y simplifica la gestión de derechos.

La integración de ISNI con otros sistemas de identificación (como ORCID para artistas que también son académicos, o DOI para obras musicales publicadas en formato digital) permite una gestión más eficiente del patrimonio musical y audiovisual.

**Series y localización**

Netflix emplea **DOI** para gestionar los metadatos de sus series, lo que facilita la localización de versiones dobladas y subtituladas en distintos idiomas (Netflix, 2025). Un mismo episodio puede existir en decenas de versiones lingüísticas; cada una requiere metadatos precisos que indiquen el idioma, el reparto de doblaje, la fecha de emisión y otros atributos. El DOI proporciona un identificador persistente que permite rastrear cada versión y vincularla con la obra original.

Esta aplicación demuestra la flexibilidad de los PID para adaptarse a dominios alejados del mundo académico. Un identificador es, después de todo, una herramienta para gestionar la complejidad, y el entretenimiento global es un dominio complejo. También revela cómo el control de los identificadores en la industria del entretenimiento está en manos de grandes corporaciones, lo que plantea dudas sobre la gobernanza de los metadatos.

**Agricultura**

La identificación persistente también ha llegado al campo. El **IGSN** (International Generic Sample Number) se utiliza en proyectos como FarmOS para rastrear muestras de suelo y optimizar cultivos mediante datos abiertos (FarmOS, 2025).

Un agricultor que toma una muestra de suelo de una parcela específica puede asignarle un IGSN que la identifique de manera única. Ese IGSN acompaña a la muestra a lo largo de todo su ciclo: análisis de laboratorio, interpretación de resultados, recomendaciones de fertilización, seguimiento del cultivo. Al vincular el IGSN con otros PID (el ORCID del investigador, el DOI del artículo que describe el método, el ROR de la institución que realiza el análisis) se construye una red de trazabilidad que permite optimizar las prácticas agrícolas basadas en evidencia.

Esta aplicación, aunque incipiente, ilustra el potencial de los PID para transformar sectores tradicionalmente alejados de la infraestructura digital. También muestra cómo la identificación persistente puede contribuir a la sostenibilidad agrícola y a la seguridad alimentaria, siempre que las infraestructuras que la sustentan sean accesibles para todos los actores, incluidos los pequeños agricultores del Sur Global.

**Espacio**

La exploración espacial genera volúmenes masivos de datos que deben gestionarse, preservarse y vincularse con publicaciones técnicas. La NASA ha comenzado a integrar RAiD (Research Activity Identifier) en misiones como Artemis para vincular datos de sensores con publicaciones técnicas y otros productos de investigación (NASA, 2025).

Un **RAiD** permite identificar una actividad de investigación (una misión, un experimento, un proyecto) y vincular todos los productos asociados: datos, publicaciones, software, muestras. Esta integración facilita el seguimiento de la producción científica asociada a una misión y permite que investigadores futuros localicen y reutilicen los datos generados.

El uso de RAiD en el dominio espacial subraya la importancia de la identificación persistente para la colaboración internacional. Las misiones espaciales a menudo involucran a múltiples países y agencias; los PID permiten localizar y citar los datos y publicaciones generados, con independencia de la institución que los produzca. La gobernanza de estos identificadores sigue siendo un tema abierto: ¿quién controla los RAiD de las misiones internacionales? ¿cómo se garantiza el acceso equitativo a la infraestructura de identificación para los países participantes?

**Consideraciones finales del capítulo**

**El recorrido por las aplicaciones de los PID revela dos patrones recurrentes.**

El primero es la universalidad del problema que resuelven. Ya sea en un laboratorio de biología molecular, una biblioteca nacional, una plataforma de streaming o una misión espacial, el desafío es el mismo: cómo garantizar que un objeto digital, o un objeto físico representado digitalmente, pueda localizarse, citarse y preservarse a lo largo del tiempo. Los PID son la respuesta técnica a ese desafío, y su eficacia depende de factores que trascienden la tecnología.

El segundo patrón es la diversidad de respuestas. No existe un PID único que sirva para todos los dominios. ORCID identifica personas; ROR identifica instituciones; DOI identifica objetos; RAiD identifica actividades; IGSN identifica muestras; ISNI identifica creadores en la industria cultural. Esta diversidad no es un problema; es una necesidad. Cada dominio tiene sus propias lógicas, sus propias comunidades y sus propias prácticas de identificación.

La diversidad también genera desafíos. La interoperabilidad entre distintos sistemas de identificación es un requisito para que los PID cumplan su promesa de conectar el conocimiento entre dominios. Un artículo (DOI) debe poder vincularse con su autor (ORCID), con la institución que lo financió (ROR), con los datos que lo sustentan (DOI de DataCite), con las muestras analizadas (IGSN) y con el proyecto que lo hizo posible (RAiD). Esta integración, conocida en el ámbito académico como el PID Graph (Cousijn et al., 2021), es la promesa de una red de conocimiento verdaderamente interconectada.

El PID Graph no es neutral. Depende de que todos los nodos de la red compartan metadatos abiertos y de que los sistemas de identificación sean interoperables. Depende también de que las instituciones del Sur Global puedan participar en igualdad de condiciones. Como se ha visto a lo largo de este capítulo, esa igualdad aún está lejos de alcanzarse.

La aplicación de los PID en dominios como el entretenimiento o la agricultura muestra que su utilidad se extiende más allá del ámbito académico. También muestra que la lógica comercial puede impulsar la adopción de PID a una velocidad que el sector público no siempre puede igualar. Esa misma lógica comercial plantea preguntas incómodas: ¿quién controla los identificadores de las obras culturales? ¿quién decide qué cuenta como recurso en la agricultura? ¿quién se beneficia de la trazabilidad de los datos espaciales?

Estas preguntas devuelven al tema central de este libro: los PID son instrumentos de poder. Su aplicación, en cualquier dominio, refleja quién tiene el poder de nombrar, de identificar y de decidir qué cuenta como conocimiento. Como se verá en el próximo capítulo, estas tensiones se manifiestan con particular agudeza en los desafíos estructurales que enfrenta el ecosistema de PID: la sostenibilidad financiera, la interoperabilidad, la obsolescencia tecnológica y, sobre todo, la profunda desigualdad en la adopción y el control de estas infraestructuras.

# **LA BIBLIOTECA NACIONAL MARIANO MORENO (ARGENTINA) Y LA NECESIDAD DE UN IDENTIFICADOR PERSISTENTE NACIONAL BASADO EN URN:NBN**

**Introducción**

La Bibliografía Nacional Argentina (en adelante BNA) es una deuda pendiente. La Biblioteca Nacional Mariano Moreno (en adelante BNMM) tiene el mandato de compilar y publicar la BNA, y desde 2020 ha aprobado un proyecto orientado a reponer los recursos que constituyen la bibliografía nacional retrospectiva e identificar a las autoras y autores nacidos en el país. Este proyecto enfrenta un obstáculo estructural: la normativa de depósito legal vigente no contempla las publicaciones electrónicas.

La Ley 11.723 y el decreto 41223/1934 designan a la Biblioteca Nacional como institución depositaria de las publicaciones entregadas en concepto de depósito legal. Esta normativa no tiene como objetivo reunir la memoria editorial del país, y las publicaciones electrónicas no están contempladas. Como consecuencia, la producción con circuitos de distribución no comerciales y la edición digital quedan excluidas del registro bibliográfico nacional. Los artículos 57 a 64, que regulan el depósito legal, permanecen sin modificación. La Disposición 8/2019 de la Dirección Nacional del Derecho de Autor ha abordado el registro y depósito legal de obras nativas en soporte digital y ediciones bajo demanda. Su rango normativo es inferior al de una ley, y su aplicación depende de la voluntad de los editores.[^13]

El ISBN, identificador estándar para libros, es administrado en Argentina por la Cámara Argentina del Libro, una asociación gremial empresaria sin fines de lucro del sector editorial. La CAL administra la Agencia Argentina de ISBN desde 1982, y su base de datos surge del formulario web que completan los editores o autores. Un diagnóstico de la propia Biblioteca Nacional señala que si la malla de la red del depósito legal deja pasar muchas obras sin identificar, a la del ISBN le ocurre otro tanto (Biblioteca Nacional Mariano Moreno \[BNMM\], 2020).

La producción editorial argentina registrada con ISBN depende de una entidad privada cuyo mandato no es la preservación ni la completitud bibliográfica. Para las publicaciones digitales, no existe un mecanismo de identificación claro. Este capítulo sostiene que la solución requiere que la Biblioteca Nacional desarrolle su propio sistema de identificación persistente basado en el estándar URN:NBN, utilizando el software *CZIDLO*. La propuesta es una apuesta por la soberanía digital y por una infraestructura de identificación que responda a las necesidades de la comunidad bibliotecaria argentina.

**Marco teórico**
**La biblioteca nacional: concepto y evolución**

Las bibliotecas nacionales son instituciones que surgieron en Europa entre los siglos XVI y XIX, vinculadas inicialmente a las colecciones reales y a los procesos de construcción de los Estados modernos. Fernández de Zamora (1986) las define como instituciones responsables de organizar, conservar y difundir el patrimonio bibliográfico y documental de una nación. Su historia se entrelaza con la formación de las identidades nacionales y con la necesidad de los Estados de documentar y controlar la producción intelectual de sus territorios.

Line (1979) señala que el concepto de biblioteca nacional ha variado históricamente y que su definición depende del contexto político y cultural de cada país. No existe un modelo único: algunas bibliotecas nacionales surgieron de colecciones monárquicas, otras se crearon como parte de proyectos nacionales, y otras evolucionaron a partir de bibliotecas universitarias o legislativas. Esta diversidad de orígenes explica la heterogeneidad de sus funciones y estructuras organizativas.

Orera Orera (1997) sistematiza las características que distinguen a las bibliotecas nacionales de otras instituciones bibliotecarias: su carácter de depositarias del patrimonio bibliográfico nacional, su función de coordinación del sistema bibliotecario del país, y su responsabilidad en la producción de la bibliografía nacional. Estas tres funciones se articulan en torno a un mandato común: preservar y dar acceso a la memoria documental de la nación.

En América Latina, la creación de las bibliotecas nacionales estuvo vinculada a los procesos de independencia y a la construcción de los Estados nacionales en el siglo XIX. Soriano (2004) analiza las particularidades de estos procesos en Iberoamérica y señala que las bibliotecas nacionales latinoamericanas enfrentaron desde su origen tensiones entre la herencia colonial, los proyectos nacionales y la dependencia de modelos externos. Estas tensiones persisten en la actualidad y se manifiestan en la debilidad institucional, la insuficiencia presupuestaria y la falta de coordinación con otros actores del sistema bibliotecario.

En el caso argentino, Sabor (1957) documentó el desarrollo histórico de las bibliotecas nacionales y su relación con la producción bibliográfica. Su análisis del caso argentino, incluido en el *Manual de fuentes de información*, constituye una referencia ineludible para comprender la evolución de la bibliografía nacional y las dificultades que enfrentó desde sus orígenes. Sabor (1991) volvió sobre el tema en un diagnóstico crítico de la bibliotecología argentina, donde señaló el declinar económico de la nación y su impacto en las bibliotecas, la ausencia de un pensamiento bibliotecario trascendente y la falta de una revista profesional de jerarquía.

**Funciones de la biblioteca nacional: patrimonio, depósito legal y acceso**

Las funciones de las bibliotecas nacionales se han definido en diversos documentos normativos internacionales. Las *Directrices sobre bibliotecas nacionales* de la UNESCO (Sylvestre, 1987\) establecen que estas instituciones deben reunir, conservar y poner a disposición el patrimonio bibliográfico nacional; actuar como centro nacional de información bibliográfica; coordinar el depósito legal; y producir la bibliografía nacional.

El depósito legal es el instrumento jurídico que permite a las bibliotecas nacionales cumplir con su función patrimonial. Fuentes Romero (2017) analiza cómo el depósito legal convierte a las bibliotecas nacionales en concentradoras de colecciones y responsables de generar registros bibliográficos actualizados. Señala que la eficacia del depósito legal depende de su adecuación a las transformaciones del ecosistema editorial y de la capacidad institucional para hacer cumplir las obligaciones que establece.

La Conferencia Internacional sobre Servicios Bibliográficos Nacionales, celebrada en Copenhague en 1998, formuló recomendaciones específicas sobre el depósito legal. La Recomendación 1 establece que "los estados deberán, con carácter de urgencia, examinar la legislación vigente en materia de depósito y considerar sus disposiciones en función de las necesidades actuales y futuras y, si es necesario, se revisará la legislación existente". La Recomendación 2 señala que "los estados que actualmente no dispongan de legislación sobre depósito legal deberán establecerla cuanto antes". La Recomendación 3 precisa que las nuevas leyes "deberán precisar los objetivos del depósito legal; asegurar que el depósito de los ejemplares permite lograr estos objetivos; se redactarán con una terminología y léxico amplio que contemple todos los tipos de documentos existentes y aportando información de otros que se puedan desarrollar; e incluir medidas que aseguren el cumplimiento de las leyes" (IFLA, 1998).

En el contexto digital, la función patrimonial de las bibliotecas nacionales enfrenta desafíos específicos. La UNESCO (1979) vinculó el depósito legal con la elaboración de la bibliografía nacional, los catálogos colectivos y la formación profesional, y no previó la complejidad que introducirían los recursos digitales. La legislación de depósito legal de muchos países, incluida la Argentina, no contempla adecuadamente las publicaciones electrónicas, lo que genera vacíos en el registro del patrimonio digital.

En el caso argentino, los artículos 57 a 64 de la Ley 11.723 establecen la obligación de depositar tres ejemplares completos de toda obra publicada, dentro de los tres meses siguientes a su aparición. Esta obligación se refiere a las obras impresas y no menciona explícitamente los soportes digitales. La Ley 25.847 no modificó estos artículos. La Disposición 8/2019 de la Dirección Nacional del Derecho de Autor (DNDA) ha cubierto parcialmente el vacío, y su alcance es limitado.

**La bibliografía nacional: definición, tipos y criterios**

La bibliografía nacional es el instrumento mediante el cual se registra periódicamente la producción editorial de un país. La UNESCO (1979) establece que debe existir un órgano bibliográfico nacional responsable de producir los registros bibliográficos nacionales y coordinar el control bibliográfico del país.

La IFLA (2009), en su guía actualizada para la era digital, define la bibliografía nacional como un espejo en el que se refleja la cultura de un país. Esta definición subraya el carácter representativo de la bibliografía nacional: se trata de una selección significativa de la producción intelectual que da cuenta de la identidad cultural de una nación.

González (2011) distingue entre la bibliografía nacional corriente y la retrospectiva. La primera registra la producción editorial a medida que se publica; la segunda reconstruye el inventario de la producción intelectual acumulada de un país. Ambas son complementarias y responden a necesidades diferentes: la corriente permite el control bibliográfico actual; la retrospectiva permite la investigación histórica y la reconstrucción de la memoria editorial.

Los criterios de inclusión de la bibliografía nacional han sido objeto de debate, en general el criterio territorial prevalece sobre otros criterios como el lingüístico o el temático: la bibliografía nacional incluye las publicaciones editadas en el territorio del país, independientemente de la nacionalidad de sus autores o del idioma en que estén escritas. Este criterio territorial se complementa con criterios de selección que varían según los países y que reflejan las prioridades culturales y políticas de cada nación.

La Conferencia de Copenhague (IFLA, 1998\) estableció dos recomendaciones específicas sobre la cobertura de la bibliografía nacional. La Recomendación 4 señala que "las bibliografías nacionales deberán incluir las publicaciones nacionales en curso y si es posible ofrecer una cobertura retrospectiva. Cuando sea necesario se establecerán criterios de selección que se difundirán por la agencia bibliográfica nacional". La Recomendación 5 establece que "la bibliografía nacional deberá incluir los registros de los documentos en todas las lenguas y/o escrituras en que se producen las publicaciones dentro del país; y siempre que sea posible, estos registros deberán ir en las lenguas y/o escrituras de la versión original de la publicación".

La IFLA (2009) complementa estas recomendaciones al señalar que "la bibliografía nacional incluirá todos los tipos de publicaciones pero no necesariamente todas las publicaciones. No es necesario que la exhaustividad sea el objetivo absoluto". Se establece que los criterios de selección deben definirse y difundirse de forma pragmática y regulada, y que la agencia bibliográfica nacional decidirá sobre los diferentes niveles de catalogación para los distintos tipos de publicaciones.

**La biblioteca nacional como agencia bibliográfica nacional**

La relación entre la biblioteca nacional y la bibliografía nacional es orgánica: la biblioteca nacional suele actuar como agencia bibliográfica nacional, produciendo los registros y garantizando el control bibliográfico del país. La UNESCO (1979) recomienda que esta función sea asumida por la biblioteca nacional o por un organismo coordinado con ella.

La IFLA (1979) define a la agencia bibliográfica nacional (ABN) como la unidad organizativa establecida dentro del sistema bibliotecario de un país que asume la responsabilidad de preparar el registro bibliográfico completo y fidedigno para cada nueva publicación emitida en el país, de acuerdo con normas internacionales, y de publicar esos registros con el menor retraso posible en una bibliografía nacional corriente o en curso.

La UNESCO (1977) enumera las funciones básicas del órgano bibliográfico nacional: encargarse de la oficina de depósito legal o de otro punto de acopio de materiales publicados; llevar la lista de fichas de identidad de los autores nacionales; preparar normas bibliográficas y de catalogación nacionales; actuar como órgano nacional centralizado de catalogación; encargarse del centro nacional de las publicaciones en serie; encargarse del servicio nacional que asigne los números internacionales; catalogar la colección nacional; llevar los catálogos colectivos de la colección nacional; cooperar con las actividades de otras organizaciones nacionales de bibliotecas y de información; analizar e indizar el contenido de las monografías y publicaciones en serie; realizar un programa de catalogación en la publicación; actuar como centro de intercambio para el envío y recepción de registros bibliográficos; y facilitar la aportación en campos especializados a los sistemas internacionales de información.

La Declaración Profesional sobre el Control Bibliográfico Universal de la IFLA (2012) reafirma que "la Agencia bibliográfica nacional tiene la responsabilidad de proporcionar los datos bibliográficos autoritativos de las publicaciones de su propio país y hacer accesibles esos datos a otras ABNs, bibliotecas y otros colectivos". Asimismo, establece que "las ABNs, como parte de la creación de los datos bibliográficos autoritativos, tienen también la responsabilidad de documentar los puntos de acceso autorizados para personas, familias, entidades corporativas, nombres de lugar y las referencias fiables para las obras relacionadas con su propio país".

Esta relación presenta tensiones. Fernández de Zamora (2023) analiza las problemáticas que enfrenta la Biblioteca Nacional de México para ejercer sus funciones, entre ellas la producción de la bibliografía nacional, señala que las bibliotecas nacionales latinoamericanas enfrentan tensiones entre patrimonio, acceso, depósito legal y funciones bibliográficas, y que estas tensiones se agudizan en el entorno digital.

En el caso argentino, la Biblioteca Nacional Mariano Moreno ha asumido formalmente la función de agencia bibliográfica nacional, pero su capacidad para ejercerla se ve limitada por la ausencia de normativa adecuada sobre depósito legal digital y por la dependencia del ISBN respecto de una entidad privada. Sabor (1991) señaló que la falta de un liderazgo profesional con autoridad y peso suficientes para peticionar ante los poderes públicos y sensibilizarlos sobre el problema desde una perspectiva técnica agravó la situación. La designación de Jorge Luis Borges como director de la Biblioteca Nacional en 1955, si bien constituyó un acto reparador por las injusticias que el escritor había sufrido, impidió que la institución se convirtiera en un foco irradiante de la labor profesional que podría haber sido el cerebro y el promotor de la gran transformación bibliotecaria que necesitaba el país (Sabor, 1991).

**La bibliografía nacional en el entorno digital**

La transformación digital ha modificado profundamente el ecosistema en el que operan las bibliografías nacionales. La IFLA (2009) señala que las bibliografías nacionales deben adaptarse a los recursos digitales, las publicaciones en línea y los nuevos soportes, y que esta adaptación requiere cambios técnicos, reformas normativas e institucionales.

Russell (2000) analiza el papel de las bibliotecas nacionales en la era digital y señala que estas instituciones deben asumir nuevas funciones relacionadas con la preservación digital, la gestión de metadatos y la coordinación de infraestructuras de identificación. La bibliografía nacional, en este contexto, debe incluir los recursos digitales y garantizar su localización y preservación a largo plazo.

La experiencia internacional muestra que las bibliotecas nacionales que han logrado integrar los recursos digitales en sus bibliografías nacionales han desarrollado infraestructuras de identificación persistente. El estándar URN:NBN es una de las herramientas que han utilizado para este fin. La adopción de este estándar por parte de la Biblioteca Nacional de Argentina permitiría superar las limitaciones actuales y garantizar que la bibliografía nacional argentina registre la producción editorial digital del país.

**La Bibliografía Nacional Argentina y sus actores**

La situación de la BNA se caracteriza por la dispersión de responsabilidades y la ausencia de una agencia bibliográfica nacional consolidada. La BNMM identifica tres actores que deberían coordinarse: la Biblioteca Nacional, la Dirección Nacional de Derecho de Autor y la Cámara Argentina del Libro. Esta coordinación no ha funcionado (Biblioteca Nacional Mariano Moreno, 2020).

La base de datos de la CAL, según la propia institución, no está obligada a proporcionar registros oficiales ni todos los elementos exigidos en el nivel más alto de descripción. Su fuerte son los libros impresos; no registra todos los formatos en cualquier soporte. Para las publicaciones periódicas, la BNMM debe recurrir a la Bibliografía Nacional de Publicaciones Periódicas Argentinas Registradas con ISSN (BINPAR), que registra 7.264 títulos asignados desde 1974\.

La situación del depósito legal digital es crítica. Un estudio comparativo sobre bibliotecas nacionales señala que el depósito legal digital constituye un gran desafío para las bibliotecas nacionales en el contexto actual. En Argentina, la ley no lo contempla explícitamente, y cuando una obra se publica simultáneamente en soporte físico y digital, el depósito legal digital es optativo. La Disposición 8/2019 de la DNDA ha establecido un marco para el registro y depósito de obras nativas en soporte digital, y su alcance es limitado y no ha sido refrendado por una ley.

El resultado es una bibliografía nacional que no puede registrar la producción digital. El diagnóstico de la Biblioteca Nacional señala que las publicaciones electrónicas no están contempladas, lo que deja fuera del registro bibliográfico una parte importante del patrimonio cultural argentino (Biblioteca Nacional Mariano Moreno, 2020).

Sabor (1957) ya había advertido sobre las limitaciones de la bibliografía nacional argentina en su *Manual de fuentes de información*. Al analizar los repertorios bibliográficos nacionales, señaló que la bibliografía argentina se iniciaba tardíamente a partir de la mitad del siglo XIX, cultivada por hombres de gran prestigio intelectual, y que alcanzaba desde el comienzo profundidad y rigor técnico. Sin embargo, el siglo XX marcó un notable descenso en la amplitud y calidad de los repertorios. No se llegó a compilar, disponiendo de tan valiosos antecedentes, un repertorio completo de bibliografía argentina retrospectiva. En cuanto a la bibliografía nacional en curso, su único representante, el *Boletín Bibliográfico Nacional*, era malo y no la reunía en su totalidad (Sabor, 1957).

La falta de repertorios buenos y completos, especialmente sensible para la producción del siglo XX, obligaba a aceptar con valor de actualidad obras publicadas hacía muchos años, y cuya técnica bibliográfica era, en algunos casos, poco satisfactoria. Sabor (1957) concluía que las lagunas de la información bibliográfica argentina eran tan grandes y era tan difícil orientarse a través de lo publicado, que todas esas fuentes, sea cual fuere su categoría, debían utilizarse hasta que se afrontaran las dos tareas bibliográficas imprescindibles en la Argentina: la compilación de una bibliografía nacional retrospectiva y el mantenimiento al día de una bibliografía nacional periódica, completa en cuanto a la clase y cantidad de materiales que incluyera, y realizada con rigor y seriedad técnicos.

**El National Bibliographic Register de la IFLA**

El National Bibliographic Register (NBR) de la IFLA[^14] proporciona un marco comparativo para poder evaluar la situación argentina en el contexto global. La versión del 31 de agosto de 2021, que cubre 48 bibliografías nacionales, ofrece datos sobre los tipos de recursos incluidos, los criterios de selección, las estructuras cooperativas y los estándares de metadatos utilizados por las bibliotecas nacionales de todo el mundo.

**Cobertura de recursos impresos y no impresos**

Los datos del NBR revelan una cobertura amplia y desigual. Entre los recursos impresos, los libros impresos son el tipo más incluido (47 de 47 bibliografías), seguidos por las publicaciones seriadas impresas (42), los mapas (34) y la música impresa (31). Las tesis (11), los folletos (9) y los artículos de publicaciones periódicas (9) tienen una cobertura mucho menor.

Entre los recursos no impresos, excluyendo los en línea, las grabaciones sonoras son el tipo más incluido (28 bibliografías), seguidas por las grabaciones de video (21) y los CD-ROM (16). Los materiales audiovisuales (15) y los gráficos y pósteres (8) tienen una cobertura más limitada. El Braille, con solo 3 bibliografías, es el tipo menos representado.

Estos datos indican que las bibliografías nacionales, incluso en países con sistemas consolidados, tienden a privilegiar los recursos impresos tradicionales. La inclusión de recursos digitales, aunque creciente, no está universalizada.

**Criterios de selección para recursos digitales**

El NBR también analiza los criterios de selección para recursos digitales. Los datos muestran que 13 de 48 bibliografías nacionales declaran tener criterios de selección para recursos digitales, mientras que 2 declaran no tener recursos digitales y 10 no proporcionan información al respecto. Entre quienes tienen criterios, 10 aceptan publicaciones en línea y 8 aplican los mismos criterios que utilizan para las publicaciones impresas.

Los formatos aceptados incluyen PDF (10), formatos en línea que permiten preservación (15), libros electrónicos (3), publicaciones seriadas electrónicas (3), tesis (6), publicaciones gubernamentales (6) y sitios web (3). Los criterios de contenido incluyen significación cultural o científica (13), interés nacional (9) y selección de recursos (2).

Estos datos sugieren que la inclusión de recursos digitales en las bibliografías nacionales es incipiente, y que los criterios varían considerablemente entre países.

**Estructuras cooperativas y fuentes de metadatos**

El NBR revela que las estructuras cooperativas que apoyan la producción de la bibliografía nacional son diversas. Los editores, distribuidores e impresores son el socio más común (14 de 27 bibliografías que reportan estructuras cooperativas), seguidos por las agencias nacionales del ISBN (8), las bibliotecas de depósito legal (7) y las agencias nacionales del ISSN (5).

En cuanto a las fuentes de metadatos bibliográficos, 26 de 48 bibliografías no utilizan fuentes distintas de la propia agencia bibliográfica nacional. Las fuentes complementarias incluyen el CIP (*Cataloging in Publication*, se refiere a la catalogación impresa en la página de legales de la pubicación) reutilizado (7), el catálogo colectivo nacional (7), otras bibliotecas (9), fuentes comerciales (5) y procesos automatizados (2).

Estos datos indican que la producción de la bibliografía nacional depende en gran medida de la agencia bibliográfica nacional, y que las fuentes externas, cuando se utilizan, son predominantemente comerciales o de otras bibliotecas.

**Relación con el depósito legal y el CIP (*Cataloging in Publication*)**

El NBR también examina la relación entre la bibliografía nacional y el depósito legal. Los datos muestran que, en la mayoría de los casos, los materiales de depósito legal constituyen la bibliografía nacional (14 de 48), mientras que otros países incluyen materiales no depositados en secciones relacionadas (7) o realizan recolección web del dominio nacional (4).

En cuanto al programa de Catalogación en Publicación (CIP), los datos revelan una gran diversidad: algunos países no tienen programa nacional de CIP (12), otros tienen CIP creado por la agencia bibliográfica nacional (24) o por otra agencia (10), y en algunos casos el CIP es separado de la bibliografía nacional (12).

Estos datos subrayan la importancia del depósito legal como base de la bibliografía nacional, y la necesidad de que las normativas contemplen los recursos digitales para que la bibliografía nacional pueda cumplir su función en el entorno digital.

**El estándar URN:NBN y su implementación en bibliotecas nacionales**

El Uniform Resource Name: National Bibliography Number (URN:NBN) es un espacio de nombres dentro del sistema URN (Uniform Resource Name), definido en el RFC 3188 (2001) y actualizado en el RFC 8458 (2018). Su propósito es identificar recursos que no están cubiertos por sistemas de identificadores estándar como el ISBN.

**Estructura y funcionamiento**

Un URN:NBN tiene el formato urn:nbn:\<código de país\>-\<NBN asignado\>. El prefijo del código de país ISO 3166-1 garantiza la unicidad global del identificador. Cada biblioteca nacional administra su propio sub-espacio de nombres dentro de este esquema.

El URN:NBN ofrece ventajas significativas para una biblioteca nacional. La persistencia institucional: a diferencia del ISBN, el URN:NBN es administrado por la propia biblioteca nacional. La resolución en línea: el URN:NBN está diseñado para resolver a una URL. La cobertura amplia: el RFC 8458 señala que el NBN puede usarse para recursos para los cuales los identificadores estándar como el ISBN no son aplicables. La gratuidad: el espacio de nombres NBN está disponible de forma gratuita para las bibliotecas nacionales. El RFC 8458 establece que el espacio de nombres NBN está disponible de forma gratuita para las bibliotecas nacionales, y que estas pueden permitir que otras organizaciones asignen URN:NBN y utilicen los servicios de resolución establecidos por la biblioteca de forma gratuita o mediante una tarifa.

**Implementación en Europa**

Como vimos en el capítulo anterior el URN:NBN ha sido implementado por bibliotecas nacionales de trece países europeos: Austria, Croacia, Chequia, Finlandia, Alemania, Hungría, Italia, Letonia, Países Bajos, Noruega, Eslovenia, Suecia y Suiza. Un informe reciente señala que trece países europeos han emitido URNs para colecciones digitales del patrimonio cultural utilizando el espacio de nombres NBN.

La Biblioteca Nacional de Finlandia ha proporcionado un servicio nacional de resolución URN en [urn.fi](https://urn.fi/) desde 2007\. La facilidad de implementación y la gratuidad de los URNs ha llevado a la adopción de direcciones persistentes basadas en URN en todos los repositorios institucionales finlandeses. Los identificadores URN:NBN están actualmente en uso activo en 13 países europeos, con la biblioteca nacional generalmente proporcionando servicios y coordinación.

La Biblioteca Nacional de Alemania administra y asigna URNs del espacio de nombres urn:nbn:de y ofrece un servicio de resolución URN para Alemania y Suiza. El resolver en [nbn-resolving.org](https://nbn-resolving.org/) proporciona una API simple para resolver URNs o mostrar información sobre una URN.

La Biblioteca Nacional de Noruega utiliza URN:NBN para sus libros digitalizados, con un resolver disponible en urn.nb.no. La Biblioteca Nacional de Croacia utiliza [urn.nsk.hr](https://urn.nsk.hr/) para sus identificadores.

Estos ejemplos demuestran que el URN:NBN es un sistema probado y maduro, con más de dos décadas de experiencia en bibliotecas nacionales europeas.

**El proyecto PersID y la cooperación internacional**

El proyecto PersID (2009-2011), financiado por Knowledge Exchange, tuvo como objetivo construir una infraestructura de identificadores persistentes que incluyera un servidor central, un metaresolver, que conectara los servidores de resolución locales de los países participantes. El proyecto no se consolidó como infraestructura permanente y sentó las bases para la cooperación posterior.

La Conferencia de Bibliotecarios Nacionales Europeos (CENL) ha respaldado el NBN como base de la implementación de URN en las bibliotecas nacionales. El National Libraries Resolver Discovery Service (GRDS) tiene como objetivo proporcionar un servicio de descubrimiento de resolvers que permita resolver URNs expresados como hipervínculos.

**CZIDLO: una solución de código abierto para la asignación y resolución de URN:NBN**

La implementación de un sistema URN:NBN requiere un software de resolución. *CZIDLO* (CZech IDentification and LOcalization tool) es un sistema desarrollado por la Biblioteca Nacional de la República Checa para asignar, gestionar y resolver identificadores URN:NBN.

**Características del sistema**

*CZIDLO* fue desarrollado entre 2011 y 2012 por la Biblioteca Nacional de la República Checa, con financiamiento del Ministerio de Cultura. El software está licenciado bajo la licencia GNU GPL v3, lo que significa que es de código abierto y puede ser utilizado, modificado y distribuido libremente.

La arquitectura de *CZIDLO* incluye una API backend central, un proveedor OAI-PMH opcional, un backend administrativo separado y una aplicación frontend. Utiliza *PostgreSQL* como base de datos principal y *Elasticsearch* para búsqueda y estadísticas. Está construido sobre tecnologías de código abierto (*Java*, *Spring*, *GWT*) y estándares reconocidos (XML, XSD, XSLT, HTTP, REST).

Las funcionalidades de *CZIDLO* incluyen la asignación de identificadores URN:NBN de forma automatizada a través de API o manualmente a través de una interfaz web, la gestión de identificadores y metadatos, la inserción y actualización de URLs, el servicio de resolución que redirige el navegador desde el URN:NBN a la URL actual del documento, la gestión de cuentas de usuario y permisos, la búsqueda de registros y una interfaz OAI-PMH para la recolección masiva de registros.

**Adopción y madurez**

*CZIDLO* ha estado en producción durante más de una década en la República Checa. Según datos de 2020, el sistema tenía 64 registradores y 325.173 registros activos. El sistema ha sido actualizado a la versión 4.6, con una interfaz gráfica de usuario renovada que permite un trabajo más fácil con la aplicación y proporciona más funciones.

La adopción de *CZIDLO* por parte de la Biblioteca Nacional de Argentina ofrecería varias ventajas: costo reducido, al ser software de código abierto que no requiere el pago de licencias; madurez y confiabilidad, por sus más de diez años en producción; flexibilidad, ya que el código puede ser adaptado a las necesidades específicas de la Biblioteca Nacional; soberanía tecnológica, porque la Biblioteca Nacional tendría control completo sobre su infraestructura de identificación; y comunidad de práctica, con otras bibliotecas nacionales que utilizan URN:NBN.

**Conclusiones**

La Bibliografía Nacional Argentina enfrenta una deuda histórica con la producción editorial digital. La normativa de depósito legal no contempla las publicaciones electrónicas, y el ISBN, administrado por una entidad privada, no garantiza la completitud ni la persistencia que una bibliografía nacional requiere. La Ley 25.847, que modifica la Ley 11.723, sustituye el artículo 20 sobre derechos de colaboradores en obras cinematográficas, sin abordar el depósito legal digital.

Este capítulo ha argumentado que la solución requiere que la Biblioteca Nacional desarrolle su propio sistema de identificación persistente basado en el estándar URN:NBN. Las bibliotecas nacionales de trece países europeos ya han implementado este sistema, y su experiencia demuestra que es posible construir infraestructuras de identificación soberanas, interoperables y sostenibles sin depender de actores comerciales externos.

*CZIDLO*, el software de código abierto desarrollado por la Biblioteca Nacional de la República Checa, ofrece una solución técnica probada y adaptable a las necesidades de la Biblioteca Nacional. Su adopción permitiría a la Biblioteca Nacional asignar identificadores persistentes a las publicaciones digitales argentinas, garantizando su localización, citación y preservación a largo plazo.

La implementación de un sistema URN:NBN con *CZIDLO* en la Biblioteca Nacional presenta desafíos: resistencia institucional, limitaciones normativas, capacidad técnica y sostenibilidad financiera. Estos desafíos son superables con voluntad política, coordinación interinstitucional y un compromiso con la preservación del patrimonio intelectual argentino.

La persistencia se sostiene en la comunidad que la reconoce y en la institución que la mantiene. La Biblioteca Nacional tiene la oportunidad de construir esa comunidad en torno a una infraestructura de identificación que afirme el principio de que el conocimiento producido en Argentina merece ser identificado, preservado y accesible para el mundo.

## **LIMITACIONES Y DESAFÍOS DE LOS PIDs**

Los identificadores persistentes prometen algo que, en la práctica, resulta extraordinariamente difícil de cumplir: permanencia. Un identificador que persiste es aquel que sigue funcionando décadas después de haber sido asignado, a pesar de los cambios tecnológicos, institucionales y políticos que inevitablemente ocurren en ese lapso. La experiencia de los últimos treinta años muestra que esta promesa se rompe con frecuencia.

Los desafíos que enfrentan los PID no son meramente técnicos. Son, como se ha visto a lo largo de este libro, institucionales, financieros y políticos. Un identificador puede ser técnicamente impecable y, sin embargo, fallar porque la organización que lo administra cierra, porque las tarifas se vuelven prohibitivas, porque una sanción internacional bloquea el acceso o porque la comunidad que debería usarlo no lo adopta.

Este capítulo examina las principales limitaciones de los sistemas actuales de identificación persistente. No pretende ofrecer un catálogo exhaustivo de problemas, sino identificar las tensiones estructurales que recorren el ecosistema de PID y que, en última instancia, determinan su eficacia y su equidad.

**Sostenibilidad y costes operativos**

La sostenibilidad de los PID es, quizás, el desafío más fundamental. Un identificador persistente requiere una infraestructura para mantenerlo: servidores que resuelvan las peticiones, bases de datos que almacenen los metadatos, personal que actualice los registros, políticas que garanticen la continuidad del servicio. Todo ello tiene un coste, y ese coste debe cubrirse de alguna manera.

Los modelos de financiación de los PID son diversos, y todos presentan vulnerabilidades. El DOI, el sistema más extendido, se financia mediante tarifas que cobra a los registrantes (editores, repositorios, instituciones) que pagan por cada identificador asignado (Crossref, 2025). Este modelo, aunque financieramente viable para los grandes actores del Norte Global, es excluyente para las instituciones con recursos limitados. Como se señaló en el capítulo anterior (capítulo 3), solo el 20% de los objetos depositados en repositorios latinoamericanos tienen DOI (Matas, 2024), no por falta de calidad científica, sino por incapacidad de asumir los costes.

El Handle System, subyacente al DOI, tiene una estructura de gobernanza más compleja. La DONA Foundation administra el Registro Global de Handle y asigna prefijos a las autoridades locales, que a su vez gestionan sus propios espacios de nombres (DONA, 2025). Este modelo permite cierta descentralización, y sigue dependiendo de una infraestructura central que requiere financiación continua.

Los ARK, por su parte, ofrecen un modelo alternativo: la resolución puede implementarse directamente en el servidor web de la institución, sin pagar tarifas a un tercero (Kunze, 2003). Esta autonomía técnica no elimina los costes operativos: la institución debe mantener sus propios servidores, garantizar su disponibilidad y actualizar los registros cuando sea necesario.

La sostenibilidad de los PID no es, por tanto, un problema que pueda resolverse con una elección técnica. Es un problema de modelo de negocio y de política pública. Los PID que funcionan como servicios públicos, como el sistema URN:NBN de la Biblioteca Nacional de Finlandia, analizado en el capítulo anterior (capítulo 4), dependen de la voluntad política de los gobiernos para asignar recursos a su mantenimiento (National Library of Finland, 2025). Los PID que funcionan como servicios comerciales dependen de la rentabilidad del mercado. Ambos modelos son vulnerables, pero de maneras distintas.

**Interoperabilidad y fragmentación**

El principal desafío es la interoperabilidad. Para que los PID cumplan su promesa de conectar el conocimiento entre dominios, los distintos sistemas deben poder comunicarse entre sí. Un artículo identificado por un DOI debe poder vincularse con su autor (ORCID), con la institución que lo financió (ROR), con los datos que lo sustentan (DOI de DataCite), con las muestras analizadas (IGSN) y con el proyecto que lo hizo posible (RAiD). Esta integración, conocida como el PID Graph (Cousijn et al., 2021), es la aspiración de una red de conocimiento verdaderamente interconectada.

La realidad está lejos del ideal. No todos los sistemas comparten los mismos estándares de metadatos. No todos los sistemas son abiertos. No todos los sistemas proporcionan API accesibles. La integración entre ORCID, ROR y CrossRef está relativamente avanzada gracias a la colaboración entre estas organizaciones, y la integración con otros sistemas, como IGSN, RAiD o PIDINST, es mucho más limitada (Hugo et al., 2025).

La fragmentación tiene consecuencias prácticas. Un investigador que quiera rastrear todos los productos de un proyecto (artículos, datos, software, muestras, informes) puede encontrarse con que cada uno de esos productos está identificado por un sistema diferente, con metadatos incompatibles y sin una forma sencilla de vincularlos. El resultado es una pérdida de trazabilidad que socava uno de los objetivos fundamentales de los PID: permitir que el conocimiento sea rastreable y reutilizable (Cousijn et al., 2021).

**Reproducibilidad de los PID**

Un aspecto central de la fragmentación en el panorama de interoperabilidad de los PID es la reproducibilidad del propio identificador[^15]. Este problema tiene dos dimensiones: la reproducibilidad técnica de un PID y el contrato social que subyace a la posibilidad de reproducir el proceso de formulación de un identificador dado. El conflicto entre identificadores abiertamente reproducibles y formulados de manera propietaria conduce al aspecto más amplio de la filosofía de formulación de PID: la centralización. La pregunta principal podría formularse así: ¿debería el resolutor reproducir el PID dado para unos datos dados, o debería ceder la resolución al operador del PID como parte del contrato social?

La historia de los PID descrita en los capítulos anteriores muestra que su evolución incluye implícitamente la convergencia entre los métodos de identificación y sus estándares, y la infiltración de modelos de verificación de datos dentro de la comunidad de tecnologías de la información. Desde sus orígenes, los PID surgieron de las bases de datos relacionales, donde la resolución era un contrato social definido por la buena voluntad del operador principal. En este modelo, el operador principal es el único responsable tanto de la integridad de los datos como de la desambiguación de cualquier operación de búsqueda definida sobre el conjunto de PID que estandariza. Esto define un paradigma donde ni un resolutor ni un usuario final pueden entender ni evaluar la integridad de los datos en ningún aspecto. El paradigma funciona bien cuando la distribución de datos es parte de una institución social, por ejemplo la comunidad científica oficial, que no está dispuesta a participar en operaciones de manipulación de datos debido a la existencia de un factor de reputación. Los proyectos de PID basados en comités, como Handle, permiten observar cómo funciona este modelo.

Los estándares definidos por la industria por encima de los contratos sociales crearon el entorno donde cualquier usuario cede por completo la verificación básica inicial de un PID dado al proveedor. El análisis de los datos disponibles sobre cómo se creó el DOI permite reconocer con facilidad que este entorno se creó para imponer esta dependencia. El modelo funciona para las estructuras de instituciones de investigación basadas en oligopolios, donde la resolución de un PID dado define un acto de concesión de acceso. Este tipo de estructura mantiene una contradicción fundamental con las sociedades basadas en la reputación[^16], como la ciencia con su principio de verificación independiente. De aquí se define el otro lado del problema de reproducibilidad. La naturaleza de los identificadores persistentes incluye filosóficamente la reproducibilidad como parte de la resolución, lo que permite a un usuario controlar la validez de un PID dado mediante la reproducibilidad.

Esta dimensión del problema de la reproducibilidad conduce a un conjunto amplio de preguntas. La mayoría abordan el aspecto de la soberanía, empezando por los datos o metadatos sobre los que debería reproducirse y verificarse el PID durante la resolución. Esto distribuye la responsabilidad desde el propietario principal hacia los usuarios. Una consecuencia principal es la necesidad de que el propietario principal acepte voluntariamente compartir esa responsabilidad. Esto produce el problema de la "inflación de responsabilidad", que se describe más adelante, cuando la soberanía se considera como gestión de derechos.

**Enlaces rotos y mantenimiento de las resoluciones**

Los PID están diseñados para resolver el problema de los enlaces rotos, y no son inmunes a él. Un identificador persistente puede dejar de resolver por múltiples razones: el servidor que aloja el resolutor puede caer, la organización que administra el identificador puede cerrar, los metadatos pueden actualizarse mal, las URL subyacentes pueden cambiar sin que se actualice el registro.

La experiencia de Joe Touch, documentada en los archivos del IETF, es ilustrativa: en su trabajo de actualización de su lista de publicaciones, Touch "terminó eliminando todos los DOI que pudo" porque eran "menos fiables que las propias URL" (Touch, lista de correo del IETF, 2000). Esta experiencia, compartida por otros investigadores, revela una paradoja: el sistema diseñado para garantizar la persistencia puede ser, en la práctica, menos fiable que una URL bien mantenida.

El problema radica en que la persistencia del DOI no es automática; depende de que el editor actualice manualmente el registro cuando cambia la ubicación del recurso (Klein & Balakireva, 2020). Si el editor no lo hace, por descuido, por falta de recursos o porque el recurso ha desaparecido, el DOI se convierte en un enlace roto, como cualquier otra URL. La diferencia es que el DOI, al haberse vendido como una solución definitiva, genera una expectativa de persistencia que no siempre se cumple.

El mantenimiento de los registros de resolución es, por tanto, un desafío operativo constante. Las instituciones que asignan PID deben dedicar recursos a actualizar los registros cuando los recursos cambian de ubicación. Deben garantizar que los metadatos sean precisos y completos. Deben asegurar que los servidores de resolución estén disponibles. Todo ello requiere trabajo humano y financiación continua, que no siempre están garantizados.

**Problemas de adopción y uso**

El DOI ha logrado una adopción masiva en el ámbito académico gracias al respaldo de las grandes editoriales. Crossref, fundado en 2000, ha sido el principal vehículo de esta expansión. Hoy hay más de 300 millones de DOI registrados (Crossref, 2025), y la mayoría de las revistas científicas los utilizan como estándar de citación. Esta adopción no es uniforme.

En las humanidades y las ciencias sociales, la adopción del DOI es menor que en las ciencias naturales (Cousijn et al., 2021). Las prácticas de citación son diferentes, los sistemas de publicación están menos centralizados y la cultura de los datos abiertos está menos arraigada. Como resultado, muchos recursos valiosos, como monografías, informes técnicos y fuentes primarias, no reciben identificadores persistentes y quedan fuera del principal circuito de visibilidad.

En el Sur Global, la adopción de PID es aún más limitada. La UNESCO estima que solo el 12% de las instituciones africanas utilizan PID, frente al 89% en Europa (UNESCO, 2022). Esta brecha no refleja una falta de necesidad, sino una falta de recursos e infraestructura. Las instituciones africanas enfrentan "altos costes y falta de infraestructura para asignar y gestionar identificadores persistentes" (UNESCO, 2022, p. 15). La dependencia de sistemas centralizados y basados en tarifas "impone tarifas recurrentes y control externo sobre infraestructura crítica de investigación" (UNESCO, 2022, p. 18).

La adopción de PID no es, por tanto, un proceso automático. Requiere políticas activas de promoción, formación, financiación y, sobre todo, el desarrollo de infraestructuras locales que respondan a las necesidades específicas de cada región y disciplina. La Hoja de Ruta de Bangalore sobre Acceso Abierto Diamante (2024), mencionada en el capítulo sobre el futuro (capítulo 7), aborda precisamente esta necesidad: propone la creación de Centros de Capacidad regionales como mecanismos de colaboración para servicios compartidos, intercambio de conocimientos y asistencia técnica, lo que permite a las comunidades científicas del Sur Global cumplir con los estándares de interoperabilidad sin quedar excluidas.

**Obsolescencia tecnológica y adaptación**

Los sistemas de PID, como cualquier infraestructura tecnológica, están sujetos a la obsolescencia. El DOI, por ejemplo, se basa en el Handle System, que a su vez depende de una infraestructura técnica desarrollada en la década de 1990 (Lannom et al., 2003). El Handle System ha demostrado una estabilidad notable, y no es inmune a la obsolescencia. La migración a nuevas versiones de protocolos, la integración con tecnologías emergentes como la web semántica o blockchain, y la adaptación a nuevos casos de uso, como la identificación de modelos de IA, requieren inversiones significativas en desarrollo.

La obsolescencia también tiene una dimensión semántica. Los metadatos asociados a los PID deben actualizarse para reflejar nuevos conceptos, nuevas categorías y nuevas prácticas. El esquema de metadatos de DataCite, por ejemplo, se ha revisado múltiples veces desde su creación para incorporar nuevos tipos de recursos, nuevas relaciones entre objetos y nuevos requisitos de citación (DataCite, 2025).

El desafío de la obsolescencia se intensifica en el contexto de la preservación a largo plazo. Un identificador que funciona hoy puede dejar de funcionar en cincuenta años si la infraestructura técnica que lo sostiene ha cambiado radicalmente. La migración de sistemas de resolución, la preservación de metadatos y la adaptación a nuevos estándares son tareas que requieren planificación y recursos, no siempre garantizados en los modelos actuales de gestión de PID.

**El caso del SICI: una lección de obsolescencia**

Un ejemplo ilustrativo de cómo la obsolescencia puede afectar a un sistema de identificación ampliamente adoptado es el SICI (Serial Item and Contribution Identifier). El SICI fue diseñado por el Serials Industry Systems Advisory Committee (SISAC) en la década de 1980 para proporcionar un identificador único a artículos individuales dentro de publicaciones seriadas (SISAC, 1988). Su formato, por ejemplo 0363-0277(1995)120:3\<15:AAOOTW\>2.0.TX;2, permitía identificar no solo el artículo, sino también su ubicación dentro del número y el medio de publicación.

La adopción del SICI por parte de los editores fue notable: en 1995, más de 2.000 publicaciones ya utilizaban este sistema (SISAC, 1995). En 2000, el DOI comenzó a ganar terreno, respaldado por las grandes editoriales comerciales (International DOI Foundation, 2000). Para 2010, el DOI había desplazado por completo al SICI como estándar para la identificación de artículos (Coyle, 2006).

¿Qué ocurrió? El SICI era técnicamente funcional, y el consorcio editorial que desarrolló el DOI logró imponerlo como estándar de facto gracias a su mayor integración con los sistemas de gestión de derechos digitales y al respaldo de los principales actores del mercado (Okune & Chan, 2023). El SICI, aunque técnicamente superior en algunos aspectos, no contó con el mismo poder de mercado ni la misma capacidad de cabildeo.

Este caso ilustra un patrón recurrente: un identificador puede ser técnicamente sólido y ampliamente adoptado, y aun así ser desplazado por otro sistema que ofrezca mejores condiciones de integración, mayor respaldo institucional o simplemente más poder de mercado. La obsolescencia del SICI no fue el resultado de un fallo técnico, sino de una dinámica de mercado en la que el DOI, respaldado por las grandes editoriales, prevaleció (Coyle, 2006).

Esta dinámica plantea una pregunta incómoda: ¿qué garantiza que el DOI no sufra el mismo destino en veinte o treinta años? ¿Qué ocurrirá si un nuevo sistema de identificación, quizás basado en blockchain o en tecnologías descentralizadas, logra desplazar al DOI? La historia del SICI sugiere que la persistencia de los PID no está garantizada, incluso cuando son masivamente adoptados.

**Brecha tecnológica y desigualdad global**

La brecha en la adopción de PID no es un fenómeno aislado; es una manifestación de la brecha digital más amplia que recorre el mundo. Las instituciones del Sur Global enfrentan barreras estructurales para acceder y mantener infraestructuras de PID: falta de conectividad, limitaciones de hardware y software, escasez de personal formado y recursos financieros insuficientes.

Los datos de la UNESCO son elocuentes: solo el 12% de las instituciones africanas utilizan PID, frente al 89% en Europa (UNESCO, 2022). Esta diferencia es el resultado de décadas de inversión desigual en infraestructura digital y de la concentración de recursos de investigación en el Norte Global.

La iniciativa Africa PID Alliance busca abordar esta brecha financiando infraestructuras locales con apoyo de la Unión Europea (Africa PID Alliance, 2025). Su objetivo es "empoderar a las instituciones africanas para que tomen el control de sus datos, asegurando el control local, fomentando la colaboración global y amplificando la voz de África en el panorama investigador global" (Africa PID Alliance, 2025). Este tipo de iniciativas, aunque prometedoras, enfrentan desafíos significativos: sostenibilidad a largo plazo, coordinación entre múltiples actores y la necesidad de construir capacidades locales más allá de la mera provisión de tecnología.

La Hoja de Ruta de Bangalore (2024), mencionada anteriormente, ofrece un marco complementario: propone que los Centros de Capacidad regionales proporcionen "apoyo contextualizado a revistas y plataformas, permitiéndoles cumplir con los estándares de interoperabilidad y calidad sin exclusión" (Bengaluru Roadmap, 2024). Este enfoque reconoce que la brecha no se resolverá mediante la imposición de estándares uniformes, sino mediante el desarrollo de capacidades locales que permitan a cada comunidad participar en igualdad de condiciones.

**Seguridad y vulnerabilidad de la infraestructura**

La infraestructura de PID no es inmune a los ciberataques. En 2021, un ataque al Handle System provocó la caída temporal de 1,2 millones de identificadores (DONA, 2021). Los registros de resolución fueron inaccesibles durante horas, lo que impidió a los usuarios localizar los recursos identificados por esos handles.

Este incidente fue un recordatorio de que los PID, como cualquier infraestructura digital, son vulnerables. Un ataque a un resolutor central puede dejar inaccesibles millones de identificadores. Un fallo en el sistema de autenticación puede permitir que actores maliciosos modifiquen registros y redirijan identificadores a sitios maliciosos. Un desastre natural puede dañar los servidores que alojan los registros.

La respuesta a estos riesgos ha sido la adopción de sistemas redundantes y distribuidos. ARK+, por ejemplo, es una implementación del estándar ARK que incorpora mecanismos de redundancia para garantizar la disponibilidad de los identificadores incluso si algunos nodos de resolución fallan (ARK Alliance, 2025). Este enfoque no es universal. Muchos sistemas de PID siguen dependiendo de resolutores centrales que representan puntos únicos de fallo.

La seguridad de los PID es también una cuestión de confianza. Si los investigadores no confían en que un identificador seguirá resolviendo en el futuro, o temen que pueda ser manipulado, la adopción será limitada. La transparencia en la gobernanza de los sistemas de PID, la publicación de políticas de seguridad y la auditoría independiente de los sistemas son medidas necesarias para construir y mantener esa confianza.

**Datos "sensibles" y el fenómeno de la inflación de responsabilidad**

Al trabajar con cualquier tipo de datos científicos y, especialmente, corporativos, uno puede encontrarse con las restricciones declaradas para los conjuntos dedicados de los llamados "datos sensibles". Este término podría usarse para nombrar casi todos los tipos de datos cerrados, protegidos oficial u oficiosamente por una política corporativa, una declaración de confidencialidad, una restricción gubernamental, etc. El fenómeno que se describe aquí y más abajo puede aparecer sobre cualquier tipo de datos de este tipo ocultos a los usuarios ordinarios. Aunque la literatura observable no contiene un término exacto para este fenómeno, aquí y en adelante podría denominarse "inflación de responsabilidad". El ejemplo más claro para explorar este fenómeno es una situación en la que algunos datos están cerrados y protegidos por una política aplicada oficialmente, y los metadatos correspondientes siguen siendo localizables y observables por todos. La lista completa de ejemplos más complicados se puede encontrar en el RDA Case Statement over the Trusted Research Environments for Sensitive or Confidential Data. El fenómeno aparece cuando el contrato social que exige ocultar los datos mismos a la sociedad comienza a involucrar también el hecho de la existencia de esos datos. Aquí, la recursión potencial del pensamiento abre la caja de Pandora filosófica, ya que las categorías y definiciones de los datos "sensibles" tienden a expandirse una vez establecidas. Así, la existencia de datos declarados sensibles arrastra también bajo el paraguas de la categorización de "sensibilidad" a todos los datos y metadatos vinculados o derivados. Esta situación podría describirse de manera metafórica con la famosa retórica provocadora "Pregunta para quienes vivieron cerca de Auschwitz":

*Como usted dijo que no estaba mirando el humo del crematorio de Auschwitz, ¿entonces no sabía la dirección hacia la que no debía mirar?*

Cualquiera que haya trabajado alguna vez con algún tipo de datos "sensibles" está familiarizado con este fenómeno, y se pregunta: "¿Acaso el conocimiento de que los datos dados están declarados sensibles, o incluso podrían ser declarados sensibles, lleva a la persona dada a asumir la responsabilidad de mantener ese conocimiento sin divulgar?". En presencia de la redeclaración de sensibilidad en los canales de gobernanza por doquier, el mundo se enfrenta a una situación en la que los metadatos que mencionan el estatus de sensibilidad de los datos dados serán considerados sensibles junto con ellos, sin ninguna declaración explícita. Realizar cualquier operación sobre estos metadatos, vinculados con los datos declarados sensibles, se considerará implícitamente como un acto de asumir responsabilidad legal por trabajar bajo el mismo estatus de gobernanza. La práctica ha demostrado que las declaraciones legales abiertas no protegen, al menos, a los investigadores de casos como este, porque las autoridades pueden preferir ocultar implícitamente también las reglas que aplican bajo un estatus de sensibilidad. En tal caso, la inflación de responsabilidad conduce a una situación en la que las reglas y regulaciones se cambiarían en el lugar sin un aviso para todos los que permanecen fuera del perímetro por cualquier razón. Potencialmente marca a todos los que saben que algunos datos existen como violadores por defecto.

En términos de PID, el fenómeno descrito conduce al efecto de la patata caliente: el PID vinculado a los metadatos que describen datos "sensibles" podría ser explícitamente aceptable en una jurisdicción y cero tolerado en otra al mismo tiempo. Este efecto aumenta significativamente la desigualdad y la fragmentación del panorama de PID en el mundo, y lo hace de la manera más malévola: creando clústeres privilegiados. El efecto inverso también es posible: por ejemplo, condujo en 2024-2025 al cierre administrativo de casi todas las pasarelas IPFS patrocinadas por la comunidad debido a "la ausencia de prevención activa de la distribución de contenido malicioso" sobre ContentID, el PID interno especializado de ese sistema. Las autoridades prefirieron inflar la responsabilidad por el contenido a los operadores de pasarelas, supuestamente desacreditando y marcando toda la tecnología y su ecosistema como malicioso. Este caso destaca que los proyectos ubicados bajo el paraguas de las reglas aplicadas por las autoridades estatales pueden mantener una tecnología como un privilegio para sí mismos, lo que reduce significativamente la cantidad de beneficios sociales que se obtendrían utilizándola de manera justa.

**Consideraciones finales del capítulo**

El modelo comercial del DOI ha asegurado su sostenibilidad financiera y su amplia adopción, y ha agravado la brecha digital al excluir a las instituciones incapaces de pagar sus tarifas. El modelo abierto de los ARK ha permitido una adopción más equitativa, y ha dificultado la interoperabilidad y la estandarización. No hay una solución perfecta, y cada elección implica compensaciones.

Lo que estos desafíos revelan en última instancia es que el problema de la identificación persistente no es un problema técnico. Es un problema de gobernanza. La persistencia no se logra mediante un código o un protocolo, sino mediante instituciones que garanticen la continuidad del servicio, comunidades que confíen en el sistema, políticas que aseguren la equidad y recursos que sostengan la infraestructura.

Esta conclusión devuelve a la tesis central que recorre este libro: la persistencia es un atributo social. Los PID más sofisticados no serán persistentes si carecen de una comunidad que los sostenga, una gobernanza que los garantice y una financiación que los mantenga. Como se verá en el próximo capítulo, los metaresolutores ofrecen una forma de abordar la fragmentación, y no resuelven los problemas estructurales de gobernanza y equidad. El futuro de los PID dependerá menos de la innovación tecnológica que de la capacidad de construir instituciones más justas y sostenibles.

Los PID son, en este sentido, un espejo de las sociedades que los crean y los usan. Reflejan sus desigualdades, sus prioridades y sus valores. Si queremos construir un sistema de identificación persistente que sea verdaderamente global y equitativo, debemos abordar los desafíos técnicos, y también los políticos, económicos y sociales que subyacen a ellos.

## ***METARESOLVEDORES***

El ecosistema de los identificadores persistentes es, como se ha visto a lo largo de este libro, extraordinariamente diverso. DOI, Handle, ARK, URN, ORCID, ROR, IGSN, RAiD: la lista de esquemas y sistemas es larga y crece cada año. Cada uno de estos sistemas tiene su propia lógica de resolución, sus propios protocolos y sus propias infraestructuras. Para un usuario humano, recordar qué resolutor corresponde a cada tipo de identificador ya es un desafío. Para un sistema automatizado que procesa miles de identificadores de distintos tipos, la tarea se vuelve rápidamente inmanejable.

Los metaresolvedores son la respuesta a este problema. Son servicios que, a partir de un identificador de cualquier tipo, reconocen su origen, determinan qué sistema debe resolverlo y redirigen la petición al resolutor adecuado. Actúan, en esencia, como un conmutador inteligente que conecta al usuario, humano o máquina, con la infraestructura de resolución apropiada.

Este capítulo explora qué son los metaresolvedores, cómo funcionan, qué problemas resuelven y cuáles son sus limitaciones. Examina, en particular, el caso del PID Meta Resolver (PIDMR) desarrollado en el contexto de la European Open Science Cloud (EOSC), que representa el esfuerzo más ambicioso hasta la fecha por construir una infraestructura unificada de resolución de identificadores. El capítulo sostiene que los metaresolvedores ofrecen una solución parcial a la fragmentación del ecosistema y no abordan los problemas estructurales de gobernanza y equidad que permean los PID.

**Qué es un metaresolutor**

Un metaresolutor es, en su definición más simple, un servidor web que puede reconocer información suficiente en una URL entrante para redirigirla adecuadamente a los resolutores específicos de cada colección, según la autoridad de asignación especificada por la URL entrante (Juty et al., 2020). Los metaresolvedores proporcionan resolución para una sintaxis de identificador común, protegen a los usuarios de los detalles y cambios en los métodos de acceso de los resolutores individuales, y facilitan la asociación de citas compactas con enlaces HTTP accionables.

En términos más concretos: un metaresolutor recibe un identificador, por ejemplo un DOI, un ARK o un URN, y lo redirige al resolutor correspondiente sin que el usuario tenga que especificar qué tipo de identificador es ni dónde debe resolverse. Si el identificador es un DOI, el metaresolutor sabe que debe enviar la petición a doi.org; si es un ARK, sabe que debe enviarla al resolutor ARK correspondiente; si es un URN:NBN, sabe que debe enviarla al resolutor de la biblioteca nacional que lo asignó.

Esta capacidad de enrutamiento inteligente es posible porque los metaresolvedores mantienen registros de qué autoridades de asignación corresponden a cada tipo de identificador y sistema de resolución. Cuando reciben un identificador, lo analizan, identifican su prefijo o estructura y determinan el resolutor apropiado.

La definición académica de un metaresolutor, formulada en el contexto de la biomedicina, lo describe como «un servidor web que puede reconocer información suficiente en una URL entrante para redirigirla adecuadamente a los resolutores específicos de cada colección, según la autoridad de asignación especificada por la URL entrante» (Juty et al., 2020, p. 34). Esta definición, aunque formulada para un dominio específico, captura la esencia del concepto.

**El EOSC PID Meta Resolver (PIDMR)**

El PID Meta Resolver (PIDMR) es un servicio desarrollado en el contexto de la European Open Science Cloud (EOSC), una iniciativa de la Comisión Europea para construir una infraestructura abierta y federada para la ciencia europea (European Commission, 2020). El PIDMR forma parte del proyecto FAIRCORE4EOSC, que busca desarrollar servicios y herramientas para realizar la visión de EOSC.

El PIDMR se describe como «un resolutor generalizado para mapear elementos a registros» (Bingert et al., 2024, p. 281). Su función es recibir un identificador persistente en forma de cadena y evaluar a qué sistema o proveedor corresponde. El servicio resuelve el identificador, valida el proveedor de PID para un identificador dado e integra información adicional de los proveedores (Bingert et al., 2024).

El PIDMR está diseñado para ser extensible: permite que nuevos proveedores de servicios de PID registren sus servicios, lo que garantiza que el sistema pueda adaptarse a la evolución del ecosistema (Bingert et al., 2024). Esta extensibilidad es crucial en un entorno donde surgen nuevos esquemas de identificación y las instituciones pueden decidir implementar sus propios sistemas de resolución.

El PIDMR consta de varios componentes: un backend escalable, una API para su uso en procesos automatizados y una interfaz de usuario para la resolución y verificación de PID (Bingert et al., 2024). Esta arquitectura permite que el servicio sea utilizado tanto por humanos, a través de la interfaz web, como por máquinas, a través de la API, lo que facilita su integración en flujos de trabajo automatizados de gestión de datos.

El desarrollo del PIDMR se ha presentado en diversos foros internacionales, como PIDfest en Praga (2024) y la conferencia EUDAT (Bingert et al., 2024). Su objetivo es «mejorar el procesamiento de datos basado en máquinas» y permitir «obtener información de objetos digitales sin un conocimiento profundo de los mecanismos de resolución de los distintos sistemas de PID» (Bingert et al., 2024, p. 283).

El PIDMR es un servicio europeo, diseñado para las necesidades de la infraestructura científica europea (European Commission, 2020). Su gobernanza y sostenibilidad dependen de la financiación de la Comisión Europea y de la participación de los actores del ecosistema EOSC. Esto plantea dudas sobre su aplicabilidad y accesibilidad para regiones fuera de Europa, y sobre su capacidad para integrar sistemas de PID desarrollados en el Sur Global.

**Otros metaresolvedores**

El PIDMR no es el único metaresolutor existente. En el dominio biomédico, Identifiers.org y N2T.net (Name-To-Thing) son dos metaresolvedores ampliamente utilizados que toman cualquier identificador de más de 500 bases de datos y lo redirigen de forma fiable a su fuente original en la web (Juty et al., 2020). Estos servicios se han armonizado y ampliado para proporcionar un soporte robusto a identificadores compactos y persistentes en la citación de datos biomédicos.

El proyecto PersID, financiado por Knowledge Exchange, tenía como objetivo establecer una infraestructura de identificadores persistentes que incluyera un servidor central, un «metaresolutor», que conectara los servidores de resolución locales de los países participantes (Knowledge Exchange, 2015). Este proyecto, anterior al PIDMR, compartía la misma visión de una infraestructura de resolución unificada.

Estos ejemplos demuestran que la idea del metaresolutor no es nueva, y su implementación a gran escala, como la que aspira a ser el EOSC PIDMR, enfrenta desafíos significativos de coordinación, estandarización y sostenibilidad. También revelan un patrón: los metaresolvedores más desarrollados han surgido en el Norte Global, para servir a las necesidades de sus comunidades científicas, mientras que el Sur Global permanece en gran medida ausente de estas infraestructuras.

**Desafíos y limitaciones de los metaresolvedores**

A pesar de su utilidad, los metaresolvedores presentan desafíos que limitan su eficacia. El principal es la fragmentación: no todos los sistemas de PID están registrados en todos los metaresolvedores. Un metaresolutor solo puede resolver aquellos identificadores cuyos sistemas de resolución conoce y con los que puede comunicarse (Juty et al., 2020). Si surge un nuevo esquema de identificación y no se registra en el metaresolutor, los identificadores de ese esquema no podrán resolverse a través de él. Esta dependencia de un registro activo reproduce, a otra escala, el mismo problema que los metaresolvedores pretenden resolver: la necesidad de mantener actualizada una base de conocimiento que, si no se actualiza, queda obsoleta.

Un segundo desafío es la centralización. El PIDMR, como servicio centralizado, introduce un punto único de fallo (Bingert et al., 2024). Si el servidor del PIDMR cae, todos los usuarios que dependen de él para resolver identificadores pierden el acceso. Esta vulnerabilidad es análoga a la señalada para los sistemas de PID centralizados: la persistencia del servicio depende de la continuidad de la infraestructura que lo sostiene. Un metaresolutor centralizado no resuelve el problema del punto único de fallo; simplemente lo traslada a una capa superior.

Un tercer desafío es la gobernanza. ¿Quién decide qué sistemas de PID se incluyen en el metaresolutor? ¿Con qué criterios? ¿Quién garantiza que la información sobre los sistemas de resolución se mantenga actualizada? Estas preguntas, ya complejas para los sistemas de PID individuales, se multiplican en el contexto de un metaresolutor que debe coordinar múltiples sistemas y proveedores (Bingert et al., 2024). En el caso del PIDMR, la gobernanza está vinculada a EOSC y, por tanto, a las prioridades de la política científica europea. Esto puede excluir a sistemas de PID desarrollados en otras regiones o no alineados con los estándares europeos.

Finalmente, los metaresolvedores enfrentan el desafío de la escalabilidad. A medida que crece el número de identificadores y de sistemas de resolución, el metaresolutor debe ser capaz de procesar un volumen creciente de peticiones sin degradar su rendimiento. Esto requiere inversiones en infraestructura que no siempre están garantizadas, especialmente para servicios que dependen de financiación pública sujeta a ciclos políticos.

**metaresolvedores y la tesis central del libro**

La existencia de metaresolvedores, y las limitaciones que enfrentan, refuerzan la tesis central de este libro: la persistencia es un atributo social. Un metaresolutor puede resolver un identificador, y no puede garantizar que el objeto identificado siga existiendo, que sus metadatos sean precisos o que la comunidad que lo usa confíe en el sistema. La resolución es solo una parte del problema; la gobernanza, la sostenibilidad y la equidad son igualmente importantes.

Los metaresolvedores, al depender de que los sistemas de PID subyacentes estén operativos y actualizados, no resuelven los problemas estructurales del ecosistema. No abordan la fragmentación de los sistemas de identificación; la presuponen y la gestionan. No resuelven el problema de la sostenibilidad financiera de los PID; simplemente añaden una capa de infraestructura adicional que también debe ser financiada. No abordan las desigualdades en la adopción de PID; dependen de que existan sistemas de resolución y sean accesibles, lo que en la práctica excluye a las regiones incapaces de mantener sus propios resolutores.

En este sentido, los metaresolvedores son una solución parcial y, en cierta medida, sintomática del problema que intentan resolver. La fragmentación del ecosistema de PID es el resultado de la falta de coordinación, la competencia entre estándares y la concentración de poder en unos pocos actores. Un metaresolutor puede ocultar esa fragmentación al usuario, y no la resuelve.

**Consideraciones finales del capítulo**

Los metaresolvedores representan un paso necesario hacia la interoperabilidad del ecosistema de identificadores persistentes. Al proporcionar un punto de acceso único para resolver múltiples tipos de PID, simplifican la vida de los usuarios y facilitan la integración de los PID en flujos de trabajo automatizados (Bingert et al., 2024). Son, como se ha señalado, una respuesta pragmática a un problema real.

No son una solución definitiva. Su eficacia depende de la existencia y el mantenimiento de los sistemas de PID subyacentes, de la voluntad de los proveedores de registrarse en el metaresolutor y de la sostenibilidad de la propia infraestructura del metaresolutor (Juty et al., 2020). Su gobernanza y su alcance están sujetos a las mismas dinámicas de concentración geopolítica que afectan al resto del ecosistema.

El EOSC PIDMR es un experimento ambicioso que podría sentar las bases de una infraestructura global de resolución de identificadores. Su éxito dependerá de su capacidad para integrar sistemas de resolución de todo el mundo, de su sostenibilidad a largo plazo y de su gobernanza inclusiva. También dependerá de que los sistemas de PID subyacentes sean ellos mismos persistentes, equitativos y gobernados por la comunidad.

Como ocurre con los propios PID, el desafío es institucional y político. Los metaresolvedores pueden facilitar la resolución, y no pueden sustituir la necesidad de construir infraestructuras de identificación que sean verdaderamente globales, abiertas y sostenibles. Este es el desafío que se aborda en el próximo capítulo (capítulo 7), que explora las tendencias emergentes y las iniciativas que buscan reconfigurar el ecosistema de PID sobre bases más equitativas.

## **FUTURO DE LOS IDENTIFICADORES PERSISTENTES**

Los identificadores persistentes han recorrido un largo camino desde los primeros PURL y el Handle System de la década de 1990\. Han evolucionado desde una solución técnica para un problema específico, la fragilidad de las URL, hasta convertirse en una infraestructura fundamental para la gestión del conocimiento en la era digital. El ecosistema de PID está lejos de ser estático. Nuevas tecnologías, nuevos desafíos y nuevas demandas reconfiguran el panorama de la identificación persistente.

Este capítulo explora las tendencias emergentes que marcarán el futuro de los PID. No pretende hacer predicciones, pues la historia de la tecnología está llena de pronósticos fallidos, sino identificar las direcciones en las que parece moverse el ecosistema y las tensiones que probablemente definirán su evolución en los próximos años. El capítulo sostiene que el futuro de los PID estará determinado por la capacidad de construir instituciones más justas y sostenibles, y por la voluntad política de abordar las desigualdades estructurales que permean el ecosistema.

**Expansión de la interoperabilidad global**

Uno de los principales objetivos para el futuro de los PID es mejorar la interoperabilidad entre distintos sistemas de identificación. La proliferación de esquemas, cada uno con sus propios metadatos, protocolos y lógicas de gobernanza, ha creado un ecosistema fragmentado que dificulta el seguimiento y la conexión del conocimiento.

El PID Graph es la visión de una red de conocimiento donde cada producto de investigación (artículos, datos, software, muestras, proyectos, personas, instituciones) está vinculado a través de identificadores persistentes interoperables (Cousijn et al., 2021). Esta visión requiere que los distintos sistemas de PID compartan metadatos abiertos, proporcionen API accesibles y adopten estándares comunes de intercambio de información.

El desarrollo del PID Meta Resolver en el contexto de EOSC, analizado en el capítulo anterior, es un paso en esta dirección. Al proporcionar un punto de acceso único para resolver múltiples tipos de PID, el metaresolutor facilita la integración de sistemas que de otro modo permanecerían aislados (Bingert et al., 2024). La interoperabilidad plena requerirá más que un metaresolutor: requerirá acuerdos institucionales, estándares compartidos y una gobernanza que trascienda los intereses de actores individuales.

La interoperabilidad tiene también una dimensión política. La Hoja de Ruta de Bangalore (2024) señala que la interoperabilidad debe ser “abierta, resiliente, descentralizada y protegida de la apropiación comercial” (Bengaluru Roadmap, 2026, p. 8). Los estándares de interoperabilidad no pueden ser definidos unilateralmente por los actores dominantes; deben ser acordados colectivamente por la comunidad científica global.

**Aplicación de tecnologías descentralizadas**

La descentralización basada en blockchain y otras tecnologías distribuidas ofrece nuevas posibilidades para garantizar la persistencia y la seguridad de los PID. Los sistemas de PID centralizados, como el DOI, que depende de resolutores centrales y de una fundación radicada en un solo país, son vulnerables a fallos, censura y cambios de política. La descentralización promete eliminar estos puntos únicos de fallo.

El proyecto dARK (decentralized ARK), desarrollado en Brasil, es un ejemplo concreto de esta tendencia (Segundo et al., 2022; Marques et al., 2025). dARK combina el estándar abierto ARK con un registro blockchain distribuido para eliminar la dependencia de servidores centralizados. En 2024, dARK pasó del concepto a la implementación en producción, integrándose con Oasisbr, una plataforma federada que agrega más de 5 millones de objetos digitales. Durante la fase piloto, 400.000 objetos recibieron identificadores dARK (Marques et al., 2025).

dARK tiene también una dimensión política. Sus desarrolladores señalan que combina “el estándar abierto ARK con un registro blockchain distribuido \[para\] ampliar la viabilidad de la identificación persistente en entornos heterogéneos y reforzar la perspectiva de bien público digital para la Ciencia Abierta” (Segundo et al., 2022, p. 3).

Los DID (Decentralized Identifiers), desarrollados por el W3C, representan otro enfoque hacia la descentralización (W3C, 2022). Un DID puede referirse a cualquier sujeto (persona, organización, cosa, modelo de datos) y permite al controlador probar el control sobre el identificador sin necesidad de permiso de ninguna otra parte. Esta capacidad de autenticación descentralizada es particularmente relevante en contextos donde la soberanía digital es una preocupación central.

El desafío de estas tecnologías es la adopción. La descentralización introduce complejidades técnicas y de gobernanza que no todos los actores están dispuestos a asumir. La integración de sistemas descentralizados con la infraestructura existente, mayoritariamente centralizada, requiere soluciones de interoperabilidad que aún están en desarrollo (Marques et al., 2025). La pregunta, como en otros ámbitos del ecosistema de PID, es si la comunidad está dispuesta a adoptar la tecnología y a construir las instituciones que la sostengan.

**Automatización e inteligencia artificial**

El uso de la inteligencia artificial en la gestión de PID facilitará la automatización de procesos como la asignación de identificadores, la actualización de metadatos y la detección de enlaces rotos. La IA puede, por ejemplo, analizar grandes volúmenes de publicaciones y asignar automáticamente identificadores a recursos que carecen de ellos, o detectar patrones de citación que sugieran la existencia de recursos no identificados (Bengaluru Roadmap, 2026).

La IA puede también mejorar la calidad de los metadatos asociados a los PID. Al extraer información de artículos completos, la IA puede completar automáticamente metadatos de conjuntos de datos, identificar relaciones entre recursos y sugerir vínculos entre distintos PID (Bengaluru Roadmap, 2026). Esta capacidad es particularmente relevante para el PID Graph, ya que permite establecer conexiones entre recursos que de otro modo permanecerían aislados.

La automatización plantea riesgos. La asignación automática de identificadores sin supervisión humana puede generar errores difíciles de corregir. La dependencia de la IA para la gestión de metadatos puede perpetuar sesgos presentes en los datos de entrenamiento. La automatización de la resolución de PID puede hacer que los sistemas sean más difíciles de auditar y controlar.

La Hoja de Ruta de Bangalore aborda esta cuestión con un enfoque cauteloso: propone diseñar «estándares globales, marcos de interoperabilidad y tecnologías emergentes (incluidas las aplicaciones de IA) como sistemas habilitantes, gobernados por la comunidad, que reduzcan las barreras de participación» (Bengaluru Roadmap, 2026, p. 12). Este enfoque reconoce que la IA puede ser una herramienta para la equidad, siempre que su desarrollo y gobernanza sean transparentes y comunitarios, y que se evite la captura de su potencial por parte de los grandes actores tecnológicos.

**Expansión a nuevos sectores**

Los PID se han adoptado ampliamente en el ámbito académico y bibliotecario, y su uso se expandirá a otras áreas. La industria del entretenimiento, la agricultura, la exploración espacial, la gestión de activos digitales y el comercio electrónico son algunos de los sectores donde los PID están encontrando nuevas aplicaciones.

En la industria del entretenimiento, Spotify utiliza ISNI para identificar artistas y evitar duplicados en su catálogo (Spotify, 2025); Netflix emplea DOI para gestionar los metadatos de sus series y facilitar la localización de versiones dobladas (Netflix, 2025). En la agricultura, el IGSN se utiliza en proyectos como FarmOS para rastrear muestras de suelo y optimizar cultivos mediante datos abiertos (FarmOS, 2025). En el dominio espacial, la NASA integra RAiD en misiones como Artemis para vincular datos de sensores con publicaciones técnicas (NASA, 2025).

Esta expansión a nuevos sectores plantea preguntas sobre la gobernanza de los PID. ¿Quién controlará los identificadores de las obras culturales? ¿Quién decidirá qué cuenta como recurso en la agricultura? ¿Quién se beneficiará de la trazabilidad de los datos espaciales? A medida que los PID se extiendan más allá del ámbito académico, las tensiones entre lo público y lo privado, entre el control local y el global, se intensificarán. La experiencia del ámbito académico, donde el control comercial ha generado profundas desigualdades, debería servir de advertencia para estos nuevos dominios.

**Identificadores cuánticos**

Investigadores del MIT han propuesto los Q-PID, identificadores basados en el entrelazamiento cuántico que resistirían futuros ataques informáticos, incluidos los de computadoras cuánticas (MIT Quantum Computing Lab, 2023)[^17]. La idea es aprovechar las propiedades de la mecánica cuántica, en particular la imposibilidad de clonar un estado cuántico sin destruirlo, para crear identificadores intrínsecamente seguros y verificables.

Un Q-PID sería, en esencia, un estado cuántico que codifica información sobre un recurso. Cualquier intento de modificar o clonar el identificador alteraría el estado cuántico, lo que permitiría detectar la manipulación. Esta propiedad haría que los Q-PID fueran particularmente útiles para autenticar activos digitales de alto valor, como obras de arte digitales o patentes.

Los Q-PID enfrentan desafíos significativos. La tecnología cuántica necesaria para su implementación aún está en fases tempranas de desarrollo. La infraestructura para generar, almacenar y verificar estados cuánticos es costosa y compleja. La integración de los Q-PID con los sistemas de identificación existentes requeriría soluciones de interoperabilidad que aún no existen (MIT Quantum Computing Lab, 2023). Por estas razones, los Q-PID son, por ahora, más especulación que realidad inminente, y su eventual desarrollo planteará las mismas preguntas de gobernanza que ya enfrentan los PID actuales.

**PID en los metaversos**

Los metaversos, mundos virtuales persistentes donde los usuarios interactúan a través de avatares, plantean nuevos desafíos para la identificación persistente. En un metaverso, los objetos digitales (terrenos, edificios, obras de arte, objetos virtuales) deben ser identificados de manera única y persistente para garantizar su integridad y su valor.

Proyectos como Decentraland[^18] están probando ARK para identificar terrenos virtuales y arte 3D (Decentraland, 2025). Un ARK asignado a una parcela de terreno virtual garantiza que esa parcela pueda localizarse, transferirse y verificarse con independencia de los cambios en la plataforma que la aloja. Esta capacidad es fundamental para la economía del metaverso, donde los objetos virtuales pueden tener un valor económico significativo.

La aplicación de PID en metaversos plantea preguntas similares a las de otros dominios: ¿quién controla la asignación de identificadores? ¿qué garantiza su persistencia en un entorno donde las plataformas pueden cambiar o desaparecer? ¿cómo se integran los PID del metaverso con los sistemas de identificación del mundo físico? Estas preguntas aún no tienen respuesta, y su resolución será crucial para el desarrollo de los metaversos como espacios de interacción económica y social. La tendencia hacia la centralización en las plataformas de metaverso sugiere que, sin una intervención consciente, los PID en estos entornos podrían reproducir las dinámicas de control comercial ya observadas en el DOI.

**Legislación y políticas públicas**

La regulación de los PID está comenzando a emerger como un tema de política pública. La Unión Europea ha incluido los PID en su Data Governance Act (DGA), un reglamento aplicable desde el 24 de septiembre de 2023, que busca mejorar las condiciones para compartir datos en el mercado interior de la UE (European Commission, 2023). El DGA exige el uso de PID en los datos gubernamentales a partir de 2025, lo que representa un reconocimiento explícito de la importancia de los identificadores persistentes para la gobernanza de datos.

Esta regulación tiene implicaciones significativas. Obliga a las instituciones públicas a adoptar PID para sus conjuntos de datos, lo que podría impulsar la adopción en sectores donde antes era limitada. Establece requisitos de interoperabilidad que podrían acelerar la estandarización de los sistemas de PID. Crea un marco legal que podría servir de modelo para otras regiones.

La regulación también plantea riesgos. Podría consolidar el dominio de los sistemas de PID existentes, como el DOI, en lugar de fomentar la diversidad y la innovación. Podría imponer costes de cumplimiento que las instituciones más pequeñas no pueden asumir. Podría crear dependencia de infraestructuras controladas por actores externos, en lugar de fomentar el desarrollo de capacidades locales (Okune & Chan, 2023).

La Hoja de Ruta de Bangalore (2024) ofrece un enfoque alternativo: en lugar de imponer estándares desde arriba, propone «diseñar estándares globales, marcos de interoperabilidad y tecnologías emergentes como sistemas habilitantes, gobernados por la comunidad, que reduzcan las barreras de participación» (Bengaluru Roadmap, 2026, p. 12). Este enfoque reconoce que la regulación debe ser inclusiva y participativa, y debe evitar perpetuar las desigualdades existentes.

**La Hoja de Ruta de Bangalore y el Acceso Abierto Diamante**

En febrero de 2026, la reunión global sobre Acceso Abierto Diamante celebrada en Bangalore, India, produjo una hoja de ruta y un plan de acción que sitúan los identificadores persistentes en el centro de la infraestructura académica del futuro (Bengaluru Roadmap, 2026). El documento, respaldado por organizaciones de todo el mundo, reconoce que los PID y los metadatos son «instrumentos de equidad» y la «cola digital» del ecosistema de acceso abierto. La afirmación es explícita: «eliminar los muros de pago es insuficiente si la investigación no puede encontrarse, indexarse o conectarse globalmente» (Bengaluru Roadmap, 2026, p. 5).

**La Hoja de Ruta de Bangalore identifica cuatro áreas de acción con implicaciones directas para el futuro de los PID:**

**Infraestructura pública integrada y resiliente.** La hoja de ruta aboga por infraestructuras abiertas, gobernadas por la comunidad y descentralizadas, protegidas contra la apropiación comercial (Bengaluru Roadmap, 2026, p. 8). Estas infraestructuras deben incorporar «ecosistemas de identificadores persistentes, preservación a largo plazo y arquitecturas descentralizadas con espejos para garantizar la resiliencia, la sostenibilidad y la accesibilidad global» (Bengaluru Roadmap, 2026, p. 9). Este principio se alinea con las iniciativas examinadas en capítulos anteriores (ARK-CAICYT, dARK, PIDsLink) y las proyecta hacia un horizonte de interoperabilidad global.

**Metadatos abiertos y multilingües como bien público.** La hoja de ruta insta a invertir en ecosistemas de metadatos que avancen hacia estándares compartidos, interoperabilidad semántica y vocabularios controlados, y que aseguren al mismo tiempo que los metadatos sigan siendo un bien público protegido contra la apropiación o explotación comercial (Bengaluru Roadmap, 2026, p. 10). Esta es una respuesta directa a la dinámica documentada en este libro: el control de los metadatos por parte de actores comerciales que los utilizan para generar ingresos e influir en el comportamiento de los investigadores.

**Coordinación de capacidades y apoyo técnico.** La hoja de ruta propone la creación de Centros de Capacidad regionales e internacionales como mecanismos de colaboración para servicios compartidos, intercambio de conocimientos y asistencia técnica (Bengaluru Roadmap, 2026, p. 11). Estos centros proporcionarían apoyo contextualizado a revistas y plataformas, lo que les permitiría cumplir con los estándares de interoperabilidad y calidad sin exclusión. Este enfoque reconoce que la brecha en la adopción de PID no se resolverá mediante la imposición de estándares uniformes, sino mediante el desarrollo de capacidades locales que permitan a cada comunidad participar en igualdad de condiciones.

**Flujos de trabajo interoperables y transparentes.** La hoja de ruta apoya el desarrollo de flujos de trabajo de Publicar-Revisar-Curar que permitan la transparencia, la trazabilidad de versiones y la circulación de la investigación a través de diversas plataformas y comunidades (Bengaluru Roadmap, 2026, p. 13). Esta visión requiere que los PID se integren en procesos dinámicos de revisión, curación y actualización, y no funcionen como identificadores estáticos.

Un aspecto particularmente relevante de la Hoja de Ruta de Bangalore es su énfasis en la resiliencia frente a la inestabilidad geopolítica. El documento señala que las infraestructuras abiertas deben ser «resilientes al scraping de IA y a la inestabilidad geopolítica, con espejos en múltiples jurisdicciones» (Bengaluru Roadmap, 2026, p. 9). Este reconocimiento de la fragilidad geopolítica de la infraestructura digital, analizada en el capítulo sobre geopolítica, sitúa a los PID en el centro de una estrategia de soberanía digital que trasciende las fronteras nacionales.

La Hoja de Ruta de Bangalore no es un documento aislado. Forma parte de un movimiento más amplio que busca reconfigurar el ecosistema de comunicación académica sobre bases no comerciales, comunitarias y equitativas. Su adopción por organizaciones de todo el mundo, incluidas redes de repositorios de América Latina, África y Asia, sugiere que el futuro de los PID puede estar menos definido por las decisiones de Crossref o la DOI Foundation que por las iniciativas colectivas de las comunidades académicas del Sur Global.

**Consideraciones finales del capítulo**

El desafío fundamental para el futuro de los PID tiene carácter político e institucional. La pregunta es si podemos construir instituciones más justas y sostenibles para gestionarlos, más que si podemos construir identificadores más sofisticados. La Hoja de Ruta de Bangalore ofrece un camino posible: infraestructuras abiertas, gobernadas por la comunidad, descentralizadas y protegidas contra la apropiación comercial. Este camino requiere voluntad política, inversión sostenida y, sobre todo, un compromiso colectivo con la equidad.

Según datos de Internet Archive, el 65% de los enlaces académicos publicados antes de 2010 están rotos (Internet Archive, 2025). Los PID son clave para revertir esta tendencia. Herramientas como Perma.cc, que ya archiva una porción significativa de las citas judiciales de Estados Unidos (Perma.cc, 2025), demuestran que es posible construir soluciones prácticas al problema de los enlaces rotos. Estas soluciones, valiosas como son, no son suficientes. La persistencia del conocimiento en la era digital requiere más que herramientas técnicas: requiere un compromiso colectivo con la preservación, la accesibilidad y la equidad. Este compromiso, como se ha visto a lo largo de este libro, es la condición de posibilidad de una ciencia verdaderamente abierta.

## **CONCLUSIÓN**

A lo largo de este libro hemos recorrido la historia, la técnica, la geopolítica y las promesas incumplidas de los identificadores persistentes. Hemos visto cómo han evolucionado, se han diversificado y se han convertido en una infraestructura invisible pero fundamental para la comunicación científica. También hemos visto sus límites, sus contradicciones y, sobre todo, su fragilidad.

Si algo queda claro después de este recorrido es que un PID no es una línea de código. Es, sobre todo, un acuerdo político global. Como se discutió en los archivos del Internet Engineering Task Force (IETF), la persistencia no es solo una cuestión técnica: «sobre todo es el resultado del interés de los usuarios» (IETF, 2000). La única garantía de la utilidad y persistencia de los sistemas de identificación es «el compromiso mostrado por las organizaciones que asignan, gestionan» esos identificadores (IETF, 2000). El Handle System, por ejemplo, es «políticamente centralizado (tecnología patentada con una licencia pública, acuerdos de servicio) y arquitectónicamente jerárquico» (IETF, 2000). La centralización política no es un accidente; es un rasgo de diseño.

La persistencia en un mundo cambiante es, en el mejor de los casos, una ilusión. Los sistemas cambian, las organizaciones cierran, las políticas se revierten. Más allá de esa observación, hay criterios que implican un mayor riesgo de pérdida de información. Uno de ellos, quizás el más evidente, es la centralidad. Un sistema que depende de un único resolutor, de una única organización, de una única jurisdicción, es un sistema que puede desaparecer. Y cuando desaparece, no es solo un servicio lo que desaparece: es el acceso a una parte del patrimonio intangible de la humanidad lo que desaparece. Esto es especialmente grave en el caso de las publicaciones digitales sin otro soporte físico. Un artículo que solo existe en la web, identificado por un DOI que depende de un resolutor central, puede perderse para siempre si ese resolutor deja de funcionar.

Esta no es una posibilidad remota. La infraestructura de PID está sujeta a las mismas vulnerabilidades que cualquier otra infraestructura digital: ciberataques, desastres naturales, decisiones empresariales y, sobre todo, decisiones políticas. La historia reciente ofrece ejemplos elocuentes. La gestión de los PURL, originalmente a cargo de OCLC, se transfirió a Archive.org en 2015-2016 (Internet Archive, 2016). Los identificadores permanecieron, y la infraestructura cambió. ¿Qué habría pasado si Archive.org hubiera decidido no asumir la responsabilidad? La transferencia fue posible porque alguien quiso asumirla. No siempre hay un Archive.org dispuesto a hacerlo.

La dependencia de infraestructuras centralizadas tiene también carácter político. El DOI, el identificador hegemónico para la comunicación científica, está controlado por una infraestructura que, aunque formalmente sin ánimo de lucro, responde a la lógica comercial de las grandes editoriales. Crossref, el principal registrador de DOI, opera con un presupuesto de alrededor de 14 millones de dólares anuales (Crossref, 2025). Aproximadamente un tercio de sus ingresos proviene de cuotas anuales (membresías, suscripciones) y dos tercios de servicios como el registro de contenido (Crossref, 2025). La mayor parte de los ingresos por membresía proviene de los niveles más bajos y más altos. Son las revistas, muchas del Sur Global, las que pagan para cumplir con el estándar y formar parte de la conversación.

Este sistema constituye un muro de pago silencioso, oculto detrás de excelentes esquemas de metadatos y con el respaldo de una comunidad científica que en su mayoría prefiere mirar hacia otro lado. Las editoriales que perdieron terreno con el acceso abierto han encontrado en el DOI un instrumento de rostro amable que les permite mantener el control sobre la infraestructura de comunicación científica (Okune & Chan, 2023). Como hemos visto a lo largo de este libro, el DOI es una clave de base de datos comercial, y no un identificador en el sentido técnico puro. Su persistencia depende de la actualización manual de los registros por parte de los editores, y de la continuidad de una infraestructura que, aunque sin ánimo de lucro, está profundamente entrelazada con la industria editorial.

Esta dependencia tiene consecuencias concretas para el Sur Global. Como señaló Lautaro Matas en la reunión anual de COAR en 2024, solo el 20% de los objetos depositados en repositorios de acceso abierto en América Latina tienen un DOI (Matas, 2024). La ciencia producida en la región no es de menor calidad; la región no puede pagar el precio de la visibilidad. La UNESCO estima que apenas el 12% de las instituciones africanas utilizan PID, frente al 89% en Europa (UNESCO, 2022). Esta brecha no refleja una falta de necesidad, sino una falta de recursos para acceder a una infraestructura presentada como universal y que, en la práctica, es excluyente.

El problema trasciende las barreras económicas. La centralidad de la infraestructura de PID implica también vulnerabilidad a las decisiones políticas del poder ejecutivo estadounidense. En el momento de escribir estas líneas, la administración Trump ha mostrado una hostilidad sistemática hacia la ciencia abierta. Peter Suber, uno de los principales defensores del acceso abierto, ha documentado meticulosamente las acciones y posiciones de la administración Trump durante su primer mandato y está haciendo lo mismo durante el segundo (Suber, 2025). La orden ejecutiva Restoring Gold Standard Science de mayo de 2025 revocó las políticas de integridad científica de la administración Biden (White House, 2025). La incertidumbre sobre el futuro de las políticas de acceso abierto es una realidad con la que la comunidad científica debe convivir.

Este no es un problema menor. La infraestructura de PID, al estar radicada en Estados Unidos y sujeta a sus leyes y políticas, es vulnerable a los avatares de la política interna de ese país. Un cambio de administración, una orden ejecutiva o una sanción internacional pueden dejar inaccesibles millones de identificadores. La geopolítica de los identificadores tiene carácter central para entender quién controla el acceso al conocimiento y en qué condiciones.

Frente a este panorama, el libro no ha pretendido ofrecer recetas fáciles. No hay una solución técnica que pueda resolver lo que es, esencialmente, un problema político. Lo que hemos intentado ofrecer es un mapa crítico que permita a los lectores (investigadores, bibliotecarios, gestores de datos, responsables de políticas) comprender qué está en juego y tomar decisiones informadas.

Construir un ecosistema de identificadores persistentes verdaderamente global, abierto y equitativo es una tarea colectiva. Requiere diversificar la gobernanza, desarrollar infraestructuras públicas, fortalecer la interoperabilidad y, sobre todo, integrar la preservación y la identificación como dos caras de la misma moneda. Requiere también reconocer que la persistencia no se gana con código, sino con comunidad. Y que, en un mundo donde la infraestructura digital se ha convertido en un campo de batalla, la descentralización tiene carácter estratégico.

Ananthakrishnan, R., Chard, K., D'Arcy, M., Foster, I., Kesselman, C., McCollam, B., Pruyne, J., Rocca-Serra, P., Schuler, R., & Wagner, R. (2020). An open ecosystem for pervasive use of persistent identifiers. En *Practice and Experience in Advanced Research Computing* (pp. 99-105). Association for Computing Machinery. [https\://doi.org/10.1145/3311790.3396660](https://doi.org/10.1145/3311790.3396660)

Anderson, R. (2023, 7 de diciembre). Where did the open access movement go wrong? An interview with Richard Poynder. *The Scholarly Kitchen*. [https\://scholarlykitchen.sspnet.org/2023/12/07/where-did-the-open-access-movement-go-wrong-an-interview-with-richard-poynder/](https://scholarlykitchen.sspnet.org/2023/12/07/where-did-the-open-access-movement-go-wrong-an-interview-with-richard-poynder/)

Askitas, N. (2010). What makes persistent identifiers persistent? *SSRN Electronic Journal*. [https\://doi.org/10.2139/ssrn.1639996](https://doi.org/10.2139/ssrn.1639996)

Authier, C., Ferreyra, D., & Biglieri, H. (s. f.). *Identificadores persistentes para la ciencia argentina: ARK-CAICYT*.

Authier, C. N., Ferreyra, D. A., & Biglieri, H. (2018, 7 de noviembre). *ARK como identificador persistente gratuito: Una propuesta* \[Presentación\]. Tercer Congreso de Humanidades Digitales, Rosario, Santa Fe, Argentina. [https\://www\.caicyt-conicet.gov.ar/comcient/ark:/16680081/rsccgh](https://www.caicyt-conicet.gov.ar/comcient/ark:/16680081/rsccgh)

Barcelona Declaration on Open Research Information, Kramer, B., Neylon, C., & Waltman, L. (2024). *Barcelona Declaration on Open Research Information*. [https\://doi.org/10.5281/zenodo.10958522](https://doi.org/10.5281/zenodo.10958522)

Beigel, F. (2024). *Cartographies for an inclusive Open Science*. [https\://doi.org/10.1590/SciELOPreprints.10286](https://doi.org/10.1590/SciELOPreprints.10286)

Bellini, E. (2019). A blockchain based trusted persistent identifier system for Big Data in science. *Foundations of Computing and Decision Sciences*, \*44\*(4), 351-377. [https\://doi.org/10.2478/fcds-2019-0018](https://doi.org/10.2478/fcds-2019-0018)

Bequet, G. (2023, 12 de junio). *Identifiers for Open Science: Recommendations for policy making in the Caribbean*. [https\://doi.org/10.5281/zenodo.8026914](https://doi.org/10.5281/zenodo.8026914)

Bequet, G., Matthiesen, M., Parland-von Essen, J., & Belsø, R. (2021). *Risks and trust in pursuit of a well-functioning persistent identifier infrastructure for research*. Knowledge Exchange. [https\://doi.org/10.5281/zenodo.5018216](https://doi.org/10.5281/zenodo.5018216)

Berber, F., & Yahyapour, R. (2017). DNS as resolution infrastructure for persistent identifiers. En *2017 Federated Conference on Computer Science and Information Systems (FedCSIS)* (pp. 1085-1094). IEEE. [https\://doi.org/10.15439/2017F114](https://doi.org/10.15439/2017F114)

Berjon, R. (2025, 25 de febrero). *Digital sovereignty*. [https\://berjon.com/digital-sovereignty/\#fn-6](https://berjon.com/digital-sovereignty/#fn-6)

Berners-Lee, T. (2000). *Tejiendo la red: El inventor del World Wide Web nos descubre su origen*. Siglo Veintiuno de España Editores.

Berners-Lee, T., Fielding, R. T., & Masinter, L. M. (2005). *Uniform Resource Identifier (URI): Generic syntax* (Request for Comments RFC 3986). Internet Engineering Task Force. [https\://doi.org/10.17487/RFC3986](https://doi.org/10.17487/RFC3986)

Biblioteca Nacional Mariano Moreno. (2020). *Lineamientos para la elaboración de la Bibliografía Nacional Argentina*. BNMM. [https\://escritoriopt.bn.gob.ar/pdfs/BNMM-202012-Lineamientos%20para%20la%20elaboraci%C3%B3n%20de%20la%20Bibliograf%C3%ADa%20Nacional%20Argentina.pdf](https://escritoriopt.bn.gob.ar/pdfs/BNMM-202012-Lineamientos%20para%20la%20elaboraci%C3%B3n%20de%20la%20Bibliograf%C3%ADa%20Nacional%20Argentina.pdf)

Bingert, S., Sajedi, A. R., Zamani, T., Kagkelidis, K., Basios, F., & Chatzopoulos, S. (2024). A PID metaresolver to enable accurate citation and attribution of digital objects by providing reliable access to metadata and associated resources. *Procedia Computer Science*, \*249\*, 280-285. [https\://doi.org/10.1016/j.procs.2024.11.073](https://doi.org/10.1016/j.procs.2024.11.073)

Bongiovani, P. (s. f.). *Introducción al Acceso Abierto. Marco conceptual y contexto*.

Borgman, C. L. (2007). *Scholarship in the digital age: Information, infrastructure, and the Internet*. MIT Press.

Briguglio, L., Pacquing, P. K. D., Salza, S., & Guercio, M. (2014). A modular infrastructure for the management of authenticity and persistent identifiers in long-term digital preservation repositories. *International Journal of Knowledge and Learning*, \*9\*(4), 281\. [https\://doi.org/10.1504/IJKL.2014.069535](https://doi.org/10.1504/IJKL.2014.069535)

Brown, J., & Meadows, A. (2025). *It's «ORCID and…,» not «ORCID or…»: How researcher identifiers work together to help researchers, build a better picture of research, and streamline administrative tasks*. Zenodo. [https\://doi.org/10.5281/zenodo.15737460](https://doi.org/10.5281/zenodo.15737460)

Cámara Argentina del Libro. (2025). *Institucional \- Acerca de la CAL*. [https\://www\.cal.org.ar](https://www.cal.org.ar/)

Car, N. N. J., Golodoniuc, P., & Klump, J. (2017). The challenge of ensuring persistency of identifier systems in the world of ever-changing technology. *Data Science Journal*, \*16\*, 13\. [https\://doi.org/10.5334/dsj-2017-013](https://doi.org/10.5334/dsj-2017-013)

Chodacki, J., & Carpenter, T. (2024). *Desirable characteristics of persistent identifiers*. Upstream. [https\://doi.org/10.54900/c3hdq-0ev76](https://doi.org/10.54900/c3hdq-0ev76)

Cook, R. B., Vannan, S. K. S., McMurry, B. F., Wright, D. M., Wei, Y., Boyer, A. G., & Kidder, J. H. (2016). Implementation of data citations and persistent identifiers at the ORNL DAAC. *Ecological Informatics*, \*33\*, 10-16. [https\://doi.org/10.1016/j.ecoinf.2016.03.003](https://doi.org/10.1016/j.ecoinf.2016.03.003)

Cordón García, J. A. (1997). *El registro de la memoria: las bibliografías nacionales y el depósito legal*. Trea.

Cousijn, H., Braukmann, R., Fenner, M., Ferguson, C., Van Horik, R., Lammey, R., Meadows, A., & Lambert, S. (2021). Connected research: The potential of the PID Graph. *Patterns*, \*2\*(1), 100180\. [https\://doi.org/10.1016/j.patter.2020.100180](https://doi.org/10.1016/j.patter.2020.100180)

Coyle, K. (2006). Identifiers: Unique, persistent, global. *The Journal of Academic Librarianship*, \*32\*(4), 428-431. [https\://doi.org/10.1016/j.acalib.2006.04.004](https://doi.org/10.1016/j.acalib.2006.04.004)

Cramer, T., German, C., Jefferies, N., & Wise, A. (2023). A perpetual motion machine: The preserved digital scholarly record. *Learned Publishing*, \*36\*(2), 312-318. [https\://doi.org/10.1002/leap.1494](https://doi.org/10.1002/leap.1494)

Dans-Knaw, S. T. (s. f.). *Large Language Models, Dataverse and knowledge graphs*.

Dappert, A., Farquhar, A., Kotarski, R., & Hewlett, K. (2017). Connecting the persistent identifier ecosystem: Building the technical and human infrastructure for open research. *Data Science Journal*, \*16\*, 28\. [https\://doi.org/10.5334/dsj-2017-028](https://doi.org/10.5334/dsj-2017-028)

de Castro, P., Herb, U., & Rothfritz, L. (s. f.). *The role of universities in the implementation of persistent identifiers (PIDs)*.

de Castro, P., Herb, U., Rothfritz, L., & Schöpfel, J. (2023a). *Building the plane as we fly it: The promise of Persistent Identifiers*. Zenodo. [https\://doi.org/10.5281/zenodo.7258286](https://doi.org/10.5281/zenodo.7258286)

de Castro, P., Herb, U., Rothfritz, L., & Schöpfel, J. (2023b). *Persistent identifiers for research instruments and facilities: An emerging PID domain in need of coordination*. Zenodo. [https\://doi.org/10.5281/zenodo.7258285](https://doi.org/10.5281/zenodo.7258285)

de, M. (2023). *Declaración de Justicia Digital Feminista*.

Engelhardt, C. (2022). *How to be FAIR with your data: A teaching and training handbook for higher education institutions*. Göttingen University Press. [https\://doi.org/10.17875/gup2022-1915](https://doi.org/10.17875/gup2022-1915)

European Commission, Directorate General for Research and Innovation, & EOSC Executive Board. (2020). *A Persistent Identifier (PID) policy for the European Open Science Cloud (EOSC)*. Publications Office. [https\://data.europa.eu/doi/10.2777/926037](https://data.europa.eu/doi/10.2777/926037)

Eve, M. P. (2024). Digital scholarly journals are poorly preserved: A study of 7 million articles. *Journal of Librarianship and Scholarly Communication*, \*12\*(1). [https\://doi.org/10.31274/jlsc.16288](https://doi.org/10.31274/jlsc.16288)

Fernández de Zamora, R. M. (1986). *Las bibliotecas nacionales: historia, organización y funciones*. Universidad Nacional Autónoma de México.

Fernández de Zamora, R. M. (2023). Problemáticas de la Biblioteca Nacional de México para ejercer sus funciones. *E-Ciencias de la Información*, \*13\*(2).

Ferraris, M. (2023). *Documanidad*. Alianza Editorial.

Fuentes Romero, J. J. (2017). Políticas de información en bibliotecas nacionales: metodologías para un estudio comparativo. *Revista Española de Documentación Científica*, \*40\*(4).

Fushimi, M., & López, F. A. (2019). Las vías abiertas de América Latina. *Palabra Clave (La Plata)*, \*9\*(1), e076. [https\://doi.org/10.24215/18539912e076](https://doi.org/10.24215/18539912e076)

Goddard, L. (2021). Persistent identifiers as open research infrastructure to reduce administrative burden. *Pop\! Public. Open. Participatory*, (3). [https\://popjournal.ca/issue03/goddard](https://popjournal.ca/issue03/goddard)

Golodoniuc, P., Car, N. N. J., & Klump, J. (2017). Distributed persistent identifiers system design. *Data Science Journal*, \*16\*, 34\. [https\://doi.org/10.5334/dsj-2017-034](https://doi.org/10.5334/dsj-2017-034)

Gomez-Diaz, T., & Recio, T. (2024). Articles, software, data: An Open Science ethological study. *Maple Transactions*, \*3\*(4). [https\://doi.org/10.5206/mt.v3i4.17132](https://doi.org/10.5206/mt.v3i4.17132)

González, P. (2011). La bibliografía nacional retrospectiva. *Anales de Documentación*, \*14\*(2).

Hakala, J. (2018). *Using National Bibliography Numbers as Uniform Resource Names* (RFC 8458). Internet Engineering Task Force. [https\://doi.org/10.17487/RFC8458](https://doi.org/10.17487/RFC8458)

Hardisty, A. R., Addink, W., Glöckler, F., Güntsch, A., Islam, S., & Weiland, C. (2021). A choice of persistent identifier schemes for the Distributed System of Scientific Collections (DiSSCo). *Research Ideas and Outcomes*, \*7\*, e67379. [https\://doi.org/10.3897/rio.7.e67379](https://doi.org/10.3897/rio.7.e67379)

Hugo, W. (s. f.). *Data model PID knowledge base*.

Hugo, W., Van de Sompel, H., & Hakala, J. (2025). *The PID landscape—A technical view*. Zenodo. [https\://doi.org/10.5281/zenodo.14881287](https://doi.org/10.5281/zenodo.14881287)

International Federation of Library Associations and Institutions. (1979). *Guidelines for the National Bibliographic Agency and the National Bibliography*. UNESCO.

International Federation of Library Associations and Institutions. (1998). *Recomendaciones finales de la Conferencia Internacional sobre Servicios Bibliográficos Nacionales*. IFLA.

International Federation of Library Associations and Institutions. (2009). *Bibliografías nacionales en la era digital: guía y nuevas orientaciones*. IFLA.

International Federation of Library Associations and Institutions. (2011). *IFLA Statement on Legal Deposit*. IFLA.

International Federation of Library Associations and Institutions. (2012). *Declaración Profesional de la IFLA sobre el Control Bibliográfico Universal*. IFLA.

International Federation of Library Associations and Institutions. (2021). *National Bibliographic Register: Complete graphics and comparative tables*. [https\://www\.ifla.org/national-bibliographic-register/](https://www.ifla.org/national-bibliographic-register/)

Internet Archive. (s. f.). *PURL administration*. Recuperado el 27 de enero de 2026, de [https\://purl.archive.org/](https://purl.archive.org/)

ISSN International Centre. (2024). *Uniform Resource Name in National Libraries: A URN:NBN landscape report*. [https\://www\.issn.org](https://www.issn.org/)

Jones, P., Brown, J., Meadows, A., & Murphy, F. (2024). *A cost-benefit analysis for PID implementation in Czechia*. National Library of Technology, Czechia. [https\://doi.org/10.48813/x4vd-yj13](https://doi.org/10.48813/x4vd-yj13)

Jones, P., & Murphy, F. (2021). *Openness profile: Modelling research evaluation for open scholarship*. Zenodo. [https\://doi.org/10.5281/zenodo.4581490](https://doi.org/10.5281/zenodo.4581490)

Jones, S. M., Van De Sompel, H., Shankar, H., Klein, M., Tobin, R., & Grover, C. (2016). Scholarly context adrift: Three out of four URI references lead to changed content. *PLOS ONE*, \*11\*(12), e0167475. [https\://doi.org/10.1371/journal.pone.0167475](https://doi.org/10.1371/journal.pone.0167475)

Juty, N., Wimalaratne, S. M., Soiland-Reyes, S., Kunze, J., Goble, C. A., & Clark, T. (2020). Unique, persistent, resolvable: Identifiers as the foundation of FAIR. *Data Intelligence*, \*2\*(1-2), 30-39. [https\://doi.org/10.1162/dint\_a\_00025](https://doi.org/10.1162/dint_a_00025)

Kahn, R., & Wilensky, R. (1995). *A framework for distributed digital object services*. [https\://www\.cnri.reston.va.us/k-w.html](https://www.cnri.reston.va.us/k-w.html)

Khanna, S., Ball, J., Alperin, J. P., & Willinsky, J. (2022). Recalibrating the scope of scholarly publishing: A modest step in a vast decolonization process. *Quantitative Science Studies*, \*3\*(4), 912-930. [https\://doi.org/10.1162/qss\_a\_00228](https://doi.org/10.1162/qss_a_00228)

Klein, M., & Balakireva, L. (2020). *On the persistence of persistent identifiers of the scholarly web* (arXiv:2004.03011). arXiv. [https\://doi.org/10.48550/arXiv.2004.03011](https://doi.org/10.48550/arXiv.2004.03011)

Klein, M., & Balakireva, L. (2022). An extended analysis of the persistence of persistent identifiers of the scholarly web. *International Journal on Digital Libraries*, \*23\*(1), 5-17. [https\://doi.org/10.1007/s00799-021-00315-w](https://doi.org/10.1007/s00799-021-00315-w)

Klump, J., Pampel, H., Rothfritz, L., & Strecker, D. (2024, 25 de julio). Research data publications between dynamism and persistence—Insights from the \#PIDsBUA Workshop. *Front Matter*. [https\://doi.org/10.59350/6f7sw-etd43](https://doi.org/10.59350/6f7sw-etd43)

Koulouzis, S., Mousa, R., Karakannas, A., De Laat, C., & Zhao, Z. (2018). Information centric networking for sharing and accessing digital objects with persistent identifiers on data infrastructures. En *2018 18th IEEE/ACM International Symposium on Cluster, Cloud and Grid Computing (CCGRID)* (pp. 661-668). IEEE. [https\://doi.org/10.1109/CCGRID.2018.00098](https://doi.org/10.1109/CCGRID.2018.00098)

Kulyk, M. M. (2024). Contribution of academic libraries to advancing open data and open science: Importance, advantages and suggestions (strategy and priorities of use). *University Library at a New Stage of Social Communications Development. Conference Proceedings*, (9), 289-298. [https\://doi.org/10.15802/unilib/2024\_317981](https://doi.org/10.15802/unilib/2024_317981)

Kunze, J. A. (2003). Towards electronic persistence using ARK identifiers. En *Proceedings of the 3rd ECDL Workshop on Web Archives*.

Kunze, J. A., & Bermès, E. (2022). *The ARK identifier scheme* (Internet Draft Draft-Kunze-Ark-34). Internet Engineering Task Force. [https\://datatracker.ietf.org/doc/draft-kunze-ark-34](https://datatracker.ietf.org/doc/draft-kunze-ark-34)

Laakso, M., Matthias, L., & Jahn, N. (2021). Open is not forever: A study of vanished open access journals. *Journal of the Association for Information Science and Technology*, \*72\*(9), 1099-1112. [https\://doi.org/10.1002/asi.24460](https://doi.org/10.1002/asi.24460)

Lannom, L., Boesch, L. C. B. P., & Sun, S. (2003). *Handle System overview* (Request for Comments RFC 3650). Internet Engineering Task Force. [https\://doi.org/10.17487/RFC3650](https://doi.org/10.17487/RFC3650)

Leslie, C. (2013). Competing histories of technology: Recognizing the vital role of international scientific communities behind the innovation of the Internet. En A. Tatnall, T. Blyth, & R. Johnson (Eds.), *Making the history of computing relevant* (pp. 196-206). Springer. [https\://doi.org/10.1007/978-3-642-41650-7\_18](https://doi.org/10.1007/978-3-642-41650-7_18)

Line, M. B. (1979). *National libraries*. Aslib.

Lippincott, S. (2020). *Mapping the current landscape of research library engagement with emerging technologies in research and learning* (M. L. Kennedy, C. Lynch, & S. Calvert, Eds.). Association of Research Libraries, Born-Digital, Coalition for Networked Information, and EDUCAUSE. [https\://doi.org/10.29242/report.emergingtech2020.landscape](https://doi.org/10.29242/report.emergingtech2020.landscape)

Macdonald, S. (2025). The scandal of academic publishing. *Publishing Research Quarterly*, \*41\*(3), 328-356. [https\://doi.org/10.1007/s12109-025-10042-8](https://doi.org/10.1007/s12109-025-10042-8)

Mallery, J. C. (1998, 26 de febrero). *\[URN\] FYI, AAP develops digital I.D. system for publications* \[Carta\]. [https\://mailarchive.ietf.org/arch/msg/urn/bL7KtSg8dUpMscLk6bsmfFEzD8Y/](https://mailarchive.ietf.org/arch/msg/urn/bL7KtSg8dUpMscLk6bsmfFEzD8Y/)

Marques, G. S., Appel, A. L., R. de Carvalho Segundo, W., & Matas, L. J. (2025). *dARK y la democratización de los identificadores persistentes: Una infraestructura blockchain para la ciencia abierta en el sur global*. Zenodo. [https\://doi.org/10.5281/zenodo.17573422](https://doi.org/10.5281/zenodo.17573422)

Martínez de Souza, J. (2014). *Diccionario de bibliología y ciencias afines*. Trea.

Matas, L. (2024, junio). *New services planned for the Latin American repository network* \[Ponencia\]. COAR Annual Meeting \- Anticipating the Repository of the Future, en línea.

McMurry, J. A., Juty, N., Blomberg, N., Burdett, T., Conlin, T., Conte, N., Courtot, M., Deck, J., Dumontier, M., Fellows, D. K., Gonzalez-Beltran, A., Gormanns, P., Grethe, J., Hastings, J., Hériché, J.-K., Hermjakob, H., Ison, J. C., Jimenez, R. C., Jupp, S., … Parkinson, H. (2017). Identifiers for the 21st century: How to design, provision, and reuse persistent identifiers to maximize utility and impact of life science data. *PLOS Biology*, \*15\*(6), e2001414. [https\://doi.org/10.1371/journal.pbio.2001414](https://doi.org/10.1371/journal.pbio.2001414)

Meadows, A., & Haak, L. (2018). How persistent identifiers can save scientists time. *FEMS Microbiology Letters*, \*365\*(15). [https\://doi.org/10.1093/femsle/fny143](https://doi.org/10.1093/femsle/fny143)

Meadows, A., Haak, L. L., & Brown, J. (2019). Persistent identifiers: The building blocks of the research information infrastructure. *Insights the UKSG Journal*, \*32\*, 9\. [https\://doi.org/10.1629/uksg.457](https://doi.org/10.1629/uksg.457)

Mhlambi, S. (s. f.). *Carr Center Discussion Paper*.

Mhlambi, S., Ortiz Freuler, J., & Ricaurte Quijano, P. (2019). *Think south*. Berkman Klein Center for Internet & Society at Harvard University. [http\://archive.org/details/think\_south\_2019](http://archive.org/details/think_south_2019)

Mhlambi, S., & Tiribelli, S. (2024). Correction: Decolonizing AI ethics: Relational autonomy as a means to counter AI harms. *Topoi*. [https\://doi.org/10.1007/s11245-024-10078-z](https://doi.org/10.1007/s11245-024-10078-z)

Miller, C. T., & Rice, R. L. (2023). Toward a potential solution of the crisis in scholarly publishing: An academic research community alliance model. *Journal of Scholarly Publishing*, \*54\*(4), 569-596. [https\://doi.org/10.3138/jsp-2022-0073](https://doi.org/10.3138/jsp-2022-0073)

Národní knihovna České republiky. (2025). *CZIDLO (CZech IDentification and LOcalization Tool)*. [https\://github.com/NLCR/CZIDLO](https://github.com/NLCR/CZIDLO)

Newfield, C. (s. f.). *Universities after neoliberalism*.

Novak, B., Lag, A., Fischer, P., Wiltschke, K., & Rainer, H. (2023, 19 de septiembre). *PID-Manual. Manual for implementing a persistent identifier (PID) for collection objects at the Natural History Museum Vienna*. Natural History Museum Vienna. [https\://osca.science/wp-content/uploads/2024/02/PID-Manual.pdf](https://osca.science/wp-content/uploads/2024/02/PID-Manual.pdf)

Okune, A., & Chan, L. (2023). Digital Object Identifier: Privatising knowledge governance through infrastructuring. En *Routledge Handbook of Academic Knowledge Circulation* (pp. 278-287). Routledge.

Okune, A., Hillyer, R., Albornoz, D., Posada, A., & Chan, L. (2018, 15 de junio). Whose infrastructure? Towards inclusive and collaborative knowledge infrastructures in Open Science. En *22nd International Conference on Electronic Publishing*. [https\://doi.org/10.4000/proceedings.elpub.2018.31](https://doi.org/10.4000/proceedings.elpub.2018.31)

Orera Orera, L. (1997). *Manual de biblioteconomía*. Síntesis.

ORFG PID Strategy Working Group. (2024). *Developing a US National PID Strategy*. Zenodo. [https\://doi.org/10.5281/zenodo.10811008](https://doi.org/10.5281/zenodo.10811008)

Page, R. (2023). Ten years and a million links: Building a global taxonomic library connecting persistent identifiers for names, publications and people. *Biodiversity Data Journal*, \*11\*, e107914. [https\://doi.org/10.3897/BDJ.11.e107914](https://doi.org/10.3897/BDJ.11.e107914)

Peroni, S., & Giambattista, C. D. (s. f.). *Redesigning an open infrastructure according to the FAIR principles*.

Petters, J., Taylor, S., Hofelich Mohr, A., Carlson, J., Ge, L., Herndon, J., Kozlowski, W., Moore, J., & Hudson Vitale, C. (2024). *Publicly shared data: A gap analysis of researcher actions and institutional support throughout the data life cycle*. Association of Research Libraries. [https\://doi.org/10.29242/report.radsgapanalysis2024](https://doi.org/10.29242/report.radsgapanalysis2024)

Phelps, T. A., & Wilensky, R. (s. f.). *Robust hyperlinks cost just five words each*.

Philipson, J. (2019). Identifying PIDs playing FAIR. *Data Science*, \*2\*(1-2), 229-244. [https\://doi.org/10.3233/DS-190024](https://doi.org/10.3233/DS-190024)

Priem, J., Taraborelli, D., Groth, P., & Neylon, C. (s. f.). *Altmetrics: A manifesto*.

Puehringer, S., Rath, J., & Griesebner, T. (2021). The political economy of academic publishing: On the commodification of a public good. *PLOS ONE*, \*16\*(6), e0253226. [https\://doi.org/10.1371/journal.pone.0253226](https://doi.org/10.1371/journal.pone.0253226)

Reich, V., & Rosenthal, D. S. H. (2001). LOCKSS: A permanent web publishing and access system. *D-Lib Magazine*, \*7\*(6). [https\://doi.org/10.1045/june2001-reich](https://doi.org/10.1045/june2001-reich)

República Argentina. (2003). *Ley 25.847: Sustitúyese el artículo 20 de la Ley N° 11.723*. Boletín Oficial, 6 de enero de 2004\.

Richtig, G., Berger, M., Koeller, M., Richtig, M., Richtig, E., Scheffel, J., Maurer, M., & Siebenhaar, F. (2023). Predatory journals: Perception, impact and use of Beall's list by the scientific community—A bibliometric big data study. *PLOS ONE*, \*18\*(7), e0287547. [https\://doi.org/10.1371/journal.pone.0287547](https://doi.org/10.1371/journal.pone.0287547)

Rieger, O. Y., & Schonfeld, R. (2023). *Common scholarly communication infrastructure landscape review*. Ithaka S+R. [https\://doi.org/10.18665/sr.318775](https://doi.org/10.18665/sr.318775)

Romanos de Tiratel, S. (2004). *La bibliografía nacional argentina: una deuda pendiente* \[Ponencia\]. World Library and Information Congress: 70th IFLA General Conference and Council.

Russell, N. (2000). The role of national libraries in the digital age. *IFLA Journal*, \*26\*(4), 269-274.

Ruttenberg, C. H.-V. and J. (2021, 18 de febrero). Persistent identifiers connect a scholarly record with many versions. *Association of Research Libraries*. [https\://www\.arl.org/blog/persistent-identifiers-connect-a-scholarly-record-with-many-versions/](https://www.arl.org/blog/persistent-identifiers-connect-a-scholarly-record-with-many-versions/)

Sabor, J. E. (1957). *Manual de fuentes de información*. Kapelusz.

Sabor, J. E. (1991). La bibliotecología argentina. *Revista Argentina de Bibliotecología*, \*1\*(6).

Santamarina, S. (2025). Persistent identifiers: The Achilles' heel of Open Science. En *Conocimiento como bien común. Aportes desde América Latina y el Caribe a la ciencia abierta: Premio «Dominique Babini»* (pp. 253-286). CLACSO. [https\://doi.org/10.5281/zenodo.15803055](https://doi.org/10.5281/zenodo.15803055)

Sayão, L. F. (2007). Interoperabilidade das bibliotecas digitais: O papel dos sistemas de identificadores persistentes \- URN, PURL, DOI, Handle System, CrossRef e OpenURL. *Transinformação*, \*19\*(1), 65-82. [https\://doi.org/10.1590/S0103-37862007000100006](https://doi.org/10.1590/S0103-37862007000100006)

Segundo, W., Matas, L., Nóbrega, T., Filho, J. E. S., & Mena-Chalco, J. (2022). *dARK: A decentralized blockchain implementation of ARK Persistent Identifiers*. Zenodo. [https\://doi.org/10.5281/zenodo.7442743](https://doi.org/10.5281/zenodo.7442743)

Shafer, K., Weibel, S., Jul, E., & Fausey, J. (1996). Introduction to persistent uniform resource locators. En *INET'96 Conference Proceedings*. [http\://www\.isoc.org/inet96/proceedings/a4/a4\_1.htm](http://www.isoc.org/inet96/proceedings/a4/a4_1.htm)

Shanahan, H., & Bezuidenhout, L. (2022). Rethinking the A in FAIR data: Issues of data access and accessibility in research. *Frontiers in Research Metrics and Analytics*, \*7\*, 912456\. [https\://doi.org/10.3389/frma.2022.912456](https://doi.org/10.3389/frma.2022.912456)

Sicilia, M.-A., García-Barriocanal, E., Sánchez-Alonso, S., & Cuadrado, J.-J. (2019). Decentralized persistent identifiers: A basic model for immutable handlers. *Procedia Computer Science*, \*146\*, 123-130. [https\://doi.org/10.1016/j.procs.2019.01.087](https://doi.org/10.1016/j.procs.2019.01.087)

Sicilia, M.-A., & Lytras, M. D. (Eds.). (2009). *Metadata and semantics*. Springer.

Silvello, G. (2018). Theory and practice of data citation. *Journal of the Association for Information Science and Technology*, \*69\*(1), 6-20. [https\://doi.org/10.1002/asi.23917](https://doi.org/10.1002/asi.23917)

SISAC (1988). *Serial Item and Contribution Identifier* (SICI) specification.

SISAC (1995). *SICI adoption survey*.

Sompel, H. V. de, Klein, M., & Jones, S. M. (2016). *Persistent URIs must be used to be persistent* (arXiv:1602.09102). arXiv. [https\://doi.org/10.48550/arXiv.1602.09102](https://doi.org/10.48550/arXiv.1602.09102)

Soriano, E. (2004). *Bibliotecas nacionales de Iberoamérica: pasado, presente y futuro*. Arco/Libros.

Spinellis, D. (2005). Index-based persistent document identifiers. *Information Retrieval*, \*8\*(1), 5-24. [https\://doi.org/10.1023/B:INRT.0000048494.05013.6a](https://doi.org/10.1023/B:INRT.0000048494.05013.6a)

Suber, P., & Melero, R. (2015). *Acceso abierto*. CLACSO.

Sun, S., Lannom, L., & Boesch, B. (2003). *Handle System overview* (RFC 3650). RFC Editor. [https\://doi.org/10.17487/rfc3650](https://doi.org/10.17487/rfc3650)

Syed Hussein Alatas. (2000). Intellectual imperialism: Definition, traits, and problems. *Asian Journal of Social Science*, \*28\*(1), 23-45. [https\://doi.org/10.1163/030382400X00154](https://doi.org/10.1163/030382400X00154)

Sylvestre, G. (1987). *Directrices sobre bibliotecas nacionales*. UNESCO.

Teixeira Da Silva, J. A., & Nazarovets, M. (2023). Archiving website-based references in academic papers: Problems caused by reference rot, potential solutions and limitations. *Learned Publishing*, \*36\*(3), 477-487. [https\://doi.org/10.1002/leap.1560](https://doi.org/10.1002/leap.1560)

Thompson, H. S., & Tong, J. (2018). Can Common Crawl reliably track persistent identifier (PID) use over time. En *Companion of The Web Conference 2018* (pp. 1749-1755). Association for Computing Machinery. [https\://doi.org/10.1145/3184558.3191636](https://doi.org/10.1145/3184558.3191636)

Tykhonov, S. (s. f.-a). *Decentralized Identifiers (DIDs)*.

Tykhonov, S. (s. f.-b). *Pros and cons of Decentralized Identifiers (DIDs) in Dataverse*.

UNESCO. (1977). *La bibliografía nacional: función actual y evolución futura*. Congreso internacional sobre las bibliografías nacionales. UNESCO.

UNESCO. (1979). *Guidelines for the National Bibliographic Agency and the National Bibliography*. UNESCO.

UNESCO. (2022). *PIDs in developing countries: Challenges and opportunities*. UNESCO.

Wannenwetsch, O., & Majchrzak, T. A. (2016). On constructing persistent identifiers with persistent resolution targets. En *2016 Federated Conference on Computer Science and Information Systems (FedCSIS)* (pp. 1031-1040). IEEE. [https\://doi.org/10.15439/2016F87](https://doi.org/10.15439/2016F87)

Wilkinson, M. D., Dumontier, M., Aalbersberg, Ij. J., Appleton, G., Axton, M., Baak, A., Blomberg, N., Boiten, J.-W., da Silva Santos, L. B., Bourne, P. E., Bouwman, J., Brookes, A. J., Clark, T., Crosas, M., Dillo, I., Dumon, O., Edmunds, S., Evelo, C. T., Finkers, R., … Mons, B. (2016). The FAIR guiding principles for scientific data management and stewardship. *Scientific Data*, \*3\*(1), 160018\. [https\://doi.org/10.1038/sdata.2016.18](https://doi.org/10.1038/sdata.2016.18)

York, D. (2022, 23 de marzo). ¿Qué es Splinternet? *Internet Society*. [https\://www\.internetsociety.org/es/blog/2022/03/que-es-splinternet-y-por-que-debemos-prestarle-atencion/](https://www.internetsociety.org/es/blog/2022/03/que-es-splinternet-y-por-que-debemos-prestarle-atencion/)

Žumer, M. (2008). *Guidelines for national bibliographies in the electronic age*. IFLA. [https\://www\.ifap.ru/pr/2008/n080616b.pdf](https://www.ifap.ru/pr/2008/n080616b.pdf)

**Africa PID Alliance.** Coalición de organizaciones del continente africano con la misión de asegurar el futuro de la innovación, los conocimientos indígenas y el patrimonio cultural mediante el uso de identificadores persistentes.

**ALMASI (Aligning and Mutualizing Nonprofit Open Access Publishing Services Internationally).** Proyecto financiado por el programa Horizon Europe de la Unión Europea, iniciado en enero de 2025 y con una duración de tres años. Reúne a quince socios de África, América Latina y Europa con el objetivo de construir un ecosistema de comunicación académica sin ánimo de lucro, sostenible y alineado internacionalmente en el marco del Acceso Abierto Diamante. En el ámbito de los identificadores persistentes, el proyecto ha documentado que alrededor del 60% de las revistas de las regiones estudiadas utilizan DOI de Crossref, a menudo a través de intermediarios, y ha identificado la falta de financiación y las regulaciones cambiarias como obstáculos principales para una adopción más amplia de los PID.

**ARK (Archival Resource Key)**. Esquema de identificación gratuito, abierto y descentralizado diseñado para enfatizar la transparencia y la responsabilidad institucional, lo que permite la identificación de recursos físicos, digitales o intangibles.

**ARK-CAICYT.** Servicio desarrollado en Argentina que ofrece identificadores persistentes gratuitos basados en el estándar ARK para publicaciones científicas nacionales, utilizando el ISSN como autoridad de nominación.

**Bengaluru** Roadmap. Hoja de ruta y plan de acción producidos en la reunión global sobre Acceso Abierto Diamante celebrada en Bangalore, India, en diciembre de 2024\. Sitúa los identificadores persistentes y los metadatos como instrumentos de equidad en la infraestructura académica del futuro.

**BnF** (Bibliothèque nationale de France). Biblioteca nacional de Francia. Adoptó ARK en 2014 tras un análisis de requisitos que descartó los DOI por su dependencia de tarifas y los identificadores Handle y PURL por su dependencia de servicios externos.

**BnL** (Bibliothèque nationale de Luxembourg). Biblioteca nacional de Luxemburgo. Implementó el sistema [persist.lu](https://persist.lu/), basado en ARK, en julio de 2020\.

**California Digital Library (CDL).** Biblioteca digital del sistema de la Universidad de California. Opera el University of California Curation Center (UC3), que administra la infraestructura de ARK. Es una de las tres organizaciones gobernantes de ROR, junto con Crossref y DataCite, y tiene representación en los consejos de ambas organizaciones. Participó en la iniciativa Org ID que dio origen a ROR.

**CDOI (Chinese Digital Object Identifier).** Sistema de identificación persistente desarrollado por la Biblioteca Nacional de China. Se basa en el Handle System y reserva el prefijo 108 en Handle. Está orientado a los recursos de las bibliotecas públicas del país.

**CNRI (Corporation for National Research Initiatives).** Organización sin ánimo de lucro con sede en Reston, Virginia, Estados Unidos. Desarrolló el Handle System y administra su infraestructura técnica. Robert Kahn, uno de sus fundadores, presidió la DONA Foundation hasta julio de 2025, cuando pasó a Chair Emeritus. CNRI mantiene dos representantes en el consejo de la DONA Foundation.

**COAR (Confederation of Open Access Repositories).** Asociación internacional fundada en octubre de 2009 en Gante, Bélgica. Agrupa a más de 150 miembros y socios de todo el mundo, entre bibliotecas, universidades, instituciones de investigación y agencias de financiación. Su misión es facilitar una mayor visibilidad y aplicación de la investigación a través de una red global de repositorios de acceso abierto, basada en la interoperabilidad y la cooperación internacional. En el ámbito de los PID, COAR ha lanzado un grupo de trabajo sobre modelos de PID sostenibles e interoperables y ha promovido activamente la adopción de identificadores persistentes como condición para la interoperabilidad entre repositorios, en particular en América Latina a través de su colaboración con LA Referencia.

**CODATA (Committee on Data for Science and Technology).** Comité científico interdisciplinario del International Council for Science (ICSU), con sede en París. Su misión es fortalecer la ciencia internacional en beneficio de la sociedad mediante la promoción de una mejor gestión y uso de los datos científicos y técnicos. Trabaja para mejorar la calidad, fiabilidad, gestión y accesibilidad de los datos relevantes para todos los campos de la ciencia y la tecnología, y publica la revista Data Science Journal.

**ContentID.** Identificador interno especializado del sistema IPFS, utilizado para la distribución de contenido. Su gestión plantea problemas de responsabilidad sobre el contenido alojado por pasarelas comunitarias.

**Crossref.** Principal registrador de DOI para publicaciones académicas. Organización radicada en Estados Unidos y sujeta a las sanciones económicas de ese país, lo que restringe el acceso de instituciones de determinadas jurisdicciones.

**dARK (decentralized ARK).** Implementación descentralizada del estándar ARK que utiliza tecnología blockchain para eliminar la dependencia de servidores centrales y reducir puntos únicos de fallo.

**DataCite.** Organización internacional que promueve el uso de DOI para conjuntos de datos de investigación, lo que facilita su citación y reconocimiento como productos científicos legítimos.

**DGA (Data Governance Act)**. Reglamento de la Unión Europea aplicable desde el 24 de septiembre de 2023, que busca mejorar las condiciones para compartir datos en el mercado interior. Exige el uso de PID en los datos gubernamentales a partir de 2025\.

**DID (Decentralized Identifiers).** Identificadores basados en estándares de la W3C que permiten una identidad digital descentralizada y verificable sin necesidad de recurrir a autoridades de certificación centrales.

**DOCiD (Digital Object Container Identifier).** Sistema de identificación persistente diseñado específicamente para el contexto africano con el fin de empoderar a sus instituciones y garantizar el control local de sus datos.

**DOI (Digital Object Identifier).** Clave de base de datos comercial y el identificador más visible en el mundo académico, cuya persistencia depende de la actualización manual de registros por parte de los editores.

**DONA Foundation.** Fundación con sede en Ginebra que administra el Registro Global de Handle y asigna prefijos a las autoridades locales. Su consejo es designado y en 2025 pasó a estar presidido por Ed Pentz (Crossref).

**DOR (Digital Object Recognizer).** Sistema diseñado para facilitar la recuperación y citación de documentos, adaptado a las particularidades de la producción científica en países donde la adopción del DOI es limitada.

**Enlaces Rotos (Link Rot).** Fenómeno de inoperatividad de los enlaces web. Se estima que el 65% de los enlaces académicos publicados antes de 2010 ya no funcionan.

**EOSC (European Open Science Cloud).** Iniciativa de la Comisión Europea diseñada para crear un entorno digital federado, abierto y multidisciplinario para investigadores, académicos, innovadores y científicos ciudadanos europeos. Su objetivo central es facilitar el intercambio, el descubrimiento y la reutilización de datos, herramientas y servicios de investigación, y se articula como una «Web de datos y servicios FAIR». EOSC no reemplaza las infraestructuras existentes, sino que las conecta para reducir los silos y facilitar el intercambio de datos. Un hito clave de su desarrollo es el lanzamiento del EOSC EU Node, una puerta de acceso europea a recursos de investigación que abarca desde conjuntos de datos y capacidad de cómputo hasta herramientas analíticas basadas en inteligencia artificial.

**ePIC (Persistent Identifiers for eResearch).** Consorcio europeo fundado en 2009 para proporcionar servicios de identificación persistente basados en el Handle System a la comunidad de investigación.

**FORCE11 (Future of Research Communications and e-Scholarship)**. Comunidad de académicos, bibliotecarios, archivistas, editores y financiadores de la investigación que surgió de forma orgánica para facilitar el cambio hacia una mejor creación y compartición del conocimiento. Su misión es mejorar las prácticas de investigación apoyando innovaciones en las formas en que el conocimiento se crea y se comparte a través de disciplinas, comunidades, sectores y marcos temporales. FORCE11 no certifica ni respalda iniciativas externas, y no es una organización de defensa, sino un espacio para la movilización y armonización de iniciativas comunitarias. Entre sus contribuciones más influyentes se encuentran los principios FAIR y las declaraciones sobre citación de datos.

**FREYA (Connected Open Identifiers for Discovery, Access and Use of Research Resources)**. Proyecto financiado por el programa Horizonte 2020 de la Comisión Europea, con una duración de tres años, cuyo objetivo fue convertir los identificadores persistentes en un componente central de las e-infraestructuras de investigación europeas y globales. Su visión se articuló en tres pilares: el PID Graph, una red de sistemas de PID interconectados que sirve como base para una amplia gama de servicios; el PID Forum, un espacio de discusión y coordinación comunitaria; y el PID Commons, un conjunto de recursos y buenas prácticas. FREYA construyó sobre los proyectos predecesores THOR y ODIN, y produjo guías para la elección de identificadores persistentes, buenas prácticas para servicios de resolución y documentación sobre el panorama de servicios de PID.

**Handle System.** Infraestructura técnica descentralizada que proporciona un servicio de resolución de identificadores persistentes independiente de la ubicación física del recurso, y que sirve como base para el DOI.

**ICD-10 (International Classification of Diseases).** Sistema de codificación médica para diagnósticos desarrollado por la OMS que permite la estandarización de registros médicos a nivel mundial.

**IGSN (International Generic Sample Number).** Identificador persistente para muestras físicas utilizado en geociencias y biología para rastrear muestras desde la recolección hasta el almacenamiento y citación.

**ISCC (International Standard Content Code).** Código descentralizado generado a partir del contenido digital utilizando técnicas de hashing para verificar la autenticidad y detectar duplicados.

**ISBN (International Standard Book Number).** Estándar internacional para la identificación única de ediciones de libros específicas y su gestión en el comercio editorial.

**ISLRN (International Standard Language Resource Number).** Identificador único y persistente para recursos lingüísticos como corpus, léxicos y bases de datos de habla.

**ISNI (International Standard Name Identifier).** Identificador estándar ISO de 16 dígitos para identificar de forma única a creadores y entidades, incluyendo autores, artistas, editores e instituciones.

**ISSN (International Standard Serial Number).** Código de ocho dígitos para identificar publicaciones periódicas como revistas, periódicos y anuarios.

**ISSN-L (Linking ISSN).** Identificador introducido en 2007 que permite vincular distintos formatos de una misma publicación (impreso, en línea, CD-ROM) bajo una única referencia.

**LCCN (Library of Congress Control Number)**. Enlace persistente asignado por la Biblioteca del Congreso de Estados Unidos a registros bibliográficos y de autoridad en su catálogo.

**LEI (Legal Entity Identifier)**. Identificador de 20 caracteres para entidades legales basado en la norma ISO 17442, utilizado principalmente en transacciones financieras globales.

**Metaresolutor (ó metaresolvedor)** de identificador entrante para redirigir la solicitud al resolutor específico correspondiente.

**NAAN (Naming Authority Number).** Número de autoridad de nominación que identifica a la institución responsable de asignar ARK en un espacio de nombres determinado.

**OMIM (Online Mendelian Inheritance in Man).** Base de datos que cataloga genes y fenotipos humanos, asignando identificadores únicos para una referencia precisa en la literatura médica y genética.

**OpenAIRE (Open Access Infrastructure for Research in Europe).** Iniciativa sin ánimo de lucro y de base comunitaria, creada en 2009 y financiada por la Unión Europea, que da forma a las políticas, infraestructuras y servicios para la Ciencia Abierta en Europa y más allá. Proporciona infraestructura digital y servicios que apoyan la comunicación académica y promueven la ciencia abierta, haciendo la investigación más accesible, transparente y colaborativa. Entre sus servicios se incluyen el seguimiento del cumplimiento de los mandatos de acceso abierto de los financiadores, la agregación de metadatos de resultados de investigación y la monitorización de la ciencia abierta. Forma parte de la infraestructura central de EOSC.

**Open Citations.** Proyecto que publica datos abiertos de citas bibliográficas para hacer libremente accesible el conocimiento sobre las relaciones entre publicaciones científicas.

**ORCID (Open Researcher and Contributor ID).** Estándar de 16 dígitos que permite distinguir de forma única a investigadores y autores, resolviendo problemas de homonimia y cambios de nombre.

[**Perma.cc**](https://perma.cc/)**.** Servicio que captura y almacena copias de páginas web para prevenir enlaces rotos, asignándoles una URL accesible y persistente a largo plazo.

**PID Graph.** Visión de una red de conocimiento interconectada donde cada producto de investigación, persona e institución está vinculado mediante identificadores interoperables y metadatos abiertos.

**PIDINST (Persistent Identification of Instruments).** Identificadores únicos para instrumentos de investigación que permiten evaluar la calidad de los datos producidos y atribuir resultados al equipamiento generador.

**PURL (Persistent Uniform Resource Locator).** Sistema que utiliza redirecciones HTTP para actuar como enlaces permanentes, apuntando a un servicio de resolución en lugar de directamente a la ubicación del recurso.

**Q-PID (Quantum Persistent Identifier).** Identificador basado en el entrelazamiento cuántico propuesto por investigadores del MIT para resistir ataques informáticos futuros, incluidos los de computadoras cuánticas. Su implementación aún está en fases tempranas de desarrollo.

**RAiD (Research Activity Identifier).** Identificador único para actividades dinámicas de investigación (proyectos), que vincula todos los resultados asociados como artículos, datos y software.

**RDA (Research Data Alliance)**. Iniciativa comunitaria global lanzada en marzo de 2013 por la Comisión Europea, Estados Unidos, la Fundación de Ciencias de Estados Unidos y el gobierno de innovación de Australia. Su misión es construir los puentes sociales y técnicos que permitan a investigadores e innovadores compartir y reutilizar datos a través de tecnologías, disciplinas y países. La membresía individual es gratuita y abierta. En el ámbito de los identificadores persistentes, la RDA ha producido recomendaciones influyentes, entre ellas la Guía y Lista de Verificación para Estrategias Nacionales de PID, y alberga grupos de trabajo como el de Identificación Persistente de Instrumentos (PIDINST). Su gobernanza incluye un Consejo, un Consejo Asesor Técnico (TAB), un Consejo Asesor Organizacional (OAB) y un Consejo Asesor Regional (RAB). La Fundación RDA provee las operaciones centrales y la Asociación RDA AISBL apoya a la comunidad en Europa.

**ROR (Research Organization Registry).** Registro público y gratuito de identificadores abiertos para instituciones de investigación que facilita la desambiguación de afiliaciones institucionales.

**RRID (Research Resource Identifiers).** Identificadores para recursos de investigación biológica como anticuerpos y líneas celulares, diseñados para mejorar la transparencia y la reproducibilidad científica.

**The Scholarly Kitchen**. Blog independiente y moderado publicado por la Society for Scholarly Publishing (SSP) desde febrero de 2008\. Constituye un foro de opinión informada y comentario crítico sobre el ecosistema de la comunicación académica. Sus colaboradores habituales, denominados chefs, son profesionales de la publicación académica, bibliotecas, agencias gubernamentales y consultorías, y sus opiniones son personales y no representan a sus empleadores ni a la SSP. Los temas que aborda incluyen publicación académica, derechos de autor, acceso abierto, prácticas editoriales, biblioteconomía, financiación de la investigación y políticas científicas. Con más de 18.000 suscriptores a su alerta diaria y una audiencia en más de 180 países, se ha consolidado como una de las voces de referencia en el debate sobre el futuro de la comunicación académica, incluida la gobernanza de los identificadores persistentes.

**SICI (Serial Item and Contribution Identifier).** Identificador diseñado en la década de 1980 por el SISAC para artículos individuales dentro de publicaciones seriadas. Fue desplazado por el DOI hacia 2010, lo que ilustra un caso de obsolescencia por dinámica de mercado.

**SISAC (Serials Industry Systems Advisory Committee).** Comité que desarrolló el SICI en la década de 1980\.

**Soberanía Digital.** Capacidad de las instituciones o regiones para controlar su propia infraestructura de identificación y datos, garantizando que el acceso al conocimiento no dependa exclusivamente de actores externos.

**SWHID (Software Heritage Persistent Identifiers).** Identificadores para código fuente archivado que permiten una citación precisa y estable del software utilizando hashes de contenido.

**UniProt**. Base de datos comunitaria y abierta que asigna identificadores únicos a entradas de proteínas para biología molecular y bioinformática.

**URN:NBN (Uniform Resource Name: National Bibliography Number)**. Estándar utilizado por las bibliotecas nacionales europeas para asignar identificadores persistentes a sus colecciones digitales como un servicio público gratuito.

[^1]:  ttps://www\.pewresearch.org/data-labs/2024/05/17/when-online-content-disappears/

[^2]:  https\://mailarchive.ietf.org/arch/msg/rfc-interest/VSd665Y6Zb0TbC63TBfUieK25HY/

[^3]:  https\://mailarchive.ietf.org/arch/msg/rfc-interest/4hFTbvXW4B9lfzH2Y8srAKu6Was/

[^4]:  https\://www\.crossref.org/operations-and-sustainability/membership-operations/sanctions/

[^5]:  https\://coar-repositories.org/wp-content/uploads/2024/06/Latin-America-June-7-3.pdf

[^6]:  https\://coar-repositories.org/news-updates/persistent-identifiers-addressing-the-challenges-of-global-adoption/

[^7]:  https\://mundaneum.org/en/the-mundaneum/history/

[^8]:  https\://datatracker.ietf.org/doc/rfc3650/

[^9]:  https\://orcid.org

[^10]:  https\://www\.raid.org

[^11]:  [https\://www\.wacren.net](https://www.wacren.net)


[^12]:   [https\://www\.africapidalliance.org](https://www.africapidalliance.org)

[^13]:  La Ley 27.588 regula el acceso a obras para personas con discapacidad.

[^14]:  https\://www\.ifla.org/g/bibliography/national-bibliographic-register/

[^15]:  Andrey Vukolov. (2021, June 18). Openly reproducible Persistent Identifiers (PIDs) as a factor of FAIRness in data sharing practices. Zenodo. EOSC Symposium 2021\. [https\://doi.org/10.5281/zenodo.4980522](https://doi.org/10.5281/zenodo.4980522)

[^16]:  Vukolov, Andrey, et al. "dPIDs-the emerging persistent identification technology for FAIR and the digital era." 9th International Conference on Advances in Computation, Communications and Services.

    Macgregor, George, Lancho-Barrantes, Barbara S. and Pennington, Diane Rasmussen. "Measuring the Concept of PID Literacy: User Perceptions and Understanding of PIDs in Support of Open Scholarly Infrastructure" Open Information Science, vol. 7, no. 1, 2023, pp. 20220142\. [https\://doi.org/10.1515/opis-2022-0142](https://doi.org/10.1515/opis-2022-0142)

[^17]:  MIT Quantum Computing Lab (2023). *Quantum-resistant persistent identifiers*.


[^18]:  Decentraland (2025). [https\://www\.decentraland.org](https://www.decentraland.org)
