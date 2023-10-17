## Barrios Technology - Forecasting and Prediction Modeling

## Team Noname

[Jonathan Morgan](https://github.com/jmorgan28-01)

[Carlos Cardenas](https://github.com/arcxcc)

[Josue Lozano](https://github.com/jlozano23)

[Jeremy Miles](https://github.com/jeremyjmiles)

[Jeff Caldwell](https://github.com/nemo-omen)

## Introduction

### i. Purpose of the system
The ISS analysis tool is a web application that provides analysts at Barrios, an aerospace company, with logistics optimization, usage forecasting, and prediction accuracy analysis surrounding consumable delivery to the International Space Station (ISS).

### ii. Scope of the system
The system encompasses secure data input and transport via HTTP, data storage in a relational database, prediction accuracy analysis, logistics optimization analysis, and predictive modeling. All system functionality will be presented to users through a simplified and intuitive web-based interface.

### iii. Objectives and success criteria of the project

### iv. Definitions, acronyms, and abbreviations
- __ISS__: International Space Station
- __IMS__: Inventory Management System - Barrios' ISS inventory management datastore
- __ORM__: Object Relational Mapper - A framework-specific set of classes and methods for interacting with a database

### v. References
- [Emmett](https://emmett.sh/docs/2.2.x): A "full-stack" web framework written in Python
- [HTMX](https://htmx.org/docs/): A client-side JavaScript library that enhances HTML for easy communication with the server
- [PostgreSQL](https://www.postgresql.org/docs/): A relational SQL database
- [Pandas](https://pandas.pydata.org/docs/user_guide/index.html): A Python library for exploring and manipulating tabular data
- [Prophet](https://facebook.github.io/prophet/docs/quick_start.html): A forecasting algorithm

### vi. Overview
The ISS analysis tool will give Barrios analysts the ability to quickly transform user-provided data into three types of analysis: prior prediction accuracy assessment, logistics optimization, and predictive modeling.

## Current System
The current system is a simplified approach based on the requirements defined in [iteration 2](https://github.com/4306-team-noname/barrios/wiki/Iteration-2:-Design). With this iteration, the code's focus is basic file upload and user data persistence. Additional work is underway to prototype predictive modeling, optimization, and accuracy analysis functionality that will be integrated into the application during a future iteration.

## Proposed System
The proposed system will use an HTTP server framework named [Emmett](https://emmett.sh) to facilitate a basic Model-View-Controller application structure. With this structure, controllers will respond to HTTP requests and coordinate 
### i. Overview

### ii. Functional Requirements
- Data upload, validation, and persistence functionality
- Accuracy analysis, logistics optimization, and predictive modeling algorithms
- Intuitive and aesthetically pleasing user interface

### iii. Non-functional requirements

#### a. Usability
__Interface:__

- The web application should have an intuitive and appealing user interface that works on various screen sizes.

__User management:__

- Administrators should be able to create additional users with different levels of access.

__Account management:__

- Users should be able to log in, log out, and reset their passwords.

__Ease of use:__

- Users should be able to upload and verify data in a straightforward and intuitive way. Additionally, users should be able to view analyses in a high-level overview and have access to more detailed views of each analysis.


#### b. Reliability

__Data:__

- User data should be persisted to the appropriate database table and stored as a redundant flat file on the filesystem.

#### c. Performance

__Client performance:__

- Consideration for browser performance and interface response times should be paramount. Undue amounts of JavaScript should be avoided.
- The display of large amounts of tabular data should be approached iteratively — using pagination or "infinite scrolling" to load smaller subsets of the data at a time.
- Visualizations should be lightweight.

__Server performance:__

- Persistence of user data should be fast, especially in the face of multi-gigabyte source uploads. 
- Analysis functions should take every measure to perform as quickly as possible.

#### d. Supportability
- The application will be easy to use on any modern web browser.
- Documentation of the underlying application code and application deployment guidance will be provided.

#### e. Implementation
- Must work well in all modern browsers.

#### f. Interface
- The interface should be responsive.
- The interface should look good and communicate intention.

#### g. Packaging
- The system will be deployed to cloud-based infrastructure using a containerized environment for the server.
- Could infrastructure must include a PostgreSQL database.

#### h. Legal
- The system should use open source libraries with permissive licensing.
- Client data should remain confidential
- Student should remain the intellectual property of the students
### iv. System Models

#### a. Scenarios

__User Login Scenario__

![User login flow diagram](https://github.com/4306-team-noname/barrios/blob/5d09635a9bbd1e730a2a3b7c23f46352e67ce8b9/assets/Iteration3/Barrios-SigninFlow.png)

__File Upload Scenario__

![Data upload flow diagram](https://github.com/4306-team-noname/barrios/blob/65c3d667876cd078c86b05a137fe522b17b2f89c/assets/Iteration3/Barrios-FileUploadFlow.drawio.png)

__Request Analysis Scenario__
![Analysis request flow diagram](https://github.com/4306-team-noname/barrios/blob/9b7aabe013affb8c1214cbd4b8d610b680ab6c3f/assets/Iteration3/Barrios-AnalysisFlowDiagram.png)

#### b. Use case model
__Upload Data Use Case__

![Upload Data Use Case](https://github.com/4306-team-noname/barrios/blob/9acc9fe86047e2cec931e1551dfe3920f1b2eed3/assets/Iteration3/Barrios_UploadData_UseCase.drawio.png)

__Analysis Use Case__
![Analysis Use case diagram](https://github.com/4306-team-noname/barrios/blob/35972f1f42fd99f741d803e7b5ccf660896e3e7d/assets/Iteration3/Barrios_RequestAnalysis_UseCase.drawio.png)

#### c. Object model
![Obhect Model](https://github.com/4306-team-noname/barrios/blob/7573f0e2c70d444978faf7ac0e20bd806972e3c5/assets/Iteration3/Barrios-ObjectModel.drawio.png)

#### d. User interface - screen mock-ups
[![Dashboard](https://github.com/4306-team-noname/barrios/blob/a68ef8f5ea0f99e87c499cc49ef82ff1cb4ed6cf/assets/Dashboard.png)](https://github.com/4306-team-noname/barrios/blob/a68ef8f5ea0f99e87c499cc49ef82ff1cb4ed6cf/assets/Dashboard.png)

[![Usage](https://github.com/4306-team-noname/barrios/blob/a68ef8f5ea0f99e87c499cc49ef82ff1cb4ed6cf/assets/Usage.png)](https://github.com/4306-team-noname/barrios/blob/a68ef8f5ea0f99e87c499cc49ef82ff1cb4ed6cf/assets/Usage.png)

[![Predictions](https://github.com/4306-team-noname/barrios/blob/ddbb4c040b42c9b95bd618d392eb03bb7ca8814e/assets/Predictions2.png)](https://github.com/4306-team-noname/barrios/blob/ddbb4c040b42c9b95bd618d392eb03bb7ca8814e/assets/Predictions2.png)

[![Flight Plan](https://github.com/4306-team-noname/barrios/blob/a68ef8f5ea0f99e87c499cc49ef82ff1cb4ed6cf/assets/FlightPlan.png)](https://github.com/4306-team-noname/barrios/blob/a68ef8f5ea0f99e87c499cc49ef82ff1cb4ed6cf/assets/FlightPlan.png)

[![Upload Data](https://github.com/4306-team-noname/barrios/blob/8662b4d7346404e5b0a1e10318412d4e02c54036/assets/Upload.png)](https://github.com/4306-team-noname/barrios/blob/8662b4d7346404e5b0a1e10318412d4e02c54036/assets/Upload.png)

## Glossary
__Prophet__: A timeseries forecasting algorithm developed by Facebook/Meta
__Emmett__: A Python web framework that provides routing (controllers), templating (views), and models. The framework also includes an "object relational mapper" for working with relational databases.
__Object Relational Mapper__: Library with methods or functions for interacting with a database without the need for writing queries directly.
__Inventory Management System (IMS)__: The database/datastore used by Barrios for tracking logistics and consumables for the International Space Station.


## First Iteration
Much of this iteration has been centered around exploring the client data, prototyping analysis functions, and implementing basic functionality.

1. Implemented the beginnings of a file upload mechanism, which currently takes multipart form data, saves a file to the filesystem, and reads the field names of the provided tabular data. In the future, these field names will be used to determine which `UserData` table to save the user data to.

__Data Controller__ - [Upload Route](https://github.com/4306-team-noname/barrios/blob/main/src/controllers/data.py#L18)

![Upload Route Code](https://github.com/4306-team-noname/barrios/blob/89c1f5fa75f76d8602362938c1a9caf62a20f49f/assets/Iteration3/Barrios-UploadRoute.png)

__Prophet Algorithm__ - [Prototype Notebook]

![Prophet Prototype](https://github.com/4306-team-noname/barrios/blob/89c1f5fa75f76d8602362938c1a9caf62a20f49f/assets/Iteration3/Barrios-ProphetPrototype.png)