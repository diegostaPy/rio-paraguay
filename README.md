# FloodCast Paraguay

FloodCast Paraguay es un dashboard interactivo desarrollado para apoyar la comprensión de escenarios hidroclimáticos y la toma de decisiones ante emergencias relacionadas con el nivel del río Paraguay. La herramienta permite explorar pronósticos a 14 y 60 días, resultados por estación, escenarios de lluvia y eventos históricos.

El proyecto se creó en el contexto de la emergencia climática y las necesidades de articulación entre la comunidad científica, las instituciones públicas y las organizaciones sociales. Su objetivo es aportar información técnica para anticipar escenarios, fortalecer la prevención y facilitar el diálogo interdisciplinario, sin sustituir los avisos oficiales ni las competencias de los organismos responsables.

## Dashboard

- Sitio principal: [`index.html`](index.html), que integra el dashboard en una interfaz con navegación uniforme.
- Dashboard interactivo: [`dashboard.html`](dashboard.html).
- Reporte técnico: [`report.html`](report.html).
- Cobertura: Asunción, Villeta, Alberdi y Pilar.
- Horizonte principal: pronóstico directo a 14 días y extrapolación experimental a 60 días.
- Modelo final: NLinear de Darts con datos observados, pronósticos y escenarios hidrometeorológicos.
- Visualizaciones: niveles observados, bandas predictivas P5-P95 y P25-P75, escenarios de lluvia y eventos de prueba.

## Incertidumbre y uso responsable

Las predicciones tienen incertidumbre. Las bandas sombreadas representan una estimación de dispersión del pronóstico, mientras que los escenarios de lluvia son hipótesis de alta, media o baja precipitación y no constituyen pronósticos probabilísticos calibrados. La incertidumbre aumenta con el horizonte, especialmente a 60 días.

El modelo es preliminar y experimental. Debe ser validado por los grupos técnicos antes de cualquier uso operativo. No reemplaza avisos oficiales, no constituye una alerta de inundación y no estima la superficie o la mancha de inundación.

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

