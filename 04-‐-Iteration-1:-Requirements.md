## Barrios Technology - Forecasting and Prediction Modeling

## Team Noname

[Jonathan Morgan](https://github.com/jmorgan28-01)

[Carlos Cardenas](https://github.com/arcxcc)

[Josue Lozano](https://github.com/jlozano23)

[Jeremy Miles](https://github.com/jeremyjmiles)

[Jeff Caldwell](https://github.com/nemo-omen)

## Vision Statement
Team Noname plans to provide Barrios Technology with a web application that gives users access to predictive modeling and forecasts based on past ISS consumables data. The application's interface will allow users to upload datasets and view flight plans that include analysis of past outcomes and future predictions.

## Features
- "Dashboard" home page that presents an overview of relevant data
- Detailed reports on historical usage rates and predictive modeling
- An upload mechanism that allows the user to update the data that analysis and modeling is based on


## UML Use Case Diagrams
![](https://github.com/4306-team-noname/barrios/blob/main/Barrios-UML.drawio.png)

## UI Sketches
![Barrios Dashboard](https://github.com/4306-team-noname/barrios/blob/03ee520b9e993fbf14153a2455505a6bdd26084a/Dashboard2.png)

## Key Use Cases
Predictive Modeling: An algorithm utilizing historical data will predict outcomes based on new client-entered data.

## Architecture
- A browser-based client that uses [HTMX](https://htmx.org/) or, if necessary, a front-end framework like [Svelte](https://svelte.dev) to present an interactive dashboard to users.
- A Python-based web server that uses [Sanic](https://sanic.dev/en/) to handle incoming client requests and route those requests to the necessary predictive modeling and analytics functions.
- Analysis and predictive modeling algorithms that use Python libraries like [pandas](https://pandas.pydata.org/), [dask](https://www.dask.org/), and [prophet](https://facebook.github.io/prophet/).
- Potentially, a SQL database to store historical data and current analysis and modeling.
- Docker containers will be used to deploy the application to a hosting provider for demonstration purposes. The same containers will be provided to the client with instructions for installation.