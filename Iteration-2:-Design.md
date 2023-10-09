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

### Extended Features
- Ability to choose from multiple analysis methods

## UI Sketches
[![Dashboard](https://github.com/4306-team-noname/barrios/blob/a68ef8f5ea0f99e87c499cc49ef82ff1cb4ed6cf/assets/Dashboard.png)](https://github.com/4306-team-noname/barrios/blob/a68ef8f5ea0f99e87c499cc49ef82ff1cb4ed6cf/assets/Dashboard.png)

[![Usage](https://github.com/4306-team-noname/barrios/blob/a68ef8f5ea0f99e87c499cc49ef82ff1cb4ed6cf/assets/Usage.png)](https://github.com/4306-team-noname/barrios/blob/a68ef8f5ea0f99e87c499cc49ef82ff1cb4ed6cf/assets/Usage.png)

[![Predictions](https://github.com/4306-team-noname/barrios/blob/ddbb4c040b42c9b95bd618d392eb03bb7ca8814e/assets/Predictions2.png)](https://github.com/4306-team-noname/barrios/blob/ddbb4c040b42c9b95bd618d392eb03bb7ca8814e/assets/Predictions2.png)

[![Flight Plan](https://github.com/4306-team-noname/barrios/blob/a68ef8f5ea0f99e87c499cc49ef82ff1cb4ed6cf/assets/FlightPlan.png)](https://github.com/4306-team-noname/barrios/blob/a68ef8f5ea0f99e87c499cc49ef82ff1cb4ed6cf/assets/FlightPlan.png)

[![Upload Data](https://github.com/4306-team-noname/barrios/blob/8662b4d7346404e5b0a1e10318412d4e02c54036/assets/Upload.png)](https://github.com/4306-team-noname/barrios/blob/8662b4d7346404e5b0a1e10318412d4e02c54036/assets/Upload.png)

## Use Cases
### File Upload
[![File Upload Usecase](https://github.com/4306-team-noname/barrios/blob/666b770fecc042f22a44eeed09061e9f494807d6/assets/Barrios-FileUploadUseCase3.drawio.png)](https://github.com/4306-team-noname/barrios/blob/666b770fecc042f22a44eeed09061e9f494807d6/assets/Barrios-FileUploadUseCase3.drawio.png)

### Request Analysis
[![Analysis Request Use Case](https://github.com/4306-team-noname/barrios/blob/b53c08fc84925001670a2666d47eca3773aa6635/assets/Barrios-AnalysisRequestUseCase2.drawio.png)](https://github.com/4306-team-noname/barrios/blob/b53c08fc84925001670a2666d47eca3773aa6635/assets/Barrios-AnalysisRequestUseCase2.drawio.png)

### User Management
[![User management use case](https://github.com/4306-team-noname/barrios/blob/4665087bdb4222f3bde2f6f19af24df5ae57eb1d/assets/Barrios-AuthorizationUseCase.drawio.png)](https://github.com/4306-team-noname/barrios/blob/4665087bdb4222f3bde2f6f19af24df5ae57eb1d/assets/Barrios-AuthorizationUseCase.drawio.png) 

## Key Use Cases
- Upload Barrios user data
- Retrieve stored user data
- View accuracy analysis, forecasting, and optimization with graphical charts
- Retrieve and view past analyses
- Manage users and user roles

## Sequence Diagrams
### Data Upload
<div style="background-color: #000000;">
[![Data Upload Sequence Diagram](https://github.com/4306-team-noname/barrios/blob/18c1477ee5658f541897d4246be2db5944ce1cc1/assets/Barrios_UploadSequence2.drawio.png)](https://github.com/4306-team-noname/barrios/blob/18c1477ee5658f541897d4246be2db5944ce1cc1/assets/Barrios_UploadSequence2.drawio.png)
</div>

### User Signup
[![User Signup Sequence Diagram](https://github.com/4306-team-noname/barrios/blob/910660a8ddab5b50234583a6dc8d643e853364ed/assets/Barrios_SignupSequence2.drawio.png)](https://github.com/4306-team-noname/barrios/blob/910660a8ddab5b50234583a6dc8d643e853364ed/assets/Barrios_SignupSequence2.drawio.png)

## Architecture
The Barrios analytics application will follow a server/client model with a Hypermedia/REST API (i.e., server endpoints respond with HTML fragments rather than JSON. This approach should simplify the client development by restricting the application state to the server. More advanced, "single-page application" style interactivity will be achieved by using [HTMX](https://htmx.org).

The server will be implemented using the [emmett](https://emmett.sh/) framework. Emmett is an HTTP server framework written in Python that will allow the team to organize the code in whatever form necessary without the need to adhere to a framework's choice of architecture. While this may require some additional code, we hope that the effort saved by reducing front-end complexity can be devoted to crafting the server architecture.

The server's architecture will be modeled following a mixed approach that follows aspects of model-view-controller (MVC) and some aspects of a layered approach. The controllers will be the outer or topmost layer, which will respond to HTTP messages sent to various routes as required by UI functionality. Those controllers will call methods on services to coordinate data persistence/retrieval from repositories and instantiation of and communication with models.

Models will either represent optimized, forecast, or analysis data or act as the implementation of various analytics methods. Finally, at the infrastructure level, repositories will act as interfaces to databases — implementations of which will serve to communicate with their specific database drivers — allowing the developers to accommodate different database engines, depending on the client's needs or the current needs of the development process. 

[Pandas](https://pandas.pydata.org/), [Dask](https://www.dask.org/), and [Numpy](https://numpy.org/) will be used to explore, analyze and clean user data and to extract the necessary values for analysis. Services may also use these libraries to transform persisted data for modeling functions.

### Architecture Overview
[![Barrios System Diagram](https://github.com/4306-team-noname/barrios/blob/d27493b93c176d332d9a9103f4d53fe7a0976166/assets/Barrios_SystemDiagram_Enlarged.drawio.png)](https://github.com/4306-team-noname/barrios/blob/d27493b93c176d332d9a9103f4d53fe7a0976166/assets/Barrios_SystemDiagram_Enlarged.drawio.png)

### Deployment Diagram
[![Deployment Diagram](https://github.com/4306-team-noname/barrios/blob/afe8b208b6b31766e90a8f423dda54337c3c96c9/assets/Barrios-DeploymentDiagram.drawio.png)](https://github.com/4306-team-noname/barrios/blob/afe8b208b6b31766e90a8f423dda54337c3c96c9/assets/Barrios-DeploymentDiagram.drawio.png)

## Class Diagrams
### Domain Classes
Domain classes are the base components of the system. Most of them, for example, `User` and `File`, represent application data and have no methods. Some, such as the `Analyzer` classes, only exist to run analyses of a specific type and generate various `Analysis` classes. The `Result` class represents an operation's outcome and will assist in consistent error handling across the application.

Both `Analysis` and `Analyzer` classes are interfaces to be realized by the implementations shown in the diagram.

[![Domain Classes](https://github.com/4306-team-noname/barrios/blob/2989022ea00685d260ac1f9974ebd928f7affb39/assets/Barrios-ClassDiagrams-AnalysisClasses2.drawio.png)](https://github.com/4306-team-noname/barrios/blob/2989022ea00685d260ac1f9974ebd928f7affb39/assets/Barrios-ClassDiagrams-AnalysisClasses2.drawio.png)
### Service Classes
Service classes, such as controllers, services, and repositories, will be implemented using basic dependency injection. As such, their relationships are modeled as dependencies.
#### User Service
[![User Service Classes](https://github.com/4306-team-noname/barrios/blob/971af10e5be31b97abe45fb8aef4a4eea4e25a8f/assets/Barrios-ClassDiagrams-Users.drawio.png)](https://github.com/4306-team-noname/barrios/blob/971af10e5be31b97abe45fb8aef4a4eea4e25a8f/assets/Barrios-ClassDiagrams-Users.drawio.png)
#### Analysis Service
[![Analysis Classes](https://github.com/4306-team-noname/barrios/blob/971af10e5be31b97abe45fb8aef4a4eea4e25a8f/assets/Barrios-ClassDiagrams-Analysis.drawio.png)](https://github.com/4306-team-noname/barrios/blob/971af10e5be31b97abe45fb8aef4a4eea4e25a8f/assets/Barrios-ClassDiagrams-Analysis.drawio.png)
### Data Service
[![User Data Service Classes](https://github.com/4306-team-noname/barrios/blob/971af10e5be31b97abe45fb8aef4a4eea4e25a8f/assets/Barrios-ClassDiagrams-UserData.drawio.png)](https://github.com/4306-team-noname/barrios/blob/971af10e5be31b97abe45fb8aef4a4eea4e25a8f/assets/Barrios-ClassDiagrams-UserData.drawio.png)
## Project Timeline

[GitHub Project Roadmap](https://github.com/orgs/4306-team-noname/projects/1/views/1)

[![Project Roadmap Screenshot](https://github.com/4306-team-noname/barrios/blob/c54d1446aac4f6b989154ca37d3a268baf87d79c/assets/Barrios_Roadmap.png)](https://github.com/orgs/4306-team-noname/projects/1/views/1)