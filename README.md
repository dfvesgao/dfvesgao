# Hola, soy Diego Vesga

**Desarrollador web** en Bogotá, Colombia. Trabajo con PHP, JavaScript, TypeScript y Angular, y curso noveno semestre de Ingeniería de Sistemas y Computación en la Universidad Nacional de Colombia.

[Read this in English](README.en.md)

## Proyectos

### Propios

**[MenuTask: lista de compras y menú de la semana](https://github.com/dfvesgao/menutask)** · 2026

App para Android que reemplaza el tablero de la casa. Le tomas una foto, un modelo de IA lee la letra y la app arma la lista por tienda y el menú de la semana.

- Lectura de la foto con Gemini, con revisión antes de guardar y un modelo de respaldo si el principal falla o tarda.
- Dictado por voz, historial, estadísticas y sugerencias según lo que sueles comprar.
- Guarda los datos en el teléfono y no necesita servidor. Tiene pruebas de lógica, base de datos y pantallas.

<img src="https://raw.githubusercontent.com/dfvesgao/menutask/main/docs/screenshots/demo.gif" alt="MenuTask: marcar productos, ver el menú y abrir las estadísticas" width="240">

`React Native` `Expo` `TypeScript` `SQLite` `Gemini API` `Jest`

### Universitarios

**[AirTracker: geovisor de calidad del aire para el IDEAM](https://github.com/airtrackertpi/airtracker)** · 2026 · proyecto en equipo

Reúne en un mapa las trayectorias de masas de aire del modelo HYSPLIT (NOAA), los puntos de calor de la NASA y las estaciones de calidad del aire del IDEAM. Se desarrolló para la Subdirección de Estudios Ambientales del IDEAM, con ajustes pedidos por sus técnicos. Trabajé en el backend, el frontend y el despliegue.

- Integración con los servicios de NOAA, NASA e IDEAM, con tareas asíncronas y caché para cuidar la cuota diaria de consultas.
- Mapa interactivo y exportación a Shapefile, KMZ y GeoJSON.
- Instalador de Windows y despliegue en servidor con Docker.

![Mapa de AirTracker con los resultados de una corrida](https://raw.githubusercontent.com/airtrackertpi/airtracker/main/docs/img/manual/05-resultados-mapa.jpg)

`Django` `PostGIS` `Celery` `Redis` `React` `TypeScript` `Leaflet` `Docker`

**[Argo: detector de voz generada por IA](https://github.com/juanrok/Argo)** · 2026 · equipo de 3 personas

Analiza la grabación de una llamada y calcula el riesgo de que la voz sea sintética. Me encargué del backend y del informe de métricas.

- API en FastAPI que sirve el modelo y guarda cada análisis como un caso, con pruebas automáticas y Docker.
- Evaluación con hablantes que el modelo no vio: tasa de error igual (EER) de 8,0 %, frente a 41,3 % de la línea base.

`Python` `FastAPI` `SQLite` `Docker` `pytest`

## Experiencia

**Desarrollador en [ITP Apps](https://itpapps.com/)** · marzo de 2023 – actualidad

Trabajo en la solución de Transporte de un ERP modular. Cubre la operación de empresas de transporte y logística: despachos y rutas, control de flota y conductores, mantenimiento, combustible, liquidación de servicios y documentos exigidos por la normativa colombiana (RNDC y FUEC).

- Migré funcionalidades completas de PHP 5 a PHP 8 y de un monolito a una arquitectura MVC, con mejoras de seguridad y cambio de librerías.
- Desarrollo funcionalidades nuevas e integro el sistema con servicios externos mediante APIs REST.
- Hablo directamente con los clientes para levantar requerimientos y resolver casos de soporte.
- Formo parte del equipo con acceso a los servidores Linux de la aplicación y apoyo su operación.

`PHP` `JavaScript` `jQuery` `MySQL` `Linux`

## Tecnologías

| | |
|---|---|
| **Lenguajes** | PHP, JavaScript, TypeScript, HTML, CSS |
| **Frontend** | Angular, Astro, Bootstrap, jQuery |
| **Backend** | APIs REST, Node.js, Firebase, Stripe |
| **Bases de datos** | MySQL, Firestore |
| **Herramientas** | Git, Linux |
