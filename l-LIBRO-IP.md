# El libro blanco de los identificadores persistentes

Anotador del proyecto. No interviene en la construcción del libro.

Autores: Carlos Norberto Authier, Sergio Santamarina, Andrey Vukolov y Alberto Moyano.

## Decisiones editoriales

- Público: el de la edición científica (editores, correctores y coordinadores). El libro se lee de forma lineal y completa, y después funciona como obra de consulta.
- Autoría: libro de cuatro autores, sin autoría por capítulo. Una sola voz.
- Eje: cronológico, dividido en partes.
- Fecha de corte del contenido: 16 de noviembre de 2026.
- Citas: autor-año, estilo Verona en gbpublisher.
- Citas textuales: en el idioma original, con traducción propia en nota al pie.
- Variedad lingüística del cuerpo: español neutro.
- Acceso abierto. Sin límite de extensión.

## Esqueleto

Preliminares

- fm-10-introduccion.md — Introducción, sin número.

Parte I. Orígenes

- a-01-antes-de-lo-digital.md
- a-02-la-web-de-los-noventa.md
- a-03-el-doi-y-la-industria-editorial.md

Parte II. Expansión y alternativas

- a-04-alternativas-publicas.md
- a-05-ampliacion-del-ecosistema.md

Parte III. Disputas del presente

- a-06-sur-global-y-descentralizacion.md
- a-07-gobernanza-y-geopolitica.md
- a-08-el-caso-argentino.md

Posliminares

- bm-10-epilogo.md — Horizontes: metaresolvedores, Bangalore e IA.
- bm-20-catalogo-de-pid.md — Anexo: fichas por tipo de PID.
- bm-30-guia-flujo-editorial.md — Anexo: guía práctica para el flujo editorial.
- bm-40-glosario.md — Glosario.

Las partes no son archivos: se cargan en la base (partes_libro).

## Convenciones de escritura

- Títulos de sección desde `##`. El título del capítulo sale de la base.
- Claves bibliográficas provisorias con la forma `[@apellidoAAAA]` (a, b si se repite el año). La clave definitiva sale del ABM de referencias.
- Ninguna clave empieza con `fig-`, `tbl-`, `eq-` o `lst-`.
- Comillas angulares « » en el texto; las citas en otro idioma, con su traducción en nota.
- Las siglas van en plural invariable: «los PID».

## Fuente

El texto de partida está en `originales/libro-identificadores-persistentes.md`. El diagnóstico editorial está en el Claude Doc del proyecto.

## Estado

Primer borrador completo, 16/11/2026: fm-10, a-01 a a-08, bm-10 a bm-40 (unas 13 600 palabras). El original tiene unas 32 700; la diferencia viene de fusionar repeticiones y de apartar lo que no tiene fuente (ver abajo). Pendiente: revisión de los autores.

## Claves provisorias usadas

aflia2025, africapidalliance2025, ardc2025, arkalliance2023, authier2018, authier2023, barcelona2024, bengaluru2026, bermes2006, bernerslee2005, bingert2024, bnf2025, bnl2020, bnmm2020, cal2025, candolle1867, cenl2023, coar2024, cousijn2021, coyle2006, crossref2025, czidlo2025, datacite2025, dona2025, epic2025, fernandezdezamora1986, fuentesromero2017, gleif2025, gonzalez2011, hakala2018, hugo2025, idf2000, ifla1979, ifla1998, ifla2009, ifla2021, igsn2025, internetarchive2016, iscc2025, isni2025, iso2108, iso3297, issn2024, juty2020, kahn1995, klein2020, klein2022, knowledgeexchange2015, kunze2003, kunze2022, levine2005, libsense2023, line1979, linneo1753, mallery1998, marques2025, matas2024, meadows2019, mitchell2019, mlcommons2023, ndl2025, nla2025, nlc2025, nlk2025, okune2023, orera1997, otlet1934, pew2024, pidinst2025, romanosdetiratel2004, ror2025, sabor1957, sabor1991, sayao2007, scicrunch2025, segundo2022, shafer1996, sisac1988, softwareheritage2025, soriano2004, suber2025, sun2003, touch2000, unesco2022, vukolov2021, vukolov2024, w3c2022, wacren2025, whitehouse2025.

Sin entrada en la bibliografía original (hay que crearla en el ABM): las institucionales con año 2025 o similar, bermes2006, bengaluru2026, unesco2022 (título a confirmar), libsense2023, vukolov2024 (año a confirmar), iso2108, iso3297, linneo1753, candolle1867, otlet1934, pew2024, touch2000, levine2005, idf2000.

## Datos agregados que no estaban en el original (verificar)

- a-01: Henri La Fontaine como socio de Otlet; el SBN británico de 1966 y la ISO 2108 de 1970 (el original decía «ISBN 1966»); la ISO 3297 de 1975 (el original decía «ISSN 1971»); un ISBN por formato; la X como dígito de control del ISSN.
- a-02: Kahn y Wilensky con nombre de pila; el Pew Research Center dice «más de un tercio» (el original decía 35 %; el informe parece decir 38 %).
- a-03: que el SICI se calculaba a partir de la cita, sin registro central.
- a-04: el resolutor global n2t.net; la lista de los trece países del URN:NBN tomada del capítulo de la BNMM.
- a-05: la X como dígito de control del ORCID; SWHID como «SoftWare Hash IDentifier»; ISCC como ISO 24138 (el original lo describía como basado en blockchain, y no lo es).
- a-06: el CAICYT como centro nacional del ISSN; la descripción del vínculo de ARK-CAICYT con el ISSN (confirmar con Authier).
- a-07: «Ed Pentz presidió ORCID en sus primeros años» (el original decía 2014-2017); se quitó el cargo de tesorero de la DOI Foundation porque el original se lo atribuía a dos personas a la vez.
- bm-30: los elementos JATS (`pub-id`, `contrib-id`, `institution-id`) y sus atributos, a verificar contra JATS 1.4.

## Fechas a resolver

- Hoja de Ruta de Bengaluru: el original da 2024, diciembre de 2024 y febrero de 2026. En el texto quedó sin fecha.
- BnF: el original da 2006 y 2014 para la adopción de ARK. En el texto quedó solo el análisis de 2006.

## Citas textuales a recuperar en su idioma original

El borrador parafrasea todas las citas de fuentes en otros idiomas, porque el original las traía traducidas y sin el texto de origen. Si se quiere cita textual, hay que recuperar el original y poner la traducción en nota: Touch (2000), Levine (2005), Okune y Chan (2023), Marques et al. (2025), LIBSENSE (2023), Africa PID Alliance (2025), Juty et al. (2020), Bingert et al. (2024), Bengaluru (2026), Bequet et al. (2021), UNESCO (2022).

## Apartado del texto, pendiente de fuente

Estaba en el original y quedó afuera hasta tener respaldo verificable:

- Usos empresariales: Spotify y Amazon con ISNI, Sony con Handle, Netflix con DOI (en todo caso sería EIDR), FarmOS con IGSN, la NASA con RAiD en Artemis y con ORCID, Decentraland con ARK.
- Q-PID del «MIT Quantum Computing Lab»; ARK+; el ataque al Handle System de 2021.
- Cifras: UNESCO 12 % frente a 89 %; 90 % de las revistas exige ORCID; el DOI reduce un 30 % la pérdida de acceso; 65 % de enlaces académicos rotos antes de 2010; 300 o 40 millones de DOI; usuarios de ORCID, organizaciones de ROR y LEI activos; presupuesto de Crossref.
- La Data Governance Act como obligación de usar PID (no lo exige).
- Ataques a centros de datos en Medio Oriente en 2026, informes de Economist Enterprise, IPCC y Banco Mundial: el capítulo 7 conserva el argumento sin los casos.
- El cierre de pasarelas IPFS en 2024-2025 (confirmar con Vukolov).
- Bibliotecas nacionales sin datos firmes: Taiwán, Tailandia, Egipto (el *Thesaurus Linguae Aegyptiae* no tiene relación con Dar el-Kutob), Kenia, Sudáfrica, Israel y Catar.
- ICD-10, OMIM, UniProt, COL, LCCN, ISLRN y DOR: no son PID en sentido estricto o no tienen fuente firme.
- La metáfora de Auschwitz en «inflación de la responsabilidad».
- El párrafo sobre la designación de Borges en la Biblioteca Nacional.
- Los nombres individuales de los consejos de DataCite y ORCID.
