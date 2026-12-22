# Panama — OpenStreetMap places and cities

The named places and the cities of **Panama** (PA), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 45,696 places in 4 part(s) of this repository
- 4,942 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 2,560 transport stops and 93 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **13 cities**, **93 towns** and 4,836 smaller settlements, 4,942 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Bocas del Toro | city | 9.3403 | -82.2418 |
| Changuinola | city | 9.4525 | -82.5181 |
| Chitré | city | 7.9633 | -80.4283 |
| Colón | city | 9.3553 | -79.8974 |
| David | city | 8.4372 | -82.4286 |
| La Chorrera | city | 8.8836 | -79.7799 |
| La Palma | city | 8.4038 | -78.1412 |
| Las Tablas | city | 7.7678 | -80.2764 |
| Llano Tugrí | city | 8.4784 | -81.7114 |
| Narganá | city | 9.4442 | -78.5854 |
| Panamá | city | 8.9715 | -79.5342 |
| Penonomé | city | 8.5205 | -80.3596 |
| Santiago | city | 8.0990 | -80.9804 |
| Aguadulce | town | 8.2421 | -80.5391 |
| Alanje | town | 8.4001 | -82.5592 |
| Almirante | town | 9.2941 | -82.4037 |
| Antón | town | 8.3945 | -80.2664 |
| Arraiján | town | 8.9453 | -79.6423 |
| Atalaya | town | 8.0417 | -80.9249 |
| Bajo Boquete | town | 8.7764 | -82.4348 |
| Bisira | town | 8.9027 | -81.8624 |
| Boca de Soloy | town | 8.4963 | -82.0723 |
| Boquerón | town | 8.5051 | -82.5691 |
| Buenos Aires | town | 8.4141 | -81.4792 |
| Burunga | town | 8.9671 | -79.6658 |
| Caimitillo | town | 9.1610 | -79.5419 |
| Caledonia | town | 8.9032 | -77.6957 |
| Calobre | town | 8.3217 | -80.8414 |
| Capira | town | 8.7576 | -79.8773 |
| Cativá | town | 9.3634 | -79.8350 |
| Cañazas | town | 8.3203 | -81.2115 |
| Cerro Iglesias | town | 8.3066 | -81.7967 |
| Chame | town | 8.5776 | -79.8804 |
| Chepo | town | 9.1741 | -79.0900 |
| Chichica | town | 8.3654 | -81.6676 |
| Chilibre | town | 9.1475 | -79.6196 |
| Chiriquí Grande | town | 8.9483 | -82.1181 |
| ciudad pequeña | town | 8.8690 | -79.7632 |
| Coclesito | town | 8.8099 | -80.5557 |
| Comunidad Caledonia-Goedup | town | 8.9033 | -77.6961 |
| Coronado | town | 8.5338 | -79.8953 |
| Dolega | town | 8.5648 | -82.4131 |
| El Espino | town | 8.8401 | -79.8479 |
| El Real de Santa María | town | 8.1086 | -77.7322 |
| El Valle | town | 8.6025 | -80.1216 |
| Finca Blanco | town | 8.3835 | -82.8754 |
| Garachiné | town | 8.0656 | -78.3654 |
| Gualaca | town | 8.5314 | -82.2994 |
| Guararé | town | 7.8207 | -80.2813 |
| Guarumal | town | 7.7980 | -81.2578 |
| Hato Pilón | town | 8.4028 | -81.8716 |
| Horconcitos | town | 8.3153 | -82.1542 |
| Jaramillo | town | 8.7667 | -82.4178 |
| kangandí | town | 9.4365 | -79.1106 |
| Kusapín | town | 9.1808 | -81.8868 |
| La Concepción | town | 8.5182 | -82.6144 |
| La Mesa | town | 8.1481 | -81.1827 |
| La Pintada | town | 8.5960 | -80.4465 |
| La Villa de Los Santos | town | 7.9378 | -80.4150 |
| Las Lajas | town | 8.2415 | -81.8692 |
| Las Minas | town | 7.8001 | -80.7452 |
| Los Pozos | town | 7.7886 | -80.6454 |
| Macaracas | town | 7.7318 | -80.5520 |
| Mandi Yala | town | 9.4327 | -79.1436 |
| Mariato | town | 7.6479 | -80.9909 |
| Montijo | town | 7.9932 | -81.0546 |
| Mormagedub (Isla Maquina) | town | 9.4537 | -78.8532 |
| Nalunega | town | 9.5503 | -78.9552 |
| Natá | town | 8.3369 | -80.5177 |
| Natá | town | 8.3386 | -80.5204 |
| Nuevo Arraiján | town | 8.9261 | -79.7211 |
| Nuevo Sasardí-Mulatupu | town | 8.9473 | -77.7502 |
| Nusadub | town | 9.4471 | -78.8305 |
| Ocú | town | 7.9463 | -80.7763 |
| Olá | town | 8.4205 | -80.6507 |
| Pacora | town | 9.0830 | -79.2904 |
| Parita | town | 7.9971 | -80.5201 |
| Pedasí | town | 7.5299 | -80.0260 |
| Pesé | town | 7.9078 | -80.6149 |
| Pocrí | town | 7.6606 | -80.1187 |
| Portobelo | town | 9.5538 | -79.6549 |
| Puerto Armuelles | town | 8.2726 | -82.8605 |
| Quebrada Cayuco | town | 8.8202 | -82.0124 |
| Querque | town | 8.0223 | -81.3898 |
| Remedios | town | 8.2231 | -81.8287 |
| Río de Jesús | town | 7.9841 | -81.1609 |
| Río Sereno | town | 8.8188 | -82.8592 |
| Sabanitas | town | 9.3469 | -79.8034 |
| San Carlos | town | 8.4727 | -79.9562 |
| San Francisco | town | 8.2468 | -80.9721 |
| San Miguel | town | 8.4569 | -78.9370 |
| Santa Fe | town | 8.5124 | -81.0789 |
| Santa Fe | town | 8.6570 | -78.1560 |
| Santa María | town | 8.1142 | -80.6647 |
| Sieyic | town | 9.3867 | -82.6526 |
| Soná | town | 8.0090 | -81.3150 |
| Taboga | town | 8.7942 | -79.5548 |
| Tolé | town | 8.2434 | -81.6719 |
| Tonosí | town | 7.4087 | -80.4377 |
| Trinchera | town | 7.7992 | -81.2771 |
| Unión Chocó | town | 8.1017 | -77.6052 |
| Vacamonte | town | 8.9133 | -79.6970 |
| Veracruz | town | 8.8914 | -79.6256 |
| Villa Unida | town | 9.1814 | -79.6159 |
| Volcán | town | 8.7806 | -82.6443 |
| Yaviza | town | 8.1567 | -77.6920 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
