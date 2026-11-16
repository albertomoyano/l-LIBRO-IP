# Anexo 2. Guía práctica para el flujo editorial

Este anexo traduce las ideas del libro a decisiones y controles concretos del trabajo editorial. Está pensado para consultarse durante la producción de un libro o de un número de revista. No reemplaza las instrucciones de cada agencia de registro, que cambian con el tiempo y deben consultarse en sus fuentes oficiales.

## Antes de publicar: elegir

Elegir un identificador es elegir de quién depender. Conviene responder estas preguntas antes de asignar ninguno:

- **¿Qué se va a identificar?** El libro completo, cada capítulo, cada artículo, los datos asociados.
- **¿Quién va a mantener los registros?** Todo identificador exige actualizar su destino cuando el contenido cambia de lugar. Hay que saber quién lo hará, y durante cuánto tiempo.
- **¿Cuánto cuesta, y durante cuánto tiempo?** Las cuotas de membresía y las tarifas por registro son recurrentes.
- **¿Bajo qué jurisdicción opera el servicio?** Las sanciones y las políticas del país donde está radicado el servicio pueden afectar el acceso.
- **¿Hay una alternativa pública disponible?** Un servicio nacional, como ARK-CAICYT en la Argentina, o un repositorio institucional con sus propios identificadores.

## Libros

- **ISBN por formato.** Cada formato de una edición lleva su propio ISBN: el impreso, el PDF y el EPUB. Una nueva edición lleva números nuevos.
- **DOI por libro y por capítulo.** Si se usa DOI, puede asignarse al libro completo y también a cada capítulo, lo que permite citar y medir los capítulos por separado.
- **Coherencia de metadatos.** Título, autores, fecha y editorial deben coincidir en todos los registros: el de la agencia del ISBN, el depósito del DOI, el catálogo y el propio libro.

## Autoría y afiliación

- **ORCID verificado.** Pedir a cada autor su ORCID y comprobar en `orcid.org` que el registro corresponde a esa persona. Un dígito equivocado lleva a otro investigador.
- **ROR de las instituciones.** Registrar la afiliación con su identificador ROR, además del nombre, para que no dependa de cómo se escribió.
- **Una sola forma por persona.** El nombre del autor debe escribirse igual en toda la obra y en todos los metadatos.

## Referencias bibliográficas

El aparato de referencias es el lugar donde los identificadores se ponen a prueba. Para el corrector, cada identificador de una referencia es un dato que se verifica, no un adorno:

- **Forma de enlace.** El DOI se escribe como enlace completo: `https://doi.org/10.xxxx/xxxxx`.
- **Que resuelva.** Cada DOI, ARK o handle de la lista de referencias debe llevar a algún lugar.
- **Que lleve a la obra citada.** No basta con que resuelva: tiene que llevar al trabajo que la referencia describe. Un error en un dígito puede llevar a otro artículo.
- **Que exista.** Las referencias generadas o completadas con herramientas automáticas, incluida la inteligencia artificial, pueden contener identificadores inventados con forma correcta. Toda referencia se coteja con su fuente.
- **Coherencia con el texto.** Cada cita del texto debe tener su referencia, y cada referencia, al menos una cita.

## En el marcado

Si la producción pasa por XML, los identificadores tienen elementos propios. En JATS, por ejemplo:

- El DOI de una publicación o de una referencia va en `<pub-id pub-id-type="doi">`.
- El ORCID de un autor va en `<contrib-id contrib-id-type="orcid">`.
- El ROR de una institución va en `<institution-id institution-id-type="ror">`.

Marcar los identificadores en sus elementos, y no solo como texto, permite que los sistemas de indexación los lean y que el PID Graph conecte la publicación con sus autores, sus instituciones y sus referencias.

## Después de publicar: mantener

- **Cada mudanza obliga a actualizar.** Un cambio de plataforma, de dominio o de sistema de gestión de la revista exige actualizar el destino de todos los identificadores asignados. Conviene planificarlo como parte de la migración.
- **Controles periódicos.** Revisar cada tanto que los identificadores propios sigan resolviendo y lleven al contenido correcto.
- **Preservar el objeto.** Un identificador no preserva nada: si el contenido desaparece, el identificador lleva a un error. La identificación tiene que ir acompañada de una política de preservación.

## Lista de control

- Se decidió qué identificar, con qué esquema y quién mantiene los registros.
- Cada formato del libro tiene su ISBN.
- Los ORCID de los autores están verificados.
- Las afiliaciones llevan su ROR.
- Todos los identificadores de las referencias resuelven y llevan a la obra citada.
- Los identificadores están marcados en sus elementos en el XML.
- Los metadatos coinciden en todos los registros.
- Hay un plan para actualizar los registros si cambia la plataforma.
