The DHCW implementation of the RCPCH (Royal College of Paediatrics and Child Health) [Digital Growth Chart API](https://growth.rcpch.ac.uk/) will persist data in the Clinical Data Engine (CDE), built on the openEHR specification.

## Use Cases

![Use Case Diagram](https://www.plantuml.com/plantuml/svg/XP51Rnen48Nl_XNJlVIKAC0fFLG1bwIH4e4WgPJZr3jPh1XxDRQBeYh_lJQmOC5MEO3izvw-VUEvyG4vnBKHN-7MiI88AmA3xou620v-4xIE0wCEmj3hLcFTh0BKcaa5xQmGNsfwrPPWB9zc2pbxc2tW8MSc9jB1NBuidwQFXNl7HFPWFo-dSfn-H_-5Z74R8VoRjYqohi67TqFfdxNAbKiBLN0CVmN01DLRmoxQMZhZk2YLJSSrySwOc9GK7oKbUbBegPTJ5loSbDy6RMDwMULR_0-r6qWQRRNIQFVtQYUWWN7RcdJ82wW0FNH6qeKuVhswOxS9Av2hjEOgbpaCMKrj88PvOf0Dy0C3RadFSb2cVcdQG4dn-zImJDrdLiiKkcY16ucFibBl370RhSe7Vr8oSs2PPiU606qD2qhxfpzezlJhi_ISdIBljMswUQxAp7X-3uzeiQ5rchkB34vABkHS_eIKBVkSl2T8D2gQxG0TPvWvXxN1nSNth9ufmpDb94GARY_bBbEqHnkTQQAux8dNFThWgaySz8b38R85bvUxAtm3RPM9DNbnGxQEQ_CF)

## Components

- The [RCPCH Digital Growth Chart API](https://growth.rcpch.ac.uk/integrator/getting-started/): This API provides growth data according to the UK-WHO growth charts, which are standard in the UK for assessing child growth. The API can return raw centile data or more processed data suitable for direct presentation.

- openEHR: This is a standard for the representation, storage, retrieval, and exchange of health data in electronic health records (EHRs). openEHR offers a patient-centric approach, supporting the management of EHRs in a distributed, interoperable way.

![Component Diagram](https://www.plantuml.com/plantuml/svg/ZPDFQy904CNl-HI3f_OGl7ie_b6ga4Amz5Ho699fNAgxwUwaLehVlQC9Ao7DjZUPj-_DpyTawXWjruTzL67-ZYN1ABNaI3EoCXeIF94TmNS4yBhOAwrotCFB9eFhO2TUwBnFcvJi8izhfpGv1uafLTv4mTqyIUulSYynjghSSVmGp8K9r8vStroOenPlQAbu9R1mOqivgKzoK21ZcFIVM6rqapZEZR65qiW2UevkpSxI3JoXbjy7IMZNn32hL4a4NRNj_5VjZtPz6qFsVX6MFcfotCLT8YFCyboMU5PV-bLSwLBfQtoBEoHdCFXdF6t8FO4tOuzeYm2gPpGLwTLw2yydntHeoRh3B0JhYNekc80ijuhSkAuAvFQ4EYYhBoQh9LMI88Rj8bsiOQbAnJ9xjER8EsWkwLPR-54MwivVPpXZwFZFqLIcylt_0000)

<details>

<summary>Diagram code</summary>

```
@startuml
package "Presentation Layer" {
  [Clinical UI] 
  [Chart Presentation Package]
  [Business Logic Layer (BLL)]
  
  [Clinical UI] -right-> [Chart Presentation Package] : uses
  [Clinical UI] -down-> [Business Logic Layer (BLL)] : sends/receives data
  [Business Logic Layer (BLL)] -right-> [Chart Presentation Package] : sends data/coordinates
}

package "API Management Layer - Apigee API Management" {
  [Apigee API Management]
  [Business Logic Layer (BLL)] -down-> [Apigee API Management] : sends/receives requests
}

package "Data Access Layer - Clinical Data Engine API" {
  [Clinical Data Engine API] 
  [Apigee API Management] -down-> [Clinical Data Engine API] : forwards requests
}

package "Data Layer - openEHR System" {
  [openEHR System]
  [Clinical Data Engine API] -down-> [openEHR System] : queries/updates data
}

package "External API - RCPCH Digital Growth Chart API" {
  [RCPCH Digital Growth Chart API]
  [Apigee API Management] -right-> [RCPCH Digital Growth Chart API] : sends/receives data
}
@enduml
```
</details>

## Architecture Overview

# Architecture Overview

## 1. Presentation Layer
- **Components**:
  - **Clinical UI**: Interface for clinicians to input and view patient data and growth charts.
  - **Chart Presentation Package**: Implements the RCPCH API's React component for rendering accurate growth charts.
  - **Business Logic Layer (BLL)**: Handles the processing of patient data, interfaces with other layers for data retrieval and updates, and manages chart plotting logistics.
- **Function**: Manages user interaction, data processing, and visualization of growth charts.

## 2. API Management Layer - Apigee API Management
- **Role**: Acts as an API gateway.
- **Function**: Manages and secures the flow of data between the BLL and RCPCH API.

## 3. Data Access Layer - Clinical Data Engine API
- **Function**: Serves as the interface to the openEHR system.
- **Tasks**: Responsible for retrieving and updating RCPCH data in the openEHR system based on requests from BLL.

## 4. Data Layer - openEHR System
- **Purpose**: Functions as the central data repository, storing detailed patient growth records.
- **Operation**: Handles data storage and retrieval operations directed by the Clinical Data Engine API.

## 5. External API - RCPCH Digital Growth Chart API
- **Functionality**: Processes requests for patient data and calculates growth chart coordinates.
- **Interaction**: Exchanges data with the Apigee API Management, acting as an external computation and data service.

## System Workflow:
1. **Data Input**: Clinicians enter patient data into the Clinical UI.
2. **Data Processing**: The BLL processes this input, potentially requesting existing patient data from the openEHR system via the Clinical Data Engine API.
3. **Chart Calculation**: BLL requests growth chart details from the RCPCH API through Apigee API Management.
4. **Data Management**: New or updated patient data is persisted in the openEHR system via the Clinical Data Engine API.
5. **Visualization**: Growth charts, processed and calculated, are displayed back in the Clinical UI.

## Considerations for Implementation:
- **Security and Compliance**: Strict adherence to healthcare regulations and data security standards.
- **Scalability and Reliability**: The architecture should support scaling up for handling larger datasets and ensure high availability.
- **User Experience**: The Clinical UI should be intuitive, aiding clinicians in their tasks with minimal complexity.
- **Data Integrity and Accuracy**: Essential in healthcare applications for making informed decisions.

This architecture leverages an open approach, implementing data persistence in the openEHR system and using the RCPCH Digital Growth Chart API for growth data calculation. This combination enables the creation of a growth chart based on either previous or augmented patient data, fostering interoperability with open, standards based APIs.


**Security Considerations:**

Given the sensitive nature of health data, the system should be designed with strong security measures in mind. These might include:

- Using HTTPS for all communications to ensure the data is encrypted in transit.
- Implementing strong authentication and access control measures to ensure only authorised individuals can access the data.
- Ensuring the RCPCH API and openEHR system are secure and comply with relevant data protection regulations. Internal DHCW component traffic will utilise the API Management gateway.

**Scalability Considerations:**

The system should also be designed with scalability in mind. As the number of patients and amount of data grows, the system should be able to handle the increased load. This might involve using load balancing techniques, optimising database queries, or using cloud-based infrastructure to easily scale the system as required.

NOTE: Add some detail on the number of records over time.

**Interoperability Considerations:**

Interoperability is a key requirement in health IT systems. By using openEHR and the RCPCH API, the system should be highly interoperable. However, care should be taken to ensure data is correctly mapped between the two systems and that any data transformations maintain the meaning and context of the original data. This is the responsibility of the Business Logic Layer that may be encapsulated within an application (e.g. WCP). Implementor's guidance will be included with the openEHR template to aid this, and ensure where reference master data or other terminology is required, the transformation from the UI to the persistence API is consistent.

Overall, this architecture supports an open, patient-centric approach to managing child growth data, making it accessible and understandable.

## Sequence

![Sequence](https://www.plantuml.com/plantuml/svg/XPJDRfmm58NtFCLHLkqYBy2Y2Z_J9j8qGudo01RSC5OPczgN4Dw-nYEFwieeAoJETuxlkKOyM1Q6vykOJUufEpa9nRYhHgba9qQyFjr1M5InNCvMAh8MHpt83aUnai6NydZywkaofej93aGecYVy54eCT2757YnYiAsQwd7ZlDZ6OYrOeEWwiZOSU9lIQmSrI4LeZFvOhtFKSOAUI1qUMxoibkdYYLEMLRZ_XZ9tTYQ3Hh0anJunApUfpl5h9hEwO7gNUhRmOrw9UYDEELfY8-cTaf0OEVKUXmzfsMO0SCBzTfGFcerAuPvpvrsdVPrwmGItSYoIpxk64l_oKRrz8usMyAm_6zfd5pbUIFLufYLAzqIn4MsExzeimkn0hUzKtBh_C7hXSnIIxkpI0XpthGCRvEei3AFIbqbRoL8hpuRB-uIDBwZeVYkzZDGF58pwRTzBgi_qn6ZfpqoMRuGslLJE76zodqfjCz1lsgGSYTMcgRq59_2jJlYacb5pL7nJd5GvoP0bzP_wuCpRZ-Ol)

<details>
<summary>Diagram code</summary>

```
@startuml
participant "Clinical UI" as C
participant "Business Logic Layer (BLL)" as B
participant "Apigee API Management" as A
participant "RCPCH API" as R
participant "Data Access Layer (Clinical Data Engine Proxy)" as D
participant "openEHR System" as O

C -> B: Enter Patient Data
B -> D: Query Previous RCPCH Data
D -> O: Retrieve Previous RCPCH Data
alt Previous RCPCH Data Exists
    O --> D: Return Previous RCPCH Data
    D --> B: Update BLL with Previous RCPCH Data
    B -> B: Update Patient Data with Previous RCPCH Data
else No Previous RCPCH Data Exists
    B -> A: Send New Patient Data
    A -> R: Forward New Patient Data
    R --> A: Return Growth Data
    A --> B: Update BLL with New Growth Data
    B -> D: Update Growth Chart Composition
    D -> O: Update Growth Chart Composition
    O --> D: Acknowledge Update of Growth Chart Composition
end
opt Request Chart Coordinates
    B -> A: Request Chart Coordinates
    A -> R: Forward Request for Chart Coordinates
    R --> A: Return Chart Coordinates
    A --> B: Update BLL with Chart Coordinates
end
B -> B: Plot Growth Chart
B --> C: Present Growth Chart
@enduml
```
</details>

**Notes**

Centile chart coordinates will rarely change. Therefore it is anticipated that consuming applications will cache this locally. There is also the potential for the coordinates to be included as part of the openEHR archetype per plot / protocol.