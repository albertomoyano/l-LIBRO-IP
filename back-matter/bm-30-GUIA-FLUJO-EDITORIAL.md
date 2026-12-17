Este anexo traduce las ideas del libro a decisiones y controles concretos del trabajo editorial. Reúne lo que vale para cualquier publicación; los dos anexos siguientes tratan lo específico de los libros y de las revistas. Está pensado para consultarse durante la producción. No reemplaza las instrucciones de cada agencia de registro, que cambian con el tiempo y deben consultarse en sus fuentes oficiales.

## Antes de publicar: elegir

Elegir un identificador es elegir de quién depender. Conviene responder estas preguntas antes de asignar ninguno:

- **¿Qué se va a identificar?** La publicación completa, cada parte (artículo, capítulo), los datos asociados, la subvención que la financió.
- **¿Quién va a mantener los registros?** Todo identificador exige actualizar su destino cuando el contenido cambia de lugar. Hay que saber quién lo hará, y durante cuánto tiempo.
- **¿Cuánto cuesta, y durante cuánto tiempo?** Las cuotas de membresía y las tarifas por registro son recurrentes.
- **¿Bajo qué jurisdicción opera el servicio?** Las sanciones y las políticas del país donde está radicado el servicio pueden afectar el acceso.
- **¿Hay una alternativa pública disponible?** Un servicio nacional, como ARK-CAICYT en la Argentina, o un repositorio institucional con sus propios identificadores.
- **¿Qué pasa si hay que salir?** Cuánto costaría migrar los identificadores y sus metadatos a otro sistema.

## Autoría, afiliación y financiamiento

- **ORCID verificado.** Pedir a cada autor su ORCID y comprobar en `orcid.org` que el registro corresponde a esa persona. Un dígito equivocado lleva a otro investigador.
- **ROR de las instituciones.** Registrar la afiliación con su identificador ROR, además del nombre, para que no dependa de cómo se escribió.
- **Financiadores con ROR.** Para los organismos que financiaron el trabajo, el identificador ROR reemplaza progresivamente al del Open Funder Registry. Si la agencia de registro todavía pide el identificador anterior, consignar los dos.
- **Subvención con su DOI.** Si el financiador registró la subvención en Crossref, incluir su DOI en los metadatos.
- **Una sola forma por persona.** El nombre de cada autor debe escribirse igual en toda la obra y en todos los metadatos.

## Referencias bibliográficas

El aparato de referencias es el lugar donde los identificadores se ponen a prueba. Para el corrector, cada identificador de una referencia es un dato que se verifica, no un adorno:

- **Forma de enlace.** El DOI se escribe como enlace completo: `https://doi.org/10.xxxx/xxxxx`.
- **Que resuelva.** Cada DOI, ARK o handle de la lista de referencias debe llevar a algún lugar.
- **Que lleve a la obra citada.** No basta con que resuelva: tiene que llevar al trabajo que la referencia describe. Un error en un dígito puede llevar a otro artículo.
- **Que exista.** Las referencias generadas o completadas con herramientas automáticas, incluida la inteligencia artificial, pueden contener identificadores inventados con forma correcta. Toda referencia se coteja con su fuente.
- **Que no esté retractada.** Si la obra citada es un artículo, comprobar que no haya sido retractado.
- **Coherencia con el texto.** Cada cita del texto debe tener su referencia, y cada referencia, al menos una cita.

## En el marcado

Si la producción pasa por XML, los identificadores tienen elementos propios. Las revistas se marcan en JATS y los libros en BITS, su extensión para libros; los elementos de identificadores son comunes a los dos:

- El DOI de una publicación o de una referencia va en `<pub-id pub-id-type="doi">`.
- El ORCID de un autor va en `<contrib-id contrib-id-type="orcid">`.
- El ROR de una institución va en `<institution-id institution-id-type="ror">`.

Marcar los identificadores en sus elementos, y no solo como texto, permite que los sistemas de indexación los lean y que el PID Graph conecte la publicación con sus autores, sus instituciones y sus referencias. Los elementos propios de cada tipo de publicación se indican en las guías siguientes.

El marcado rinde más cuando no es el último paso, sino el primero. Si el XML se obtiene al final, a partir de la maqueta o del PDF, hereda los errores de cada copia intermedia, y los metadatos del depósito terminan cargándose a mano por otra vía. Si, en cambio, el texto marcado es la fuente de la que salen el PDF, el EPUB, el HTML y el XML que se deposita, los identificadores, las afiliaciones y las referencias se escriben una sola vez y coinciden en todas las salidas. Las correcciones se hacen en esa fuente, nunca solo en la maqueta. Cuando el flujo no lo permite, hay que cotejar el depósito con el texto publicado, sobre todo las referencias (capítulo 9).

## Después de publicar: mantener

- **Cada mudanza obliga a actualizar.** Un cambio de plataforma, de dominio o de sistema de gestión exige actualizar el destino de todos los identificadores asignados. Conviene planificarlo como parte de la migración.
- **Controles periódicos.** Revisar cada tanto que los identificadores propios sigan resolviendo y lleven al contenido correcto.
- **Metadatos al día.** Corregir en el registro, y no solo en la publicación, los errores de título, autoría o afiliación.
- **Preservar el objeto.** Un identificador no preserva nada: si el contenido desaparece, el identificador lleva a un error. La identificación tiene que ir acompañada de un acuerdo de preservación.

## Lista de control común

- Se decidió qué identificar, con qué esquema y quién mantiene los registros.
- Los ORCID de los autores están verificados.
- Las afiliaciones y los financiadores llevan su ROR.
- Todos los identificadores de las referencias resuelven, llevan a la obra citada y no corresponden a obras retractadas.
- Los identificadores están marcados en sus elementos en el XML.
- El depósito de metadatos, con sus referencias, se genera desde la misma fuente que el texto publicado o se cotejó con él.
- Las correcciones de pruebas se aplicaron en la fuente, no solo en la maqueta.
- Los metadatos coinciden en todos los registros.
- Hay un plan para actualizar los registros si cambia la plataforma.
- Hay un acuerdo de preservación.
