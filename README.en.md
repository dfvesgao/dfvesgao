# Hi, I'm Diego Vesga

**Web developer** based in Bogotá, Colombia. I work with PHP, JavaScript, TypeScript and Angular, and I'm in the ninth semester of a Systems and Computer Engineering degree at Universidad Nacional de Colombia.

[Leer en español](README.md)

## Projects

### Personal

**[MenuTask: shopping list and weekly menu](https://github.com/dfvesgao/menutask)** · 2026

Android app that replaces the family whiteboard. You take a photo of it, an AI model reads the handwriting, and the app builds the shopping list by store and the menu for the week.

- Reads the photo with Gemini, with a review step before saving and a fallback model if the main one fails or is slow.
- Voice entry, history, statistics and suggestions based on what you usually buy.
- Stores data on the phone and needs no server. Includes logic, database and screen tests.

<img src="https://raw.githubusercontent.com/dfvesgao/menutask/main/docs/screenshots/demo.gif" alt="MenuTask: checking off items, viewing the menu and opening the statistics" width="240">

`React Native` `Expo` `TypeScript` `SQLite` `Gemini API` `Jest`

### University

**[AirTracker: air quality map viewer for IDEAM](https://github.com/airtrackertpi/airtracker)** · 2026 · team project

Shows air mass trajectories from the HYSPLIT model (NOAA), NASA fire hotspots and IDEAM air quality stations on a single map. It was built for the environmental studies division of IDEAM, Colombia's national weather and environmental institute, with changes requested by its technical staff. I worked on the backend, the frontend and deployment.

- Integration with NOAA, NASA and IDEAM services, using asynchronous tasks and caching to stay within the daily request quota.
- Interactive map and export to Shapefile, KMZ and GeoJSON.
- Windows installer and server deployment with Docker.

![AirTracker map showing the results of a run](https://raw.githubusercontent.com/airtrackertpi/airtracker/main/docs/img/manual/05-resultados-mapa.jpg)

`Django` `PostGIS` `Celery` `Redis` `React` `TypeScript` `Leaflet` `Docker`

**[Argo: AI-generated voice detector](https://github.com/juanrok/Argo)** · 2026 · team of 3

Analyzes a call recording and estimates the risk that the voice is synthetic. I was responsible for the backend and the metrics report.

- FastAPI service that runs the model and stores each analysis as a case, with automated tests and Docker.
- Evaluated on speakers the model had not seen: 8.0% equal error rate (EER), against 41.3% for the baseline.

`Python` `FastAPI` `SQLite` `Docker` `pytest`

## Experience

**Developer at [ITP Apps](https://itpapps.com/)** · March 2023 – present

I work on the Transport solution of a modular ERP. It covers the operations of transport and logistics companies: dispatch and routes, fleet and driver management, maintenance, fuel, service settlement and the documents required by Colombian regulations (RNDC and FUEC).

- Migrated complete features from PHP 5 to PHP 8 and from a monolith to an MVC architecture, improving security and replacing libraries.
- Build new features and integrate the system with external services through REST APIs.
- Talk directly with clients to gather requirements and resolve support cases.
- Part of the team with access to the application's Linux servers, helping with their operation.

`PHP` `JavaScript` `jQuery` `MySQL` `Linux`

## Technologies

| | |
|---|---|
| **Languages** | PHP, JavaScript, TypeScript, HTML, CSS |
| **Frontend** | Angular, Astro, Bootstrap, jQuery |
| **Backend** | REST APIs, Node.js, Firebase, Stripe |
| **Databases** | MySQL, Firestore |
| **Tools** | Git, Linux |
