# El caso argentino: la Biblioteca Nacional y un identificador propio

Este capítulo aplica las preguntas del libro a un caso concreto. La Argentina no tiene un mecanismo claro para identificar y registrar su producción editorial digital. La Biblioteca Nacional Mariano Moreno (BNMM) tiene el mandato de compilar la bibliografía nacional, pero las herramientas legales y técnicas con las que cuenta fueron pensadas para el papel. El capítulo describe esa situación y presenta una propuesta: un sistema de identificación persistente basado en URN:NBN, administrado por la propia biblioteca.

## Bibliotecas nacionales y bibliografías nacionales

Las bibliotecas nacionales surgieron en Europa entre los siglos XVI y XIX, ligadas a las colecciones reales y a la formación de los Estados modernos. Rosa María Fernández de Zamora las define como las instituciones responsables de organizar, conservar y difundir el patrimonio bibliográfico y documental de una nación [@fernandezdezamora1986]. Maurice Line advirtió que no hay un modelo único: su definición depende del contexto político y cultural de cada país [@line1979]. Luisa Orera Orera resume sus funciones distintivas en tres: ser depositarias del patrimonio bibliográfico, coordinar el sistema bibliotecario y producir la bibliografía nacional [@orera1997].

En América Latina, las bibliotecas nacionales nacieron con los procesos de independencia y arrastran desde su origen tensiones entre la herencia colonial, los proyectos nacionales y la dependencia de modelos externos [@soriano2004]. Esas tensiones persisten en la debilidad institucional y en la insuficiencia presupuestaria.

La bibliografía nacional es el instrumento que registra la producción editorial de un país. Puede ser corriente, si registra lo que se publica a medida que aparece, o retrospectiva, si reconstruye lo publicado en el pasado [@gonzalez2011]. En general rige un criterio territorial: incluye lo publicado en el país, cualquiera sea la nacionalidad de los autores o la lengua. La IFLA la describe como un espejo de la cultura de un país, y aclara que debe incluir todos los tipos de publicaciones, aunque no necesariamente todas las publicaciones [@ifla2009].

La función se ejerce a través de una agencia bibliográfica nacional, que la IFLA define como la unidad responsable de preparar el registro bibliográfico completo y fidedigno de cada nueva publicación del país, según normas internacionales, y de publicarlo con el menor retraso posible [@ifla1979]. En la mayoría de los países, esa agencia es la biblioteca nacional.

## El depósito legal y su desfase

El depósito legal es la herramienta jurídica que permite a la biblioteca nacional reunir lo que se publica. Su eficacia depende de que la ley acompañe los cambios del ecosistema editorial [@fuentesromero2017]. La Conferencia Internacional sobre Servicios Bibliográficos Nacionales, celebrada en Copenhague en 1998, recomendó a los Estados revisar con urgencia su legislación de depósito y redactarla con una terminología amplia, capaz de abarcar todos los tipos de documentos existentes y los que pudieran desarrollarse [@ifla1998].

En la Argentina, el depósito legal está regulado por los artículos 57 a 64 de la Ley 11.723 y por el Decreto 41.223/1934. Establecen la obligación de depositar ejemplares de toda obra publicada, pero se refieren a obras impresas y no contemplan las publicaciones electrónicas. Esos artículos no se han modificado. La Disposición 8/2019 de la Dirección Nacional del Derecho de Autor reguló el registro y el depósito de obras nativas digitales y de ediciones bajo demanda, pero su rango es inferior al de una ley y su cumplimiento depende, en la práctica, de la voluntad de los editores. Cuando una obra se publica a la vez en papel y en digital, el depósito de la versión digital es optativo.

## El ISBN en manos privadas

El ISBN, el identificador normalizado del libro, lo administra en la Argentina la Cámara Argentina del Libro (CAL), una asociación gremial empresaria sin fines de lucro, que tiene a su cargo la agencia nacional desde 1982 [@cal2025]. Su base de datos se arma con los formularios que completan editores y autores. Según la propia institución, no está obligada a producir registros oficiales ni a cumplir el nivel más alto de descripción, y su fuerte son los libros impresos.

El diagnóstico de la BNMM resume la situación con una imagen: si la red del depósito legal deja pasar muchas obras sin registrar, a la del ISBN le ocurre otro tanto [@bnmm2020]. Tres actores deberían coordinarse, la Biblioteca Nacional, la Dirección Nacional del Derecho de Autor y la CAL, y esa coordinación no ha funcionado. Para las publicaciones periódicas, la biblioteca recurre a la Bibliografía Nacional de Publicaciones Periódicas Argentinas Registradas con ISSN (BINPAR).

Desde 2020, la BNMM lleva adelante un proyecto para reconstruir la bibliografía nacional retrospectiva e identificar a las autoras y los autores nacidos en el país [@bnmm2020]. El obstáculo estructural sigue siendo el mismo: la producción digital y la que circula fuera de los canales comerciales quedan fuera del registro.

## Una deuda antigua

La deuda tiene historia. Josefa Emilia Sabor advertía en 1957 que la bibliografía argentina había comenzado tarde, a mediados del siglo XIX, con trabajos de gran rigor, pero que el siglo XX había marcado un descenso notable. No se había compilado una bibliografía retrospectiva completa, y el único representante de la bibliografía corriente, el *Boletín Bibliográfico Nacional*, no la reunía en su totalidad [@sabor1957]. Sabor concluía que el país tenía dos tareas pendientes: compilar la bibliografía retrospectiva y mantener al día una bibliografía periódica completa y técnicamente rigurosa. En 1991 volvió sobre el tema y señaló, entre otras causas, la falta de un liderazgo profesional con peso suficiente ante los poderes públicos [@sabor1991]. En 2004, Romanos de Tiratel resumió la situación en el título de su ponencia ante la IFLA: la bibliografía nacional argentina es «una deuda pendiente» [@romanosdetiratel2004].

## El panorama internacional

El National Bibliographic Register de la IFLA permite comparar la situación argentina con la de otros países [@ifla2021]. Su versión de 2021 reúne datos de 48 bibliografías nacionales y muestra que la inclusión de recursos digitales todavía es incipiente:

- Los libros impresos están en todas las bibliografías relevadas; las publicaciones seriadas impresas, en 42.
- Solo 13 de las 48 bibliografías declaran criterios de selección para recursos digitales.
- En la mayoría de los casos, la bibliografía nacional se construye con los materiales del depósito legal.

Las bibliotecas nacionales que lograron incorporar los recursos digitales a sus bibliografías desarrollaron infraestructuras de identificación persistente. El URN:NBN, presentado en el capítulo 4, es la herramienta que adoptaron trece bibliotecas nacionales europeas.

## La propuesta: URN:NBN con CZIDLO

Este capítulo sostiene que la Biblioteca Nacional debería desarrollar su propio sistema de identificación persistente basado en URN:NBN. El URN:NBN ofrece cuatro ventajas para la biblioteca:

- **Persistencia institucional.** A diferencia del ISBN, lo administra la propia biblioteca nacional.
- **Resolución en línea.** Está diseñado para resolverse a una dirección web vigente.
- **Cobertura amplia.** Puede asignarse a recursos para los que el ISBN o el ISSN no se aplican [@hakala2018].
- **Gratuidad.** El espacio de nombres está disponible sin costo para las bibliotecas nacionales.

Para implementarlo hace falta un software de asignación y resolución. Existe uno probado: CZIDLO (CZech IDentification and LOcalization tool), desarrollado por la Biblioteca Nacional de la República Checa entre 2011 y 2012, con financiamiento del Ministerio de Cultura [@czidlo2025]. Sus características principales son estas:

- **Licencia libre:** GNU GPL v3.
- **Arquitectura:** una API central, un proveedor OAI-PMH opcional, un módulo de administración separado y una interfaz web.
- **Tecnología:** Java, Spring y GWT, con PostgreSQL como base de datos y Elasticsearch para búsquedas y estadísticas.
- **Funciones:** asignación de URN:NBN por API o de forma manual, gestión de metadatos y de direcciones, resolución del identificador a la dirección vigente, cuentas de usuario con permisos y recolección masiva de registros por OAI-PMH.

CZIDLO funciona en la República Checa desde hace más de una década. Según datos de 2020, tenía 64 registradores y más de 325 000 registros activos, y desde entonces se actualizó hasta la versión 4.6. Para la Biblioteca Nacional argentina, su adopción ofrecería un costo bajo, por ser software libre; madurez probada; posibilidad de adaptación; control completo de la infraestructura; y una comunidad de práctica con otras bibliotecas que usan URN:NBN.

## Los desafíos

La propuesta enfrenta obstáculos concretos: resistencias institucionales, una normativa de depósito legal desactualizada, la capacidad técnica que exige operar el servicio y la sostenibilidad de su financiamiento. Ninguno es técnico en sentido estricto. Todos requieren voluntad política, coordinación entre instituciones y un compromiso sostenido con la preservación del patrimonio.

## Lo que deja este caso

El caso argentino reúne en pequeño todas las tensiones del libro. Una función pública, la bibliografía nacional, depende de un identificador administrado por una entidad privada y de una ley pensada para el papel. La alternativa existe, es libre y está probada. Lo que falta no es tecnología, sino una institución dispuesta a sostenerla.

Con este caso termina el recorrido histórico. El epílogo mira hacia adelante: qué intentos existen para unificar la resolución de identificadores y qué agenda propone la comunidad del acceso abierto para la próxima década.
