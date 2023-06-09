The DHCW implementation of the RCPCH (Royal College of Paediatrics and Child Health) [Digital Growth Chart API](https://growth.rcpch.ac.uk/) will persist data in the Clinical Data Engine (CDE), built on the openEHR specification.

## Use Cases

TBD

## Components

- The [RCPCH Digital Growth Chart API](https://growth.rcpch.ac.uk/integrator/getting-started/): This API provides growth data according to the UK-WHO growth charts, which are standard in the UK for assessing child growth. The API can return raw centile data or more processed data suitable for direct presentation.

- openEHR: This is a standard for the representation, storage, retrieval, and exchange of health data in electronic health records (EHRs). openEHR offers a patient-centric approach, supporting the management of EHRs in a distributed, interoperable way.

![Component Diagram](https://www.plantuml.com/plantuml/svg/bP51ImCn48Nl-ok6dlJGF-11MhUBBIWi5K_Imn27D9YTBCaiTX7_kqrNMaRSXLvVtfVtyh98Wb6wnXSjcW-q1BFIEsA19-mfpk2h07WxIkmCUdZTx8hlY_MXIuuf9MM-YC4wCnmfQbblu1aPBJL_WvQjiqIW7GfUeQ12JiBIc7CDk3dNFPrLR1qJr34S-jjTHa9BNAstyD8deKPTNns48gFF5Nu3jcLThc7bh9EZ_XZ3f-oXt6EKRCgqsWVcy_kn4VwNCt7zEwu5XXJzzEb68vyneW_Cz5ZJUMh5EwXz47L3iI1-xnh_0m00)

<details>

<summary>Diagram code</summary>

```
@startuml
package "Client Layer" {
  [Clinical UI]
}
package "Business Layer" {
  [Business Logic Layer]
}
package "API Management Layer" {
  [Apigee API Management]
}
package "Data Layer" {
  [Data Access Layer (Clinical Data Engine Proxy)]
  [openEHR System]
}
package "External API" {
  [RCPCH Digital Growth Chart API]
}
[Clinical UI] --> [Business Logic Layer]
[Business Logic Layer] --> [Data Access Layer (Clinical Data Engine Proxy)]
[Data Access Layer (Clinical Data Engine Proxy)] --> [openEHR System]
[Business Logic Layer] --> [Apigee API Management]
[Apigee API Management] --> [RCPCH Digital Growth Chart API]
[Business Logic Layer] --> [Clinical UI] : Plot Growth Chart
@enduml
```
</details>

## Architecture Overview

1. **Client Layer - Clinical UI**: This is the user interface where a clinician enters patient data. After the Business Logic Layer (BLL) processes the data and plots the growth chart, the Clinical UI presents the plotted growth chart to the clinician.

2. **Business Layer - Business Logic Layer (BLL)**: This layer receives patient data from the Clinical UI, queries the openEHR system for any previous RCPCH data via the Data Access Layer, and sends new patient data to the RCPCH API via the Apigee API Management. If previous RCPCH data exists, it updates the patient data with this previous data. If not, it sends new patient data to the RCPCH API and subsequently to the openEHR system. It requests chart coordinates from the RCPCH API, plots the growth chart using these coordinates, and instructs the Clinical UI to present the plotted growth chart.

3. **API Management Layer - Apigee API Management**: This layer is an API gateway that forwards new patient data and chart coordinate requests from the BLL to the RCPCH API. It also updates the BLL with the new growth data and chart coordinates returned by the RCPCH API.

4. **Data Access Layer - Clinical Data Engine Proxy**: This layer communicates with the openEHR system. It queries the openEHR system for any previous RCPCH data upon the BLL's request, retrieves this data if it exists, and updates the BLL. If no previous RCPCH data exists, it sends new RCPCH data from the BLL to the openEHR system for persistence.

5. **Data Layer - openEHR System**: This is the data repository. It returns any previous RCPCH data to the Data Access Layer upon request and acknowledges the persistence of new RCPCH data sent by the Data Access Layer.

6. **External API - RCPCH Digital Growth Chart API**: This API receives new patient data and chart coordinate requests from the Apigee API Management and returns the corresponding growth data and chart coordinates.

This architecture leverages an open approach, implementing data persistence in the openEHR system and using the RCPCH Digital Growth Chart API for growth data calculation. This combination enables the creation of a growth chart based on either previous or augmented patient data, fostering interoperability with open, standards based APIs.


**Security Considerations:**

Given the sensitive nature of health data, the system should be designed with strong security measures in mind. These might include:

- Using HTTPS for all communications to ensure the data is encrypted in transit.
- Implementing strong authentication and access control measures to ensure only authorised individuals can access the data.
- Ensuring the RCPCH API and openEHR system are secure and comply with relevant data protection regulations. Internal DHCW component traffic will utilise the API Managment gateway.

**Scalability Considerations:**

The system should also be designed with scalability in mind. As the number of patients and amount of data grows, the system should be able to handle the increased load. This might involve using load balancing techniques, optimising database queries, or using cloud-based infrastructure to easily scale the system as required.

NOTE: Add some detail on the number of records over time.

**Interoperability Considerations:**

Interoperability is a key requirement in health IT systems. By using openEHR and the RCPCH API, the system should be highly interoperable. However, care should be taken to ensure data is correctly mapped between the two systems and that any data transformations maintain the meaning and context of the original data. This is the resposbility of the Business Logic Layer that may be encapsulated within an application (e.g. WCP).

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