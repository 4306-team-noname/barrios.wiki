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