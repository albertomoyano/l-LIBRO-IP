# Epílogo. Horizontes

El recorrido de este libro termina en un ecosistema diverso, desigual y concentrado. Este epílogo no intenta predecir su futuro, porque la historia de la tecnología está llena de pronósticos fallidos. Se limita a señalar tres direcciones en las que el ecosistema ya se está moviendo y las preguntas que cada una deja abiertas: los intentos de unificar la resolución, la agenda del acceso abierto diamante y el lugar de la inteligencia artificial.

## Unificar la resolución: los metaresolvedores

Con decenas de esquemas en uso, saber qué resolutor corresponde a cada identificador ya es un problema para una persona, y lo es mucho más para un sistema automatizado que procesa miles de identificadores de tipos distintos. Los metaresolvedores son la respuesta a ese problema.

Un metaresolvedor es un servicio web que reconoce en un identificador la información suficiente para saber qué sistema debe resolverlo y redirigir la consulta al resolutor correspondiente [@juty2020]. Si recibe un DOI, lo envía a `doi.org`; si recibe un ARK, al resolutor ARK; si recibe un URN:NBN, al de la biblioteca nacional que lo asignó. Para hacerlo, mantiene un registro de qué autoridades corresponden a cada esquema.

La idea no es nueva. En el dominio biomédico, Identifiers.org y N2T.net redirigen identificadores de cientos de bases de datos a sus fuentes [@juty2020]. Entre 2009 y 2011, el proyecto PersID, financiado por Knowledge Exchange, buscó una infraestructura con un servidor central que conectara los resolutores de los países participantes; no se consolidó como servicio permanente, pero sentó bases para la cooperación posterior [@knowledgeexchange2015].

El intento más ambicioso es el PID Meta Resolver (PIDMR) de la European Open Science Cloud (EOSC), desarrollado en el proyecto FAIRCORE4EOSC [@bingert2024]. Recibe un identificador, reconoce a qué sistema corresponde, lo resuelve, valida el proveedor e integra información adicional. Es extensible, para que nuevos proveedores registren sus servicios, y ofrece una interfaz para personas y una API para procesos automatizados.

Los metaresolvedores tienen límites claros:

- **Dependen de un registro activo.** Solo resuelven los esquemas que conocen. Un esquema nuevo que no se registra queda afuera, y el metaresolvedor reproduce a otra escala el problema que quería resolver.
- **Trasladan el punto único de falla.** Un metaresolvedor centralizado no elimina la dependencia de un servidor: la sube un nivel.
- **Tienen su propio gobierno.** ¿Quién decide qué esquemas se incluyen y con qué criterios? En el caso del PIDMR, el gobierno está ligado a la EOSC y a las prioridades de la política científica europea, lo que plantea dudas sobre su capacidad para integrar sistemas de otras regiones.

Un metaresolvedor puede ocultar la fragmentación del ecosistema, pero no la resuelve. Tampoco garantiza que el objeto identificado siga existiendo ni que sus metadatos sean correctos.

## La agenda del acceso abierto diamante

La reunión global sobre acceso abierto diamante celebrada en Bengaluru, India, produjo una hoja de ruta y un plan de acción que colocan a los identificadores persistentes en el centro de la infraestructura académica [@bengaluru2026]. El documento los presenta como instrumentos de equidad, y sostiene que eliminar los muros de pago no alcanza si la investigación no puede encontrarse, indexarse ni conectarse a escala global.

La hoja de ruta propone cuatro líneas de acción con consecuencias directas para los identificadores:

1. **Infraestructura pública, integrada y resiliente.** Infraestructuras abiertas, gobernadas por la comunidad y descentralizadas, protegidas de la apropiación comercial, con ecosistemas de identificadores, preservación a largo plazo y copias en varias jurisdicciones.
2. **Metadatos abiertos y multilingües como bien público.** Estándares compartidos, interoperabilidad semántica y vocabularios controlados, con metadatos protegidos de la explotación comercial.
3. **Coordinación de capacidades.** Centros regionales que ofrezcan servicios compartidos, formación y asistencia técnica, para que revistas y plataformas cumplan los estándares de interoperabilidad sin quedar excluidas.
4. **Flujos de trabajo interoperables.** Circuitos de publicación, revisión y curaduría que permitan seguir las versiones de un trabajo entre plataformas.

La hoja de ruta reconoce explícitamente la fragilidad geopolítica que describió el capítulo 7: pide infraestructuras resistentes a la inestabilidad política, con copias en distintas jurisdicciones. Las iniciativas del capítulo 6, como ARK-CAICYT, dARK y PIDsLink, encuentran en ella un marco para proyectarse.

## La inteligencia artificial

La inteligencia artificial puede automatizar tareas que hoy se hacen a mano: completar metadatos a partir del texto completo, detectar enlaces rotos, sugerir vínculos entre identificadores. Para el PID Graph, eso podría significar conexiones que de otro modo nunca se harían.

Pero la automatización tiene riesgos. Una asignación automática sin supervisión puede producir errores difíciles de corregir; los modelos pueden reproducir los sesgos de sus datos de entrenamiento; y los procesos automatizados son más difíciles de auditar. La hoja de ruta de Bengaluru propone tratar las tecnologías emergentes, incluida la inteligencia artificial, como sistemas habilitantes y gobernados por la comunidad, que reduzcan las barreras de participación en lugar de levantarlas [@bengaluru2026].

## La tesis, otra vez

Si algo queda claro después de este recorrido, es que un identificador persistente no es una línea de código. Es un acuerdo. Persiste en la medida en que la comunidad que lo usa lo reconoce, la institución que lo administra lo mantiene y el marco político que lo regula lo protege. Así fue con los nombres de las plantas, con las fichas de Otlet, con el ISBN, el DOI y el ARK, y así será con lo que venga.

Esa tesis tiene una consecuencia práctica para quien edita. Elegir un identificador es elegir de quién depender. Asignarlo es asumir un compromiso de mantenimiento. Y la persistencia del conocimiento que se publica no se gana con tecnología, sino con instituciones y comunidades que la sostengan. Construirlas, con más apertura, distribución y equidad que las actuales, es una tarea colectiva que excede a cualquier editorial, pero que ninguna puede delegar por completo.
