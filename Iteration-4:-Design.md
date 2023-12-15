## Barrios Technology - Forecasting and Prediction Modeling

## Team Noname

[Jonathan Morgan](https://github.com/jmorgan28-01)

[Carlos Cardenas](https://github.com/arcxcc)

[Josue Lozano](https://github.com/jlozano23)

[Jeremy Miles](https://github.com/jeremyjmiles)

[Jeff Caldwell](https://github.com/nemo-omen)

## 1. Introduction

### i. Purpose of the system
The ISS analysis tool is a web application that provides analysts at Barrios, an aerospace company, with logistics optimization, usage forecasting, and prediction accuracy analysis surrounding consumable delivery to the International Space Station (ISS).

### ii. Design goals
1. Provide a clean, usable, intuitive interface for Barrios employees to upload user-generated data and view analysis results.
2. Provide accurate and useful analyses, including supply-chain optimization, predictive modeling, and prediction accuracy analysis.

### iii. Definitions, acronyms, and abbreviations

- __ISS__: International Space Station
- __IMS__: Inventory Management System - Barrios' ISS inventory management datastore
- __ORM__: Object Relational Mapper - A framework-specific set of classes and methods for interacting with a database
- __ASGI__: Asynchronous Server Gateway Interface - An asynchronous calling convention for Python web servers
- __DOM__: The _Document Object Model_ - A data structure that represents an `HTML` document.

### iv. References

- [Emmett](https://emmett.sh/docs/2.2.x): A "full-stack" web framework written in Python
- [HTMX](https://htmx.org/docs/): A client-side JavaScript library that enhances HTML for easy communication with the server
- [Hypermedia APIs vs. Data APIs](https://htmx.org/essays/hypermedia-apis-vs-data-apis/)
- [PostgreSQL](https://www.postgresql.org/docs/): A relational SQL database
- [Pandas](https://pandas.pydata.org/docs/user_guide/index.html): A Python library for exploring and manipulating tabular data
- [DuckDB](https://duckdb.org/): An analytical database system that allows developers to run SQL queries directly on flat CSV files
- [Prophet](https://facebook.github.io/prophet/docs/quick_start.html): A forecasting algorithm

### v. Overview

The ISS analysis tool will give Barrios analysts the ability to quickly transform user-provided data into three types of analysis: prior prediction accuracy assessment, logistics optimization, and predictive modeling.

## 2. Current software architecture

The current architecture is based on a `Model-View-Controller` architecture. HTTP requests to the server will be handled by `Controllers`, which will coordinate with `Models` to generate or persist analyses based on how the user interacts with `Views`. In its current state, the system handles basic file uploads and the persistence of user-provided data to 

## 3. Proposed software architecture
The proposed system has not changed since it was proposed in [Iteration 3](https://github.com/4306-team-noname/barrios/wiki/Iteration-3:-RAD-and-First-Implementation), with the exception that the proposed system might use [DuckDB]() for performant, on-the-fly analysis of user-provided `CSV` files. The system will also use an HTTP server framework named [Emmett](https://emmett.sh) to facilitate a basic Model-View-Controller application structure. With this structure, controllers will respond to HTTP requests sent from a browser-based HTML interface augmented with the [HTMX](https://htmx.org) library and coordinate the creation of optimization analysis and predictive modeling using either the [Pandas](https://pandas.pydata.org) data library or [DuckDB](https://duckdb.org/) and the [Prophet](https://facebook.github.io/prophet/docs/quick_start.html) algorithm. The system will also facilitate uploading and storing client-generated data using [PostgreSQL](https://www.postgresql.org/docs/).

### i. Overview

### ii. Subsystem decomposition

![Subsystem Diagram](https://github.com/4306-team-noname/barrios/blob/d710303c81f762e6d4f9f2f0851caebb8685fa38/assets/Iteration4/Barrios_SubsystemDiagram.png)

### iii. Hardware/software mapping
![Deployment Diagram](https://github.com/4306-team-noname/barrios/blob/3d8256f31db9b64a811e366a8d54d71d2c63066e/assets/Iteration2/Barrios-DeploymentDiagram.drawio.png)

### iv. Persistent data management

#### Entity Relation Diagrams

__Auth & User__

![Auth ERD](https://github.com/4306-team-noname/barrios/blob/3d8256f31db9b64a811e366a8d54d71d2c63066e/assets/Iteration4/Barrios_Auth_ERD.png)

__Flight Plans__

![Flight Plan ERD](https://github.com/4306-team-noname/barrios/blob/3d8256f31db9b64a811e366a8d54d71d2c63066e/assets/Iteration4/Barrios_Flightplan_ERD.png)

__Inventory Management System Overview__

![IMS ERD Overview](https://github.com/4306-team-noname/barrios/blob/3d8256f31db9b64a811e366a8d54d71d2c63066e/assets/Iteration4/Barrios_IMS_Relations_ERD.png)

__Inventory Management Detail__

![IMS Detail 1](https://github.com/4306-team-noname/barrios/blob/3d8256f31db9b64a811e366a8d54d71d2c63066e/assets/Iteration4/Barrios_IMS_Relations_ERD_Detail_1.png)

![IMS Detail 2](https://github.com/4306-team-noname/barrios/blob/3d8256f31db9b64a811e366a8d54d71d2c63066e/assets/Iteration4/Barrios_IMS_Relations_ERD_Detail_2.png)

__Other Tables__

![Other Tables ERD](https://github.com/4306-team-noname/barrios/blob/3d8256f31db9b64a811e366a8d54d71d2c63066e/assets/Iteration4/Barrios_OtherTables_ERD.png)

### v. Access control and security

__Access matrix__

| Role    | Analyses            | View Files | Upload Data         | Manage Users |
| ------- | ------------------- | ---------- | ------------------- | ------------ |
| Viewer  | Read                |            |                     |              |
| Analyst | Read/Write/Execute  | Read       | Read/Write/Execute  |              |
| Admin   | Read/Write/Execute  | Read       | Read/Write/Execute  | Read/Write   |


### vi. Global software control

Global software control for this system will be handled with a server-client architecture implemented using the [Emmett](https://emmett.sh) web framework. This will allow the server to respond to HTTP requests from a browser with HTML templates. These templates will be augmented using the [HTMX](https://htmx.org) library.

Requests from the browser will be handled asynchronously by the server, allowing the system to respond to a larger number of requests than a synchronous server. This is made possible because the Emmett framework follows the `ASGI,` or [Asynchronous Server Gateway Interface](https://en.wikipedia.org/wiki/Asynchronous_Server_Gateway_Interface) convention. This convention allows web server software to respond to numerous concurrent requests without the need to enlist additional processes, which will save expensive computing resources.

Synchronization between the browser and server will be handled like traditional HTTP servers. Rather than issuing responses using an intermediate language like `JSON`, server endpoints will respond with HTML. This will be possible by using [HTMX](https://htmx.org), a small JavaScript library that makes asynchronous calls to a web server and replaces appropriate sections of the `DOM` with the server's response. This removes the need for a client-side JavaScript framework and reduces the overall complexity of the application by ensuring all application state remains on the server.

### vii. Boundary conditions

__Startup__
The server software will run on what is essentially an infinite loop, waiting for HTTP requests. The true system, however, will start up when a client makes a request. If that request is targeted at a valid route, the request will be processed by a controller. If not, the system will return a 404 error.

__Errors__
All exceptions will be collected in an error log for additional analysis by developers. If the exception is severe enough that it fails to process a client request properly, it will be returned to the client as an error message with an HTTP status code.

__Shut down__
When a client ends a session, the system will ensure all active database connections used in client requests are closed and that any ongoing transactions are committed to the database.

## 4. Subsystem services

__Controllers__

![Controllers](https://github.com/4306-team-noname/barrios/blob/6f0950b4f122a4ff844f6ebdbd1b84eb72dd5b60/assets/Iteration4/Barrios_SubsystemServices_Controllers.png)

__Models__

![Models](https://github.com/4306-team-noname/barrios/blob/a5caac4e4bc6363b6255f21e7eb0cae710d2eaaa/assets/Iteration4/Copy%20of%20Barrios_SubsystemServices_Models.drawio.png)

__Analyzers and Analysis__

![Analyzers and Analysis](https://github.com/4306-team-noname/barrios/blob/04da5d50ce9358b48c87da264c8e8fd0e481262b/assets/Iteration4/Barrios-AnalysisClasses.png)

## Glossary

__ISS__: International Space Station

__IMS__: Inventory Management System - Barrios' ISS inventory management datastore

__ORM__: Object Relational Mapper - A framework-specific set of classes and methods for interacting with a database

__ASGI__: Asynchronous Server Gateway Interface - An asynchronous calling convention for Python web servers

__HTTP__: Hypertext Transfer Protocol - The messaging and networking protocol used to request and deliver hypermedia on the web

__HTML__: Hypertext Markup Language - A language used to define hypertext documents for use by a web browser

__DOM__: The Document Object Model - A data structure representing an HTML document and all of the elements contained therein.

__PostgreSQL__: A popular relational database

## Appendix

[![GitHub Roadmap](https://github.com/4306-team-noname/barrios/blob/1c8e4a4bb7e761eccf0ac28eb100d3da6308e30a/assets/Iteration4/Roadmap_Iteration4.png)](https://github.com/orgs/4306-team-noname/projects/1/views/1)