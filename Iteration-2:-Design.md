## Barrios Technology - Forecasting and Prediction Modeling

## Team Noname

[Jonathan Morgan](https://github.com/jmorgan28-01)

[Carlos Cardenas](https://github.com/arcxcc)

[Josue Lozano](https://github.com/jlozano23)

[Jeremy Miles](https://github.com/jeremymiles)

[Jeff Caldwell](https://github.com/nemo-omen)

## Vision Statement
Team Noname plans to provide Barrios Technology with a web application that gives users access to predictive modeling and forecasts based on past ISS consumables data. The application's interface will allow users to update past consumables data and view a dashboard that includes analysis of past outcomes and future predictions.

## Features
- Interactive dashboard that will include:
    - A high-level overview of all current analyses and predictions
    - The ability to upload updated datasets for adjusted analyses and predictions
    - Detailed views of usage analysis, resupply predictions, and a detailed flight plan
- REST API that will include:
    - Controller-based routing that will:
        - Accept requests from the browser client
        - Use request parameters to call methods on analysis and prediction models
        - Coordinate data persistence through services or repositories
        - Respond with either structured JSON data or a hypermedia representation of the data's state
    - Models that will operate on data provided by the controller via a service or repository
    - Services/repositories whose only responsibility will be to provide an interface to the persistence infrastructure
- Database that will provide the ability to:
    - Store, update and retrieve user-provided datasets
    - Store, update and retrieve prediction and analysis results

## Use Case Diagram
![Use Case Diagram](https://github.com/4306-team-noname/barrios/blob/750ef0c0ab5d451f386da2a90ad60e5497584dc7/Iteration2_UseCaseDiagram_BoGrid.png)

## Sequence Diagrams
### Data Upload
![Data Upload Sequence Diagram](https://github.com/4306-team-noname/barrios/blob/021750e9d6aa0ee4481765b1c7cc572982cc91c5/Barrios_UploadSequence_Scaled_NoBG.drawio.png)

## Architecture

### Overview
