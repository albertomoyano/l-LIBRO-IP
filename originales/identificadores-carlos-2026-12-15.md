# Identificadores nuevos de Carlos Authier y programa de la materia 0915

Fecha: 15/12/2026. Fuente: «nuevos identificadores.docx» (Carlos Authier) y el programa 2026 de Registro y Organización de Materiales Editoriales (FFyL-UBA, código 0915).

## 1. Verificación de los cinco identificadores

| Identificador | Lo que dice el Word | Lo que se pudo verificar | Resultado |
|---|---|---|---|
| ORAP-PRIZE-ID | ORAP lanzado en febrero de 2026; cada premio recibe un ORAP-PRIZE-ID estable y citable | Confirmado. ORAP lo lanzó la KFiD (Alemania) en febrero de 2026: más de 1900 premios, modelo de 22 campos, vínculos con Wikidata y ROR previsto. Cubre los premios a quienes investigan **en Alemania**. No encontré la sintaxis del ORAP-PRIZE-ID ni un resolutor propio | Agregado, con el alcance nacional explícito |
| ISSN-H | Definido en la ISO 3297:2022, agrupa los ISSN de una publicación que cambió de título | Confirmado por el ISSN International Centre (presentación en PIDfest 2026, Leiden, 27-29/10/2026). No se publicó la sintaxis ni la fecha de puesta en servicio | Agregado como emergente |
| RAiD | Pilotos en 2026 en Canadá, Países Bajos y Estados Unidos | **Parcialmente exacto.** Canadá: piloto (CRDCN). Estados Unidos: piloto anunciado en **febrero de 2025** (SDSC con Lyrasis, beca NSF EAGER 2434407); no opera a escala. Países Bajos: proveedor de servicio asociado (igual que Alemania y Finlandia), no un piloto. La fuente del estado 2026 es secundaria (CASRAI) | Agregado con las precisiones |
| PIDINST Schema v1.1 | Versión 1.1 presentada en PIDfest 2026 | Confirmado, pero la 1.1 se presentó como «upcoming»: no está publicada. La 1.0 es recomendación de la RDA de 2022. PIDINST es un esquema de metadatos, no un identificador propio | Agregado con esa aclaración |
| IdRef | Desde 2024, PID de confianza nacional y más allá, por la red de contribuyentes y la curación | Confirmado: póster de la Abes en PIDfest 2024 (Zenodo, 11/6/2024). Datos de la plataforma en abes.fr | Agregado |

Nada de esto cae después de la fecha de corte (16/11/2026), salvo la fecha de depósito en Zenodo de la presentación del ISSN-H (20/11/2026): la presentación misma es del 27/10/2026.

## 2. Cambios en los archivos

Copias en esta carpeta y, si se aplicaron, en la carpeta del libro (`articulos/` y `back-matter/`).

- **a-04-CAP04.md**, sección «La decisión de la Biblioteca Nacional de Francia»: un párrafo nuevo al final sobre IdRef.
- **a-05-CAP05.md**:
  - sección «Instituciones: ROR y LEI», después del párrafo de las subvenciones: un párrafo nuevo sobre ORAP y el ORAP-PRIZE-ID;
  - sección «Muestras, recursos e instrumentos», viñeta de PIDINST: dos oraciones sobre qué es y sus versiones 1.0 y 1.1;
  - sección «Proyectos y software», párrafo de RAiD: una oración sobre su expansión internacional.
- **a-06-CAP06.md**, sección «Qué se identifica», primer párrafo: una oración sobre el ISSN-H.
- **bm-20-CATALOGO-DE-PID.md**: fichas nuevas de ISSN-H (Publicaciones), IdRef (Personas e instituciones) y ORAP-PRIZE-ID (grupo nuevo «Premios y distinciones», después de Financiamiento); fichas de PIDINST y RAiD ampliadas; en la ficha del ISSN, la norma vigente (ISO 3297:2022).
- **bm-40-GLOSARIO.md**: entradas nuevas Abes, KFiD, RDA y Registro de autoridad.

No se tocó el archivo de referencias.

## 3. Referencias nuevas propuestas (claves provisorias)

| Clave | Referencia | Estado |
|---|---|---|
| abes2024 | Abes. 2024. «Once upon a time in a library... was born a PID». Póster, PIDfest 2024. Zenodo, 11/6/2024. https://zenodo.org/records/12188876 | Verificada; el DOI no aparece en la página (probablemente 10.5281/zenodo.12188876, por confirmar) |
| abes2025 | Abes. «Production et enrichissement des notices d'autorité: la plataforme IdRef». https://abes.fr/en/reseaux-idref-orcid/outils-et-services-autorites/plateforme-idref/ | Verificada; sin fecha en la página, año por fijar |
| biesenbender2026 | Biesenbender, Sophie, y Nikolai Schmarbeck. 2026. «Ein Gewinn für das Forschungsinformationsmanagement: Start des Offenen Registers für Auszeichnungen und Preise (ORAP)». Presentación, KFiD, 11/2/2026. https://doi.org/10.5281/zenodo.18657607 | Verificada |
| kfid2026 | KFiD. 2026. *Offenes Register für Auszeichnungen und Preise (ORAP)*, versión 1.0.0. https://doi.org/10.5281/zenodo.18398789 | DOI tomado de kerndatensatz-forschung.de; no abrí el registro de Zenodo |
| both2026 | Both, Göde, Nikolai Schmarbeck y Sebastian Herwig. 2026. «Lessons Learned from ORAP: Structuring Prizes with PIDs in Practice». PIDfest 2026, Leiden, 27-29/10/2026. https://doi.org/10.5281/zenodo.23810183 | Verificada (fuente de «febrero de 2026», 1900 premios, 22 campos, ORAP-PRIZE-ID) |
| iso3297c | ISO 3297:2022, *Information and documentation — International standard serial number (ISSN)*. | El año 2022 lo da el ISSN International Centre (Béquet, «A decade of innovation and influence for the ISSN International Centre», issn.org, 2025). Título exacto de la edición por verificar en iso.org |
| issn2026 | ISSN International Centre. 2026. «Discover the new ISSN Portal! And meet a new Identifier!». PIDfest 2026, Leiden, 27/10/2026. https://doi.org/10.5281/zenodo.24394082 | Verificada |
| krahl2022 | Krahl, Rolf, Louise Darroch, Robert Huber, Anusuriya Devaraju, Jens Klump, Ted Habermann y Markus Stocker. 2022. *Metadata Schema for the Persistent Identification of Instruments*. Research Data Alliance. https://doi.org/10.15497/RDA00070 | Autores y DOI tomados de la cita del repositorio GitHub del grupo; título exacto y año por verificar |
| krahl2026 | Krahl, Rolf. 2026. «The PIDINST Schema». PIDfest 2026, Leiden, 28/10/2026. https://doi.org/10.5281/zenodo.23708214 | Verificada |
| lyrasis2025 | Lyrasis. 2025. «Lyrasis Partners with the San Diego Supercomputer Center on an NSF-Funded US Research Activity Identifier Pilot Initiative». Comunicado, 25/2/2025 | Verificada en Library Technology Guides; falta la URL en lyrasis.org |
| nievescastro2026 | Nieves Castro, Gabriel. 2026. «Project IDs in 2026: RAiD adoption update». CASRAI, 21/5/2026 (act. 1/12/2026). https://casrai.org/news/project-ids-raid-adoption-update-2026 | Verificada. Es fuente secundaria: conviene reemplazarla, si aparece, por un informe de la ARDC o del RAiD Steering Group |

## 4. La materia 0915 frente a lo que decimos

**El libro** (front-matter, capítulos y back-matter) no menciona la materia ni la carrera de Edición de la UBA. La posdata habla de la formación de editores en general: «quizás la formación en edición debería incorporar contenidos de bibliotecología». No dice nada falso, pero el programa muestra que, al menos en la UBA, eso ya ocurre en parte.

**El ensayo aparte** (`ensayo/formacion-editores-objeto-de-conocimiento.md`) sí habla de la carrera, y el programa lo contradice en tres puntos:

1. Dice que en la carrera «la [dimensión] bibliográfica, entendida como descripción, identificación y registro de la publicación, casi no figura». El programa de 0915, del Departamento de Edición, dedica a eso toda la materia: control bibliográfico y depósito legal (unidad 1), descripción bibliográfica con ISBD, MARC 21, ONIX, Thema y FRBR, y forma de los nombres de autor (unidad 2), y los sistemas ISBN, ISSN, DOI, ISNI, ISWC, ISAN, ISRC e ISMN (unidad 4). En la unidad 6 trata repositorios de acceso abierto (Ley 26.899), revistas académicas y estilos de cita, y en la bibliografía figuran Juty et al. (2020), sobre identificadores y FAIR, y Authier, Cetto y Alonso-Gamboa (2025), sobre los identificadores persistentes desde Latindex.
2. Dice que «buena parte de los saberes que la edición digital necesita se enseñan a pocos metros de la carrera de Edición» y que no encontramos materias compartidas. La materia la dicta un bibliotecario (Giordanino) dentro de Edición: el puente entre las dos disciplinas existe, aunque no como materia compartida entre carreras.
3. La conclusión general («los identificadores aparecen como trámite legal») vale para los tres programas revisados, pero no para la carrera completa.

**Propuesta** para el ensayo, a decidir por Alberto: mantener la hipótesis pero reformularla con el dato nuevo. La carrera tiene una materia de registro y organización que cubre la identificación bibliográfica, incluido el DOI y una mención de los identificadores persistentes. Lo que el relevamiento sugiere es que esos saberes quedan concentrados en una sola materia, sin continuidad en las de edición y producción. Para la posdata no hace falta un cambio; si se quiere, el «quizás debería incorporar» puede pasar a «debería integrar en todo el recorrido», que es más justo con lo que el programa muestra.

Dos puntos menores del programa que conviene saber: Carlos Authier figura como jefe de trabajos prácticos, y la bibliografía de la unidad 4 incluye su artículo de 2025 en el BBF.
