# La web de los noventa: la fragilidad del enlace

La web prometió acceso universal y trajo, al mismo tiempo, una fragilidad inesperada. Un documento publicado en un servidor se volvía accesible para cualquiera con una conexión, pero la dirección que llevaba hasta él podía dejar de funcionar en cualquier momento. Este capítulo explica por qué ocurre eso y cómo respondieron los primeros sistemas pensados para resolverlo: el Handle System y los PURL.

## Por qué se rompen los enlaces

Una URL (Uniform Resource Locator) es una dirección: indica en qué servidor y en qué ruta está un recurso. No dice qué es el recurso, sino dónde se lo encuentra hoy. Por eso basta un cambio cualquiera para que deje de servir: la institución rediseña su sitio, migra a otra plataforma, cambia de dominio, reorganiza sus carpetas o, simplemente, deja de pagar el servidor.

El problema no es menor ni pertenece al pasado. Un estudio del Pew Research Center publicado en 2024 encontró que más de un tercio de las páginas web que existían en 2013 ya no estaban disponibles una década después [@pew2024]. Para la comunicación científica, esto significa citas que llevan a ninguna parte y referencias que ya no permiten verificar lo que se afirma.

La arquitectura de la web distingue dos funciones que en la práctica suelen confundirse. Un URI (Uniform Resource Identifier) es cualquier cadena que identifica un recurso [@bernerslee2005]. Una URL es un URI que, además, dice cómo llegar a él. Un URN (Uniform Resource Name) es un URI que nombra un recurso con independencia de dónde esté. La pregunta de los años noventa fue cómo tener nombres estables, del tipo URN, que pudieran convertirse en cada momento en direcciones vigentes, del tipo URL.

## La respuesta común: un nivel intermedio

Todas las soluciones de esa década comparten una idea: interponer un nivel intermedio entre el nombre y la dirección. El documento recibe un identificador que no cambia. Un servicio, llamado **resolutor**, mantiene un registro que asocia ese identificador con la dirección actual del documento. Quien consulta el identificador llega al resolutor, y el resolutor lo redirige al lugar donde el documento está hoy.

El mecanismo tiene una consecuencia que conviene subrayar desde ahora, porque recorre todo el libro: **la persistencia depende de que alguien actualice el registro.** Si el documento se muda y nadie avisa al resolutor, el identificador lleva a una dirección muerta, igual que una URL común. El nivel intermedio no elimina el trabajo de mantenimiento; lo concentra en un lugar donde puede hacerse.

## El Handle System

El Handle System nació de un marco conceptual para servicios distribuidos de objetos digitales, propuesto por Robert Kahn y Robert Wilensky en 1995 [@kahn1995]. Lo desarrolló la Corporation for National Research Initiatives (CNRI), en Estados Unidos, y su descripción técnica se publicó como RFC 3650 en 2003 [@sun2003].

Un handle tiene dos partes separadas por una barra: un prefijo, que identifica a la institución que administra el espacio de nombres, y un sufijo, que identifica al objeto dentro de ese espacio. Por ejemplo, en `20.500.12345/abcd` el prefijo es `20.500.12345`.

El diseño es descentralizado en un sentido preciso: cada institución gestiona sus propios handles. Pero hay un registro global que asigna los prefijos, y quien lo administra tiene un lugar central en el sistema. Hoy ese registro, el Global Handle Registry, está a cargo de la DONA Foundation, con sede en Ginebra [@dona2025]. Esa combinación de gestión local y raíz central reaparecerá en los capítulos sobre gobernanza.

El Handle System tuvo una adopción amplia en el mundo de los repositorios. La mayoría de los repositorios construidos con el software DSpace usan handles para identificar sus objetos [@sayao2007]. Y, sobre todo, el Handle System es la infraestructura sobre la que se construyó el DOI, tema del capítulo siguiente.

## Los PURL

Los PURL (Persistent Uniform Resource Locators) fueron desarrollados por OCLC y presentados en 1996 [@shafer1996]. Su idea es más simple que la del Handle System: un PURL es una URL común que, en lugar de apuntar al recurso, apunta a un servidor de resolución, y ese servidor redirige a la dirección vigente mediante el mecanismo normal de redirección de la web. No requiere software especial del lado de quien consulta.

La historia de los PURL ofrece el primer ejemplo claro de la fragilidad institucional de estos sistemas. Entre 2015 y 2016, la administración del servicio pasó de OCLC al Internet Archive [@internetarchive2016]. Los identificadores siguieron funcionando, pero solo porque otra institución aceptó hacerse cargo. Si nadie lo hubiera hecho, todos los PURL emitidos durante dos décadas habrían quedado sin resolutor.

## Lo que deja esta etapa

Los sistemas de los años noventa resolvieron el problema técnico de separar el nombre de la dirección. Pero dejaron a la vista el problema que el capítulo anterior ya anticipaba: un identificador persiste mientras exista una institución que mantenga el registro y una comunidad que lo use. El nivel intermedio desplaza la fragilidad de la URL hacia el resolutor y hacia quien lo sostiene.

La pregunta siguiente es quién iba a sostener esos resolutores, y con qué intereses. La respuesta que dominó la comunicación científica vino de la industria editorial.
