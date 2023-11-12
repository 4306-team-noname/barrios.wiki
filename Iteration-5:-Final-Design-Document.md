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

![Barrios Subsystem Decomposition](https://github.com/4306-team-noname/barrios/blob/af7064664abd9fc5d1ee445a012c006f5bc3e5b1/assets/Iteration5/Barrios_SubsystemDecomposition.png)

### iii. Hardware/Software Mapping

The system will be packaged for deployment on either cloud or on-premises machines using [Docker](https://docs.docker.com/) containers. A PostgreSQL server will be required, which can be locally installed on the host machine or accessed through a connection to a remote PostgreSQL server. For the sake of simplicity, the PostgreSQL requirement is shown as a local installation below.

![Barrios Deployment Diagram](https://github.com/4306-team-noname/barrios/blob/922f389b1cce752f37c85370c8661beb55420249/assets/Iteration5/Barrios_DeploymentDiagram_2.png)

### iv. Persistent Data Management
#### Entities Related by Item Category

![Entities Related by Item Category](https://github.com/4306-team-noname/barrios/blob/9170f084050453480b1856e0a3c04331569b8097/assets/Iteration5/Barrios_ERD_Category.png)

#### Time Series Entities

![Time Series Entities](https://github.com/4306-team-noname/barrios/blob/9170f084050453480b1856e0a3c04331569b8097/assets/Iteration5/Barrios_ERD_TimeSeries.png)

#### User and Django-Specific Entities

![User and Django Specific Entities](https://github.com/4306-team-noname/barrios/blob/9170f084050453480b1856e0a3c04331569b8097/assets/Iteration5/Barrios_ERD_UserDjango.png)

### v. Access control and security

__Access matrix__

| Role    | Analyses            | View Files | Upload Data         | Manage Users |
| ------- | ------------------- | ---------- | ------------------- | ------------ |
| Viewer  | Read                |            |                     |              |
| Analyst | Read/Write/Execute  | Read       | Read/Write/Execute  |              |
| Admin   | Read/Write/Execute  | Read       | Read/Write/Execute  | Read/Write   |

