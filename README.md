# FloodCast Paraguay

FloodCast Paraguay es un dashboard interactivo desarrollado para apoyar la comprensión de escenarios hidroclimáticos y la toma de decisiones ante emergencias relacionadas con el nivel del río Paraguay. La herramienta permite explorar pronósticos a 14 y 60 días, resultados por estación, escenarios de lluvia y eventos históricos.

El proyecto se creó en el contexto de la emergencia climática y las necesidades de articulación entre la comunidad científica, las instituciones públicas y las organizaciones sociales. Su objetivo es aportar información técnica para anticipar escenarios, fortalecer la prevención y facilitar el diálogo interdisciplinario, sin sustituir los avisos oficiales ni las competencias de los organismos responsables.

**Sitio publicado:** [diegostapy.github.io/rio-paraguay](https://diegostapy.github.io/rio-paraguay/) · **Repositorio:** [github.com/diegostaPy/rio-paraguay](https://github.com/diegostaPy/rio-paraguay)

## Dashboard

- Sitio principal: [`index.html`](index.html), que integra el dashboard en una interfaz con navegación uniforme.
- Dashboard interactivo: [`index.html`](index.html).
- Reporte técnico: [`report.html`](report.html).
- Cobertura: Asunción, Villeta, Alberdi, Pilar y Concepción.
- Horizonte principal: pronóstico directo a 14 días y extrapolación experimental a 60 días.
- Modelo final: NLinear de Darts con datos observados, pronósticos y escenarios hidrometeorológicos.
- Visualizaciones: niveles observados, bandas predictivas P5-P95 y P25-P75, escenarios de lluvia y eventos de prueba.

## Modelo y datos

- Modelo final: **NLinear de Darts** con variables observadas, pronósticos hidrometeorológicos y escenarios de lluvia.
- Pronóstico directo de Asunción a **14 días**, modelo multi-salida para Asunción, Villeta, Alberdi, Pilar y Concepción, y extrapolación experimental a **60 días** con bandas P5–P95 y P25–P75.
- Entradas: niveles DMH/DINAC (incluida la estación **Rosario** aguas arriba), lluvia Open-Meteo Archive/Forecast/Ensemble/Seasonal, caudal GloFAS y contexto ENSO (ONI).
- Escenarios de 60 días: `enero_seco` (mitad de la lluvia de `muy_baja`), `muy_baja`→`muy_alta` e IDF 2/10 años. La IDF se usa solo para tormentas de lluvia máxima; el escenario seco no la emplea.
- Evaluación con ventanas de entrenamiento, validación y test fuera de muestra; comparación con persistencia y climatología. Los resultados detallados están en [report.html](report.html).
- Los archivos `assets/data/pronostico_4estaciones_*` conservan su nombre histórico por compatibilidad, pero ahora incluyen también Concepción.

## Incertidumbre y uso responsable

Las predicciones tienen incertidumbre. Las bandas sombreadas representan una estimación de dispersión del pronóstico, mientras que los escenarios de lluvia son hipótesis de alta, media o baja precipitación y no constituyen pronósticos probabilísticos calibrados. La incertidumbre aumenta con el horizonte, especialmente a 60 días.

El modelo es preliminar y experimental. Debe ser validado por los grupos técnicos antes de cualquier uso operativo. No reemplaza avisos oficiales, no constituye una alerta de inundación y no estima la superficie o la mancha de inundación.

## Papers y referencias

- [Comparative Analysis of Statistical and Recurrent Neural Network Models for Short-Term River Level Forecasting in the Paraguay River](https://ieeexplore.ieee.org/abstract/document/10409420) — IEEE Xplore, modelos estadísticos y RNN para el río Paraguay.
- [GRU-Based Prediction of Paraguay River Levels using Hydro-meteorological Co-variates and Periodic Retraining](https://ieeexplore.ieee.org/abstract/document/11420517) — IEEE Xplore, GRU con covariables y reentrenamiento periódico.
- [Modelos de Aprendizaje Automático para Predicción de Nivel de Agua en Arroyos Urbanos Rápidos: Caso del Mburicaó, Asunción, Paraguay](https://doi.org/10.1109/CLEI67442.2025.11420547) — CLEI 2025, grupo FIUNA/UCA.

## Sitios de trabajo

- [Sitio publicado en GitHub Pages](https://diegostapy.github.io/rio-paraguay/) y [repositorio en GitHub](https://github.com/diegostaPy/rio-paraguay).
- [Proyecto Monitoreo Urbano Mburicaó (FIUNA/UCA)](https://mburicaocastai.github.io/v1/es/acerca-de/) y [publicaciones del grupo](https://mburicaocastai.github.io/v1/es/publicaciones/).
- [Observatorio GeoLab de la Agencia Espacial del Paraguay (AEP)](https://geolabaep.github.io/geolab-observatorio/): monitoreo con datos en tiempo real.
- [riopy-asuncion](https://bpereirapy.github.io/riopy-asuncion): pronóstico del grupo FIUNA con el modelo físico GR4J, como referencia complementaria que puede reducir la dependencia de estimaciones inconsistentes de caudal y lluvia.
- [Resumen de la reunión CECAM-CONACYT](https://www.instagram.com/p/DhgOiIZssTx/).


## Contexto interinstitucional

El dashboard contribuye a los trabajos coordinados por CECAM y el CONACYT en respuesta a la emergencia climática. Esta iniciativa forma parte de la reunión interinstitucional del 28 de diciembre de 2026, resumida en [esta publicación de Instagram](https://www.instagram.com/p/DhgOiIZssTx/).

La reunión identificó necesidades de coordinación en cuatro ejes:

- Salud: atención sanitaria, saneamiento, prevención de enfermedades y salud mental.
- Economía: seguridad alimentaria, medios de vida y recuperación productiva.
- Social: protección de derechos, vulnerabilidad social y atención a poblaciones en riesgo.
- Infraestructura: monitoreo hidroclimático, agua, saneamiento y recuperación de servicios.

Los participantes incluyeron a Antonieta Rojas de Arias, Christian Schaerer, Andrés Wehrle, Max Pasten, Guillermo Sequera, Julio Torales, Alexandra Vuyk, Liz Barrios, Ana Rojas Viñales, Verónica Serafini, Angelina Trinidad, Patricia Cristaldo, Federico Vargas, Diego Stalder, Marcelo Kublik, Carla Linares y, por el CONACYT, Benjamin Baran.

## Grupos y colaboradores

- Grupo de hidrología FIUNA/FPUNA/UCA: investigación sobre hidrología urbana, sensores de bajo costo, ciencia ciudadana y modelos de aprendizaje automático.
- Proyecto Mburicaó: monitoreo urbano de nivel y lluvia con participación de FIUNA y colaboración de la UCA.
- Comunidad científica y académica vinculada a CECAM y CONACYT.
- Organizaciones públicas, sociales y equipos de respuesta que participan en la emergencia.

El trabajo busca fortalecer la articulación interdisciplinaria y la conformación de grupos de salud, economía, protección social e infraestructura. Las próximas acciones incluyen protocolos, identificación de capacidades, integración de información y comunicación territorial a la población.

## Publicación y actualización

El sitio se publica con GitHub Pages desde la rama `main` (raíz del repositorio). `index.html` integra el dashboard y
`report.html` el reporte técnico. El contenido se regenera con el pipeline del proyecto: se actualizan pronósticos, figuras y el dashboard, y las imágenes nuevas o modificadas se copian a `assets/img`.
