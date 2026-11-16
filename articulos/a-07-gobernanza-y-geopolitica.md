Los capítulos anteriores mostraron que la persistencia de un identificador depende de instituciones. Este capítulo pregunta por esas instituciones: quién las gobierna, bajo qué leyes operan y a qué riesgos están expuestas. La respuesta muestra que la infraestructura de identificadores no es un conjunto de sistemas técnicos independientes, sino una red de organizaciones y personas concentrada en el Norte Global.

## El contrato social del identificador

Un identificador persistente es, ante todo, una promesa: el objeto que nombra podrá encontrarse, citarse y recuperarse en el futuro, aunque cambien la tecnología, la institución o la ubicación. Esa promesa puede describirse como un contrato social. Quien ofrece un servicio de identificadores asume, explícita o implícitamente, una serie de compromisos:

- Se presenta como responsable social, política, legal y técnica del servicio.
- Elige los algoritmos y la infraestructura, y define una política sobre ellos.
- Responde por cada acto de resolución: cada vez que un identificador lleva a un objeto.
- Promete aplicar a largo plazo un conjunto conocido de reglas, públicas o no, sobre cómo se forman y se resuelven los identificadores.
- Afirma que podrá mantener la persistencia y la estabilidad del servicio sin un final previsible.

Ningún código asegura por sí mismo esos compromisos. Los asegura, o no, la institución que los asume y el marco político en el que opera.

## Sanciones y jurisdicción

Crossref, el principal registrador de DOI de la comunicación científica, es una organización radicada en Estados Unidos y está sujeta a sus leyes. Su política de membresía establece que no puede aceptar solicitudes de organizaciones sujetas a sanciones de Estados Unidos, el Reino Unido o la Unión Europea, ni de organizaciones que formen parte del gobierno ruso. Tampoco acepta organizaciones ubicadas en las regiones en disputa de Crimea, Donetsk, Jersón, Lugansk y Zaporiyia, y somete a revisiones adicionales las solicitudes de Rusia y Bielorrusia [@crossref2025].

En la práctica, una institución de un país sancionado no puede obtener DOI a través de Crossref. Sus trabajos quedan fuera del principal circuito de identificación y citación por razones geopolíticas, ajenas a su calidad científica. Angela Okune y Leslie Chan describen el gobierno del DOI como centralizado, comercial y geopolíticamente sesgado [@okune2023]: una infraestructura diseñada en el Norte y para el Norte, donde las necesidades del Sur son, en el mejor de los casos, secundarias.

La exposición es también política en un sentido más inmediato. Una infraestructura radicada en un país depende de las decisiones de su gobierno. En Estados Unidos, la orden ejecutiva 14303, *Restoring Gold Standard Science*, del 23 de mayo de 2025, ordenó a las agencias federales revisar y, cuando fuera necesario, modificar o dejar sin efecto las políticas de integridad científica adoptadas entre 2021 y 2025 [@whitehouse2025]. Peter Suber documentó las acciones de la administración Trump en materia de ciencia abierta durante su primer mandato y continúa haciéndolo durante el segundo [@suber2025]. Un cambio de administración, una orden ejecutiva o una sanción pueden alterar las condiciones de acceso a una infraestructura que el resto del mundo usa como si fuera neutral.

## Quién decide: los consejos de gobierno

Las páginas de gobierno de Crossref, DataCite, la DOI Foundation, la DONA Foundation, ORCID y ROR permiten reconstruir quién ocupa los puestos de decisión. El cuadro que sigue describe la situación a la fecha de corte de este libro, el 16 de noviembre de 2026, y cambiará con cada renovación de los consejos.

- **Crossref** tiene un consejo que eligen sus miembros y que se renueva parcialmente cada año. Lo integran representantes de editoriales comerciales, sociedades científicas, agencias de financiación y bibliotecas, entre ellas la California Digital Library. En marzo de 2026 se incorporó Oscar Donde, del Pan Africa Science Journal, el cambio reciente más visible en una composición dominada por actores del Norte Global.
- **DataCite** se gobierna por sus miembros y un consejo ejecutivo de doce personas. La presencia de instituciones africanas y latinoamericanas es mayor que en Crossref; entre ellas, la Universidad Nacional de Rosario. Su director ejecutivo, Matt Buys, ocupa además un puesto en el consejo de la DOI Foundation.
- **La DOI Foundation** tiene un consejo integrado por organizaciones, no por personas a título individual: sus agencias de registro y miembros, entre ellos Crossref y DataCite. Las principales agencias son, a la vez, miembros del consejo que las regula.
- **La DONA Foundation**, con sede en Ginebra, administra el Global Handle Registry. En julio de 2025, Robert Kahn (CNRI) pasó a presidente emérito y Ed Pentz (Crossref) fue elegido presidente.
- **ORCID** tiene un consejo con mayor presencia del Sur Global que el de Crossref, aunque la presidencia y los puestos clave siguen en instituciones del Norte.
- **ROR** no tiene consejo propio: lo operan la California Digital Library, Crossref y DataCite. Quienes gobiernan esas organizaciones gobiernan ROR.

## Las mismas personas, los mismos nodos

El cruce de los consejos muestra un patrón. Ed Pentz, de Crossref, ocupa puestos en Crossref, la DOI Foundation y la DONA Foundation, y presidió ORCID en sus primeros años. Matt Buys dirige DataCite y forma parte del consejo de la DOI Foundation. John Chodacki, de la California Digital Library, representó a su institución ante Crossref y DataCite, participó en la iniciativa que dio origen a ROR y encabezó la transición de ARK hacia *ARKs in the Open*.

Entre las organizaciones, la California Digital Library es el nodo más conectado: es una de las tres que operan ROR, tiene representación en Crossref y DataCite y administró durante dos décadas la infraestructura de ARK. Eso matiza la lectura del ARK como alternativa soberana: su especificación y su gobierno global se apoyan en instituciones vinculadas con las que gobiernan el ecosistema del DOI. La misma institución, por otra parte, adhirió en 2025 a la Declaración de Barcelona sobre información de investigación abierta [@barcelona2024], que promueve metadatos abiertos frente a su privatización.

Del mapa se desprenden tres observaciones:

1. **Concentración de personas.** Un número reducido de nombres se repite de un consejo a otro. No es un detalle administrativo: es la estructura del gobierno.
2. **Arquitectura en capas.** ROR depende de Crossref y DataCite, que integran la DOI Foundation, que a su vez opera dentro del Handle System administrado por DONA. Las decisiones sobre organizaciones, objetos y resolución pasan por las mismas manos.
3. **Distribución geográfica.** La presidencia, la tesorería y la secretaría de estas organizaciones están en manos de personas radicadas en Estados Unidos y Europa. La representación del Sur Global existe, pero no llega a los puestos de dirección.

La consecuencia para las iniciativas del capítulo anterior es directa. ARK-CAICYT, dARK, PIDsLink y DOCiD pueden construir infraestructuras propias, pero las reglas de interoperabilidad, los estándares de metadatos y las políticas de resolución con las que deben conectarse se deciden en foros donde el Sur Global es minoritario.

## Reproducir o confiar: el problema de la verificación

Hay otra forma de mirar la centralización, que viene de la relación entre un identificador y los datos que identifica [@vukolov2021]. En el modelo dominante, el identificador surge de una base de datos: el operador lo asigna y es el único responsable de que corresponda al objeto correcto. Ni el resolutor ni el usuario pueden comprobarlo por sí mismos; solo pueden confiar en el operador.

Ese modelo funciona mientras la confianza se apoya en la reputación, como en la comunidad científica. Pero entra en tensión con un principio de la ciencia: la verificación independiente. Un identificador que se calcula a partir del contenido, como los que presentó el capítulo 5, permite que cualquiera compruebe que el objeto recibido es el que el identificador nombra [@vukolov2024]. La pregunta de fondo es si la resolución debe poder reproducirse y verificarse, o si debe quedar delegada en el operador como parte del contrato social. La primera opción distribuye la responsabilidad entre los usuarios; la segunda la concentra en quien controla el registro.

## Datos sensibles y la inflación de la responsabilidad

Un problema relacionado aparece con los llamados datos sensibles: los que una política institucional, un acuerdo de confidencialidad o una restricción gubernamental declaran cerrados. Lo habitual es que los datos queden ocultos y los metadatos sigan siendo visibles. Pero las categorías de lo sensible tienden a expandirse. Primero se protegen los datos; después, el hecho mismo de que existan; después, los metadatos que los describen y todo lo vinculado con ellos.

Ese fenómeno puede llamarse inflación de la responsabilidad. Quien sabe que ciertos datos existen, o que podrían declararse sensibles, puede quedar implícitamente obligado a guardar ese conocimiento, y cualquier operación sobre los metadatos vinculados puede leerse como asumir una responsabilidad legal. Para los identificadores, la consecuencia es concreta: un identificador asociado a metadatos de datos sensibles puede ser aceptable en una jurisdicción e inaceptable en otra al mismo tiempo. El efecto fragmenta el ecosistema y crea zonas privilegiadas a las que solo algunos acceden.

## La fragilidad física

La persistencia tiene también una dimensión material. Un DOI o un ARK son solo una cadena de caracteres si el resolutor que los procesa no tiene electricidad o si el servidor que guarda los registros quedó dañado. Los centros de datos que sostienen la infraestructura digital están expuestos a eventos climáticos extremos, a fallas de las redes eléctricas y, cada vez más, a conflictos armados que los tratan como infraestructura crítica.

Un sistema que concentra sus resolutores y registros en pocos lugares concentra también su riesgo. La lógica que guió el diseño original de Internet, la distribución de nodos con energía y refrigeración independientes, debería aplicarse a la infraestructura de identificadores: resolutores en varias regiones y copias de los registros en jurisdicciones distintas. En un mundo donde la infraestructura digital es un objetivo, la distribución geográfica y la redundancia dejan de ser una opción de diseño y pasan a ser una condición de continuidad.

## Lo que deja esta etapa

El gobierno de la identificación persistente no es neutral ni disperso. Está concentrado en pocas organizaciones y personas, sometido a la jurisdicción de pocos países y apoyado en una infraestructura física frágil. Cualquier estrategia de persistencia, para una editorial, una biblioteca o un país, tiene que contar con esas condiciones.

El capítulo siguiente lleva esa pregunta a un caso concreto: la Argentina, su biblioteca nacional y la posibilidad de un identificador persistente propio.
