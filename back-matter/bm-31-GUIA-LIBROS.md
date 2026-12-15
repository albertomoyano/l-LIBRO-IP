Esta guía reúne las decisiones de identificación propias de un libro. Se usa junto con la guía común del anexo anterior. El capítulo 6 explica las razones de cada punto.

## ISBN

- **Un ISBN por formato.** Cada formato de una edición lleva su propio ISBN: el impreso, el PDF y el EPUB. Una nueva edición lleva números nuevos.
- **Trece dígitos.** Desde 2007 el ISBN tiene trece dígitos. Si se reedita una obra que tenía ISBN de diez, la nueva edición lleva uno nuevo de trece.
- **Agencia.** En la Argentina, el ISBN se tramita ante la Cámara Argentina del Libro.

## DOI

- **Libro y capítulos.** Si se usa DOI, puede asignarse al libro completo y a cada capítulo. Los DOI de capítulo permiten citar y medir los capítulos por separado, pero multiplican las tarifas de registro: conviene decidirlo antes de presupuestar.
- **Un DOI para todos los formatos.** A diferencia del ISBN, la práctica recomendada es un solo DOI para el impreso, el PDF y el EPUB, salvo que el formato cambie la manera de citar la obra.
- **Ediciones.** Una nueva edición, o una versión con cambios sustanciales, lleva un DOI nuevo. Una corrección menor no.
- **ISBN-A.** Si la agencia de registro de DOI es también agencia del ISBN, puede ofrecer un DOI construido a partir del ISBN.

## Colecciones

- **ISSN de la colección.** Una colección de libros puede llevar ISSN. Se tramita ante el centro nacional del ISSN; en la Argentina, el CAICYT.
- **Los dos números juntos.** Cada volumen lleva su ISBN y el ISSN de la colección, cada uno con su prefijo; el ISSN se imprime junto al título de la colección.

## Autoría en obras colectivas

- **ORCID por capítulo.** Cada autor de capítulo necesita su propio ORCID en los metadatos del capítulo.
- **Roles.** Distinguir a quien compila o coordina el volumen de los autores. Para describir contribuciones, puede usarse la taxonomía CRediT.

## Metadatos y marcado

- **BITS.** El marcado XML de un libro sigue BITS. El ISBN de cada formato va en `<isbn>`, con el atributo que indica el formato.
- **Metadatos abiertos.** Para libros de acceso abierto, considerar una infraestructura de metadatos abiertos y el depósito en el Directory of Open Access Books.
- **Coherencia.** Título, autores, fecha y editorial deben coincidir en el registro de la agencia del ISBN, el depósito del DOI, el catálogo y el propio libro.

## Lista de control para libros

- Cada formato tiene su ISBN, y todos figuran en la página de derechos.
- Se decidió si se asigna DOI a los capítulos, con el costo calculado.
- El libro tiene un solo DOI para todos sus formatos.
- Si el libro integra una colección, lleva el ISSN de la colección junto al ISBN.
- Cada capítulo de una obra colectiva tiene los ORCID de sus autores.
- Los metadatos coinciden en todos los registros.
