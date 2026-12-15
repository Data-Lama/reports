<p align="center"><img src="assets/banner.svg" alt="Website for the weekly COVID-19 mobility reports" width="100%"></p>

<p align="center">
<img src="https://img.shields.io/badge/status-archived%2C%202020-000000?style=flat-square" alt="status: archived, 2020">
<img src="https://img.shields.io/badge/code-React-000000?style=flat-square" alt="code: React">
</p>

The website that published Data-Lama's weekly COVID-19 mobility reports: the current national report on the front page and the archive of earlier reports (`public/historic_reports.json`). The report PDFs themselves live in [COVID-reports](https://github.com/Data-Lama/COVID-reports); the pipeline that drafted them is [covid_geoinsights_pipeline](https://github.com/Data-Lama/covid_geoinsights_pipeline).

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Rutas de URL:

La ruta del contenido de la página (la sección de reporte actual) es: src\Components\ReporteActual.jsx -> linea 34

La ruta para las cards de los reportes históricos es : src\Components\HistoricoReportes.jsx -> linea 14

## Comandos a tener en cuenta

### `npm install`

Una vez descargado el proyecto del repositorio es necesario instalar todas las dependencias del proyecto. Para ello, desde la raíz se debe ejecutar el comando `npm install`.

### `npm start`

Para correr la aplicación en modo de desarrollo debe ejecutar el comando `npm start`.<br />
Se abrira el proyecto en el puerto 3000 [http://localhost:3000](http://localhost:3000).

Si se realizan cambios con el servidor corriendo se verán reflejados una vez se guarden<br />

### `npm run deploy`

Una vez terminado los cambios en desarrollo, puede ejecutar `npm run deploy` para que los cambios se vean reflejados en producción.
Este comando realiza el proceso de build en la rama gh-pages del repositorio.

Una vez realizado el deploy, sobre la rama gh-pages, se debe crear un archivo con nombre "CNAME" el cual va a contener el dominio de la página:
[datalama.polyglot.site](https://datalama.polyglot.site/#/)

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).

### Code Splitting

This section has moved here: https://facebook.github.io/create-react-app/docs/code-splitting

### Analyzing the Bundle Size

This section has moved here: https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size

### Making a Progressive Web App

This section has moved here: https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app

### Advanced Configuration

This section has moved here: https://facebook.github.io/create-react-app/docs/advanced-configuration

### Deployment

This section has moved here: https://facebook.github.io/create-react-app/docs/deployment

### `npm run build` fails to minify

This section has moved here: https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify

## Papers

- González-Casabianca, Feged, Ángel, Corredor (2020). Reporte de situación: movilidad y COVID-19 en Colombia (Situation report: mobility and COVID-19 in Colombia). SSRN working paper [3621769](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3621769)
- Isaza Villamizar, González-Casabianca, Herrera, Rodríguez-Barraquer, Ángel, Corredor, Feged-Rivadeneira (2020). Políticas públicas, grandes datos, teoría de redes y COVID-19. *Desafíos* 32(2). [doi:10.12804/revistas.urosario.edu.co/desafios/a.9205](https://doi.org/10.12804/revistas.urosario.edu.co/desafios/a.9205)

---

Data-Lama is Felipe González-Casabianca ([@minigonche](https://github.com/minigonche)) and Andrea Parra ([@ap3rg](https://github.com/ap3rg)), with contributions from [@ChaosDonkey06](https://github.com/ChaosDonkey06) and [@samueltof](https://github.com/samueltof). The research projects behind this code were led by Alejandro Feged-Rivadeneira ([@alejandrofeged](https://github.com/alejandrofeged)) as principal investigator; he brought Felipe and Andrea onto them, and the three have worked together for years.

<p><img src="https://raw.githubusercontent.com/alejandrofeged/alejandrofeged/main/assets/remolinos-banda.jpg" alt="" width="100%"></p>
<p align="center">Part of <a href="https://github.com/Data-Lama">Data-Lama</a>, geographical intelligence pipelines.</p>
