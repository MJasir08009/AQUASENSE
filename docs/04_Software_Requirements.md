# AQUASENSE
## Software Requirements Specification (SRS)

### 1. Introduction

This document defines the functional and non-functional requirements of the AquaSense Intelligent Water Management System.

It describes the expected system behaviour, features and quality requirements.

### 2. Functional Requirements

#### FR-01: Water Consumption Analytics
- The system shall process historical water consumption data.
- The system shall calculate daily, weekly and monthly consumption.
- The system shall display consumption trends.
- The system shall compare consumption across available zones.

#### FR-02: Water Demand Forecasting
- The system shall analyse historical consumption data.
- The system shall generate future water demand predictions.
- The system shall display actual and predicted consumption.
- The system shall evaluate model performance using appropriate metrics.

#### FR-03: Anomaly Detection
- The system shall identify unusual consumption patterns.
- The system shall generate alerts for detected anomalies.
- The system shall display expected and observed consumption.
- The system shall provide statistical explanations for detected anomalies.

#### FR-04: Water Distribution Recommendation
- The system shall calculate the difference between available supply and predicted demand.
- The system shall generate allocation recommendations.
- The system shall consider predefined allocation constraints.
- The system shall explain the generated recommendations.

#### FR-05: What-if Scenario Simulation
- The system shall allow users to modify water supply values.
- The system shall allow users to modify demand assumptions.
- The system shall calculate the impact of modified scenarios.
- The system shall compare normal and simulated scenarios.

#### FR-06: Dashboard
- The system shall provide a centralized dashboard.
- The dashboard shall display consumption analytics.
- The dashboard shall display forecasting results.
- The dashboard shall display anomaly alerts.
- The dashboard shall display distribution recommendations.

### 3. Non-Functional Requirements

#### NFR-01: Performance
The application should process supported datasets and display analytical results within reasonable response times.

#### NFR-02: Usability
The application should provide a simple and understandable user interface.

#### NFR-03: Reliability
The system should validate input data and handle invalid or missing values appropriately.

#### NFR-04: Maintainability
The application should use modular code organization to support future improvements.

#### NFR-05: Scalability
The backend and database design should support future expansion of datasets and application functionality.

#### NFR-06: Security
The application should validate user inputs and protect database access.

#### NFR-07: Data Integrity
The system should preserve the consistency and correctness of stored and processed data.

### 4. System Constraints

- The initial application will be software-oriented.
- Historical and simulated datasets will be used.
- Predictions will depend on the availability and quality of input data.
- Anomaly detection will identify unusual patterns, not independently confirm physical pipeline leaks.
- Distribution recommendations will operate within predefined simulation constraints.

### 5. Expected Result

The completed system should provide integrated water consumption analytics, demand forecasting, anomaly detection, allocation recommendations and scenario simulation through a centralized application.
