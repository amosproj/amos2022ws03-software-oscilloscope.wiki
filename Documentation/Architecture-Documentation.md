# Software Architecture Document

## Table of Contents
1. Introduction
    1. Scope
    2. Definitions, Abbreviations
    3. References
    4. Bill of Materials
2. Requirements
3. Architecture
    1. Architectural Goals and Constraints
    2. Archituctural Representation
        1. Use Case View
        2. Logical View
        3. Process View
        4. Deployment View
        5. Implementation View

## 1. Introduction
This document contains information about the 

### 1.1 Scope
This document applies to the software project SOSCI

### 1.2 Definitions, Abbreviations
|Abbreviation|Definition|
|------------|----------|
|SOSCI|Project name, Software Oscilloscope|
|GUI| Graphical User Interface|

### 1.3 References
|Reference|Description|
|------------|----------|
|User Documentation |---|
|Build Documentation | ---|
|PKR1|Kruchten, Phillipe B.,  The 4+1 View Model of Architecture, IEEE Software, vol. 12, no. 6, pp 42-50, November 1995|

### 1.4 Bill of materials
|Context|Name|Version|License|
|------------|----------|------------|----------|
|OS|Docker|	20.1|	Apache 2.0|	
|Generator|tokio|1.21.2|MIT License|
|UI|Svelte|	3.52.0|	GPLv3|
|UI|svelte-toggle|3.1.0|MIT License|
|UI|sveltestrap|5.10.0|MIT License|
|Visualization/Plotting|webgl-plot|0.7.0|MIT|
|Testing|Cypress|11.0.1|GPLv2|
|Interfaces|axios|1.2.1|MIT License|
|Interfaces|express-openapi|3.2.0|MIT License|
|Intefaces|ws|8.11.0|MIT License|
|SAST|Sonarqube|9.2.4 (build 50792)|LGPL v3|

## 2. Requirements
There is a set of requirments formulated by the client and initiator of the project idea.

The application shall:
- Handle at least 10.000 samples per second
- Provide a GUI including data visualization
- Allow for enabling/disabling and repositioning channels
- Allow the adaption of the sweep speed
- Display the data using WebGL
- Be provided in a microservice architecture with three services
    - Frontend: Displays information
    - Generator: Simulates data signals
    - Backend: Provide data to frontend
- Be tested across all components

## 3. Architure

### 3.1 Architectural Goals and Constraints

Due to the client requirements SOSCI has to achieve two major goals. 
1. The first goals is to provide an application to meet the required performance of handling at least 10.000samples/second
2. The second one is to provide all normal features of a normal hardware osciloscope

There are also a set of constraints for the architecture
1. It shall be designed as microservice application with three services
2. Data signal visualization at the frontend should use WebGL techniques

### 3.1 Architectural Representations

The software architecture is described as the "4+1 Views of Software Architecture" [PKR1]

## 3.1.1 Use Case View

![Use Case View](https://github.com/amosproj/amos2022ws03-software-oscilloscope/blob/feature/%23150-update-architecture-documentation/Documentation/documentation-assets/output/use-case-view.png?raw=true)


## 3.1.2 Logical View
![Logical View](https://github.com/amosproj/amos2022ws03-software-oscilloscope/blob/feature/%23150-update-architecture-documentation/Documentation/documentation-assets/output/logical-view.png?raw=true)
## 3.1.3 Process View
![Process View](https://github.com/amosproj/amos2022ws03-software-oscilloscope/blob/feature/%23150-update-architecture-documentation/Documentation/documentation-assets/output/process-view.png?raw=true)
## 3.1.4 Deployment View
![Deployment View](https://github.com/amosproj/amos2022ws03-software-oscilloscope/blob/feature/%23150-update-architecture-documentation/Documentation/documentation-assets/output/deployment-view.png?raw=true)
## 3.1.5 Implementation View
![Implementation View](https://github.com/amosproj/amos2022ws03-software-oscilloscope/blob/feature/%23150-update-architecture-documentation/Documentation/documentation-assets/output/implementation-view.png?raw=true)