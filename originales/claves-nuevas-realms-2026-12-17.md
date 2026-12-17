# Claves nuevas: redistribución del texto «Del DOI a los realms» (17/12/2026)

Se aplicó al equipo con la aprobación de Alberto (17/12/2026):

- **a-07**: un párrafo nuevo sobre Francia, después del de los Emiratos, en «La respuesta de las organizaciones internacionales».
- **a-09**: una sección nueva, «Disponible pero alterado: la integridad del registro», después de «Lo que un identificador no garantiza».
- **a-09**: una sección nueva, «Descentralizar la resolución: una propuesta en curso», después de «Unificar la resolución: los metarresolutores».

Lo que quedó afuera del texto original: el 60 % de plausibilidad, que es una lectura errónea del estudio; las cifras de *uptime*, SOC 2 Type I y pruebas de penetración; el millón de DOI anuales de DataCite France; las «briques essentielles» de HAL; los requisitos técnicos de la BnF; la analogía POSIX; y `did:passport`. Todo eso no tiene fuente, o la que hay no es suficiente. Los párrafos de apertura y de cierre repetían la introducción y el epílogo, y tampoco se incorporaron.

**Primera nota al pie del libro**: `[^marks]` en a-09, con la traducción de la cita de Marks. Hay que comprobar que gbpublisher la procese.

Para dar de alta en el ABM:

| Clave | Usada en | Datos verificados |
|---|---|---|
| stoll2025 | a-07 | Stoll, Véronique; de Lamotte, Frédéric. *Recommandations pour l'adoption des identifiants persistants dans l'enseignement supérieur et la recherche*. Collège des données de la recherche, Comité pour la science ouverte, septiembre de 2025. HAL hal-05266777. Anuncio: https://www.ouvrirlascience.fr/a-report-on-the-adoption-of-persistent-identifiers-in-higher-education-and-research-has-been-published/ |
| ccsd2026 | a-07 | Magron, Agnès. «Improving the visibility of French doctoral theses: how HAL contributes to DOI assignment». CCSD, 23/04/2026. https://www.ccsd.cnrs.fr/?p=18652 |
| crossref2026b | a-09 | Crossref. «DOI resolution and deposit outage on 17 March 2026». Blog de Crossref, 30/03/2026. https://crossref.org/blog/doi-resolution-and-deposit-outage-on-17-march-2026/ |
| crossref2026c | a-09 | Crossref Status. «Main website down between 05:46 UTC and 06:47 UTC», 17/04/2026. https://status.crossref.org/incidents/rw68wgk56yz4 |
| rittman2025 | a-09 | Rittman, Martyn; Montilla, Luis. «Announcing changes to REST API rate limits». Blog de Crossref, 05/11/2025. https://crossref.org/blog/announcing-changes-to-rest-api-rate-limits/ |
| oapen2025 | a-09 | OAPEN. «Service interruptions to the OAPEN Library». 2025 (la página no tiene fecha exacta). https://oapen.org/article/service-interruptions-to-the-oapen-library |
| doaj2026 | a-09 | DOAJ. «Open access vs open excess: DOAJ and AI scraper bots». Blog del DOAJ, 26/01/2026. https://blog.doaj.org/2026/01/26/open-access-vs-open-excess-doaj-and-ai-scraper-bots |
| besancon2024 | a-09 | Besançon, Lonni; Cabanac, Guillaume; Labbé, Cyril; Magazinov, Alexander. «Sneaked references: Fabricated reference metadata distort citation counts». *JASIST*, 2024. doi:10.1002/asi.24896 (preprint arXiv:2310.02192). Hay que confirmar el volumen y las páginas. |
| besancon2025 | a-09 | Besançon, L.; Cabanac, G.; Labbé, C.; Magazinov, A.; di Scala, J.; Tkaczyk, D.; Weber-Boer, K. «Detection of metadata manipulations: Finding sneaked references in the scholarly literature». arXiv:2501.03771, 07/01/2025. Hay que comprobar si ya salió publicado. |
| prophy2026 | a-09 | Prophy. «Prophy predicts what's coming for research integrity in the next five years: webinar recap», 23/02/2026 (webinario del 19/02/2026). https://www.prophy.ai/blog/prophy-predicts-whats-coming-for-research-integrity-in-the-next-five-years-webinar-recap/ |
| santamarina2026 | a-09 | Santamarina, Sergio; Söderberg, Jonas. «Identifiers Beyond the Persistency: A Truly Decentralised PID Concept with Rankless Trust Model». PIDfest 2026, Leiden, 28/10/2026. https://pretalx.surf.nl/pidfest-26-2026/talk/SJMTGX/ Si hay diapositivas en Zenodo, conviene usar ese DOI. |
| hill2024 | a-09 | Hill, Christopher; Koellinger, Philipp; Van Winkle, Erik. «Guest Post: Navigating the Drift: Persistence Challenges in the Digital Scientific Record and the Promise of dPIDs». *The Scholarly Kitchen*, 14/03/2024. |
| vukolov2024b | a-09 | Vukolov, Andrei; Van Winkle, Erik; Schultes, Erik; Pouchard, Line C.; Iman, Sina; Koellinger, Philipp; Hill, Christopher. «An Overview of Decentralized Web Technologies as a Foundation for Future IPFS-Centric FDOs». *International FAIR Digital Objects Implementation Summit 2024*, Open Conference Proceedings 5, 2025. TIB Open Publishing. Hay que confirmar el DOI. Ojo: la clave `vukolov2024` ya existe para otra obra. |

Claves existentes que se usan también en la sección nueva de a-09: `vukolov2021` y `vukolov2024`. En referencias-claves-provisorias-v3.md, las fichas de ambas decían «Usada en: a-07», un resto de antes de la reestructuración. Se corrigieron a a-09 (confirmado por Alberto, 17/12/2026).

Pendiente, si se quiere: una ficha DPID en bm-20, con estado «emergente», y entradas DHT y *realm* en bm-40.

## Agregado: fuente única (17/12/2026, aprobado por Alberto)

Cambios: nuevo cierre de «Disponible pero alterado» en a-09 (dos párrafos: autoedición frente a fuente única); en bm-30, un párrafo en «En el marcado» y dos líneas en la lista de control; en la posdata, una oración; en bm-40, la entrada «Fuente única». Propuesta: /mnt/project-files/informes/propuesta-single-source-2026-12-17.md.

| Clave | Usada en | Datos verificados |
|---|---|---|
| chicago2024 | a-09 | *The Chicago Manual of Style*, 18.ª ed. University of Chicago Press, 2024. Apoyo en línea «Production technologies»: https://www.chicagomanualofstyle.org/help-tools/production-technologies.html (los ajustes solo en los archivos de impresión no se reflejan en las fuentes de las versiones electrónicas). Si se cita el manual impreso, hay que ubicar el párrafo. |
| rech2012 | a-09 | Rech, D. A. «Instituting an XML-First Workflow». *Publishing Research Quarterly* 28 (2012): 192–196. doi:10.1007/s12109-012-9278-z. Verificado por el resumen. |
| bos2023 | a-09 | Bos, Joppe W.; McCurley, Kevin S. «LaTeX, metadata, and publishing workflows». arXiv:2301.08277, 2023. |
