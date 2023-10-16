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

#### b. Reliability

#### c. Performance

#### d. Supportability

#### e. Implementation

#### f. Interface

#### g. Packaging

#### h. Legal

### iv. System Models

#### a. Scenarios

#### b. Use case model

#### c. Object model

#### d. Dynamic model

#### e. User interface - navigational paths and screen mock-ups

## Glossary