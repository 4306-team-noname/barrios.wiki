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

- [Django](https://www.djangoproject.com/): A "full-stack" web framework written in Python
- [HTMX](https://htmx.org/docs/): A client-side JavaScript library that enhances HTML for easy communication with the server
- [Hypermedia APIs vs. Data APIs](https://htmx.org/essays/hypermedia-apis-vs-data-apis/)
- [PostgreSQL](https://www.postgresql.org/docs/): A relational SQL database
- [Pandas](https://pandas.pydata.org/docs/user_guide/index.html): A Python library for exploring and manipulating tabular data
- [Prophet](https://facebook.github.io/prophet/docs/quick_start.html): A forecasting algorithm
- [SciPy](https://scipy.org/): A collection of algorithms that include optimization functions
- [Docker](https://docs.docker.com/): Virtualization software commonly used to deploy web applications

### v. Overview

The ISS analysis tool will give Barrios analysts the ability to quickly transform user-provided data into three types of analysis: prior prediction accuracy assessment, logistics optimization, and predictive modeling.

## 2. Current software architecture

The current architecture is, for the most part, dictated by the architecture of the Django web framework. This framework follows a "Model-View-Controller" pattern, though it uses different names for each component of that pattern internally. Django provides the `View` class as a traditional controller and a `Template` as a view. `Models` remain the same in Django as in traditional MVC.

## 3. Proposed software architecture

### i. Overview

As stated above, the architecture will be based on a variation of `MVC,` and the organization of each architecture component will be centered around individual use cases that follow the application's user interface. Each discrete page presented through the application interface is represented within the system's directory structure as what Django refers to as an `App.` In practical terminology, an `App` is simply a subdirectory within the project containing the views, models, and associated complimentary classes or functionality to help everything work together.

```bash
# An example use case or "App" directory

├── data
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── migrations
│   ├── models
│   ├── tests
│   ├── urls.py
│   ├── utils
│   └── views.py
```

With this structure, views respond to HTTP requests sent from a browser-based HTML interface augmented with the [HTMX](https://htmx.org) library and coordinate the creation of optimization analysis and predictive modeling through models that use either the [Pandas](https://pandas.pydata.org) data library, [SciPy](https://scipy.org/), and the [Prophet](https://facebook.github.io/prophet/docs/quick_start.html) algorithm. The system will also facilitate uploading and storing client-generated data using [PostgreSQL](https://www.postgresql.org/docs/).

### ii. Subsystem decomposition

This high-level overview of the ISS analysis system is based on the architecture of the Django HTTP framework. `Apps` within the larger server application contain `Views` and `Models.` `Views` coordinate between `Models,` `Templates,` and the user interface on the client's browser. `Models` represent different types of data needed for user management and analysis, and they coordinate the persistence and retrieval of data from the database. A detailed definition of these interactions will be shown in this document's __Subsystem Services__ section.

![Barrios Subsystem Decomposition](https://github.com/4306-team-noname/barrios/blob/c04f933c59b275dd26820d1479067c712bcb1dee/assets/Iteration5/Barrios_SubsystemDecomposition_Full.png)

### iii. Hardware/Software Mapping

The system will be packaged for deployment on either cloud or on-premises machines using [Docker](https://docs.docker.com/) containers. A PostgreSQL server will be required, which can be locally installed on the host machine or accessed through a connection to a remote PostgreSQL server. For the sake of simplicity, the PostgreSQL requirement is shown as a local installation below.

![Barrios Deployment Diagram](https://github.com/4306-team-noname/barrios/blob/997c9af848eee2d31ebfe90ce5a39c8bdb868edc/assets/Iteration5/Barrios_DeploymentDiagram.png)

### iv. Persistent Data Management
#### User Data and File Storage Entities

The following set of entities, with the exception of `uploads,` represents the datatypes contained in the client's data that is not specifically time-series data. The majority of the entities in this set are related by a category ID or a category name. Not all references to a category ID or a category name share the same nomenclature, requiring the inclusion of the relation table "categories."

![Entities Related by Item Category](https://github.com/4306-team-noname/barrios/blob/9170f084050453480b1856e0a3c04331569b8097/assets/Iteration5/Barrios_ERD_Category.png)

#### Time Series Entities

The following entities represent user data that follows a time-series structure. Most of the entities are not related, with the exception of the two crew flight plan tables — `iss_flight_plan_crews` and `iss_flight_plan_crew_nationality_lookup.`

![Time Series Entities](https://github.com/4306-team-noname/barrios/blob/9170f084050453480b1856e0a3c04331569b8097/assets/Iteration5/Barrios_ERD_TimeSeries.png)

#### Analysis Entities

Three of the following entities are designed to record the results of different analysis functions. Depending on which type of analysis — usage, optimization, or forecast — some of these entities are related to entities defined earlier. All three entities are related by `category_id.`

![Analysis Entities](https://github.com/4306-team-noname/barrios/blob/7ecda4005b46cf4b056101f5d7a4d60bd4ce0e60/assets/Iteration5/Barrios_ERD_Analyses.png)

#### User and Django-Specific Entities

The Django framework provides these entities for user management, authentication, and database migrations. The only modification made by Team Noname was the creation of a `CustomUser,` which is suggested by the Django documentation as a means to facilitate the addition of custom fields onto the default `User` model.

![User and Django Specific Entities](https://github.com/4306-team-noname/barrios/blob/9170f084050453480b1856e0a3c04331569b8097/assets/Iteration5/Barrios_ERD_UserDjango.png)

### v. Access control and security

__Access matrix__

| Role    | Analyses            | View Files | Upload Data         | Manage Users |
| ------- | ------------------- | ---------- | ------------------- | ------------ |
| Viewer  | Read                |            |                     |              |
| Analyst | Read/Write/Execute  | Read       | Read/Write/Execute  |              |
| Admin   | Read/Write/Execute  | Read       | Read/Write/Execute  | Read/Write   |

### vi. Global software control

Global software control for this system will be handled with a server-client architecture implemented using the [Django](https://www.djangoproject.com/) web framework. This will allow the server to respond to HTTP requests from a browser with HTML templates. These templates will be augmented using the [HTMX](https://htmx.org) library.

Synchronization between the browser and server will be handled via HTTP. Rather than issuing responses using an intermediate language like `JSON`, server endpoints will respond with HTML. This will be possible by using [HTMX](https://htmx.org), a small JavaScript library that makes asynchronous calls to a web server and replaces appropriate sections of the `DOM` with the server's response. This removes the need for a client-side JavaScript framework and reduces the overall complexity of the application by ensuring all application state remains on the server.

### vii. Boundary conditions

__Startup__
The server software will run on what is essentially an infinite loop, waiting for HTTP requests. The true system, however, will start up when a client makes a request. If that request is targeted at a valid route, the request will be processed by a controller. If not, the system will return a 404 error.

__Errors__
All exceptions will be collected in an error log for additional analysis by developers. If the exception is severe enough that it fails to process a client request properly, it will be returned to the client as an error message with an HTTP status code.

__Shut down__
When a client ends a session, the system will ensure all active database connections used in client requests are closed and that any ongoing transactions are committed to the database.

## 4. Subsystem services

### Accounts Subsystem

![Accounts Subsystem](https://github.com/4306-team-noname/barrios/blob/c71a1e1a52e836631fbd5a58d016db19f6246964/assets/Iteration5/Accounts_Subsystem.png)

### Dashboard Subsystem

![Dashboard Subsystem](https://github.com/4306-team-noname/barrios/blob/b62a5997b47c7ec101d08578e6ade96767a01941/assets/Iteration5/Dashboard_Subsystem.png)

### Data Subsystem

![Data Subsystem](https://github.com/4306-team-noname/barrios/blob/d562bd3a31fd818970d096d07d710571bbaa69ee/assets/Iteration5/Data_Subsystem.png)

### Usage Subsystem

![Usage Subsystem](https://github.com/4306-team-noname/barrios/blob/cfd6e240816a70076992402aaf8813b0375801dd/assets/Iteration5/Usage_Subsystem.png)

### Optimization Subsystem

![Optimization Subsystem](https://github.com/4306-team-noname/barrios/blob/c44ed64c1b2cbb8fd85247ab58d300afd816118c/assets/Iteration5/Optimization_Subsystem.png)

## Forecast Subsystem

![Forecast Subsystem](https://github.com/4306-team-noname/barrios/blob/c44ed64c1b2cbb8fd85247ab58d300afd816118c/assets/Iteration5/Forecast_Subsystem.png)

## 5. Implementation

__A high-level overview of each subsystem ("App") and the developers responsible for each.__

```bash
.
├── accounts - Jeremy/Jeff
├── barrios - Project.Framework specific
├── dashboard - Jeremy/Jeff
├── data - Jeremy/Jeff
├── forecast - Jonathan/Jeff/Jeremy
├── home - Jeremy/Jeff
├── static - Static files
├── supply - Carlos/Jeff/Jeremy
├── templates - HTML Pages - Jeremy/Jeff
└── usage - Josue/Jeff/Jeremy
```
__A detailed view of the project and the files within__

```bash
.
├── accounts
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── migrations
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── barrios
│   ├── asgi.py
│   ├── middleware.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── dashboard
│   ├── admin.py
│   ├── apps.py
│   ├── tests.py
│   ├── urls.py
│   ├── views
│   └── views.py
├── data
│   ├── admin.py
│   ├── apps.py
│   ├── forms.py
│   ├── migrations
│   ├── models
│   ├── tests
│   ├── urls.py
│   ├── utils
│   └── views.py
├── forecast
│   ├── admin.py
│   ├── apps.py
│   ├── migrations
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── home
│   ├── admin.py
│   ├── apps.py
│   ├── migrations
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── manage.py
├── static
│   ├── favicon.svg
│   ├── scripts
│   └── style
├── supply
│   ├── admin.py
│   ├── apps.py
│   ├── migrations
│   ├── models.py
│   ├── tests.py
│   ├── urls.py
│   └── views.py
├── templates
│   ├── assets
│   ├── base.html
│   ├── components
│   ├── dashboard_layout.html
│   ├── index.html
│   └── pages
└── usage
    ├── admin.py
    ├── apps.py
    ├── migrations
    ├── models.py
    ├── tests.py
    ├── urls.py
    └── views.py

```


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

### Project Roadmap

![Roadmap](https://github.com/4306-team-noname/barrios/blob/a4fa36f9bc7ec8d85d6d7e8cde3ffac7f64c9acd/assets/Iteration5/Roadmap.png)