The DHCW implementation of the RCPCH (Royal College of Paediatrics and Child Health) Digital Growth Chart API will persist data in the Clinical Data Engine (CDE), built on the openEHR specification.

**Use Cases:**

TBD

**Components:**

- The RCPCH Digital Growth Chart API: This API provides growth data according to the UK-WHO growth charts, which are standard in the UK for assessing child growth. The API can return raw centile data or more processed data suitable for direct presentation.

- openEHR: This is a standard for the representation, storage, retrieval, and exchange of health data in electronic health records (EHRs). openEHR offers a patient-centric approach, supporting the management of EHRs in a distributed, interoperable way.

![Component Diagram](https://www.plantuml.com/plantuml/svg/bP51ImCn48Nl-ok6dlJGF-11MhUBBIWi5K_Imn27D9YTBCaiTX7_kqrNMaRSXLvVtfVtyh98Wb6wnXSjcW-q1BFIEsA19-mfpk2h07WxIkmCUdZTx8hlY_MXIuuf9MM-YC4wCnmfQbblu1aPBJL_WvQjiqIW7GfUeQ12JiBIc7CDk3dNFPrLR1qJr34S-jjTHa9BNAstyD8deKPTNns48gFF5Nu3jcLThc7bh9EZ_XZ3f-oXt6EKRCgqsWVcy_kn4VwNCt7zEwu5XXJzzEb68vyneW_Cz5ZJUMh5EwXz47L3iI1-xnh_0m00)

**Architecture Overview:**

1. **User Interface (UI)**: The UI is the top layer of the architecture where clinicians interact with the system. It should be designed to be intuitive and easy to use, supporting the input of child growth data (like weight, height, head circumference, etc.) and displaying the processed information returned by the RCPCH API.

2. **Business Logic Layer**: This layer acts as the mediator between the UI and the underlying data layers. It communicates with the RCPCH API to retrieve the necessary child growth data and processes this data according to the business rules. This layer will include service components for handling the API requests and responses. This orchestration will be handled by the requesting application (e.g. WCP).

3. **RCPCH Digital Growth Chart API Integration**: This layer is responsible for communicating with the RCPCH API. It sends requests to the API with the necessary input parameters (like child's age, sex, measurements) and retrieves the corresponding growth data. This layer must be designed to handle potential API errors and maintain a secure connection to the API.

4. **Data Access Layer (DAL)**: The DAL is where the system interacts with the openEHR backend. It communicates with openEHR using its RESTful API, to create, read, update, and delete (CRUD) the necessary growth chart data. The DAL should also handle any necessary data transformations to ensure the data is compatible with openEHR. This has been implemented as combination of components in the CDE Proxy. 

5. **openEHR System**: This layer is the underlying EHR system where the child growth data is stored and managed. It provides a secure and interoperable means of storing EHR data. The data should be structured according to openEHR's archetypes and templates to ensure the data is interoperable and can be understood by other openEHR systems. The final templates will be published in the Apperta CKM.

**Security Considerations:**

Given the sensitive nature of health data, the system should be designed with strong security measures in mind. These might include:

- Using HTTPS for all communications to ensure the data is encrypted in transit.
- Implementing strong authentication and access control measures to ensure only authorised individuals can access the data.
- Ensuring the RCPCH API and openEHR system are secure and comply with relevant data protection regulations.

**Scalability Considerations:**

The system should also be designed with scalability in mind. As the number of patients and amount of data grows, the system should be able to handle the increased load. This might involve using load balancing techniques, optimising database queries, or using cloud-based infrastructure to easily scale the system as required.

**Interoperability Considerations:**

Interoperability is a key requirement in health IT systems. By using openEHR and the RCPCH API, the system should be highly interoperable. However, care should be taken to ensure data is correctly mapped between the two systems and that any data transformations maintain the meaning and context of the original data.

Overall, this architecture supports an open, patient-centric approach to managing child growth data, making it accessible and understandable.

**Sequence**

<!--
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
-->


[![](https://mermaid.ink/img/pako:eNqFVNuO2jAQ_RXLT6zEbrmkZfHDSixsu0hUokG8VEjISgawBDb1pWyK-PeOk5CEDezygBzPnDNnLp4jjVQMlFEDfxzICEaCrzXfLSTB355rKyKx59KS4VZIEfHtcj4m3BSfpDEf39W9nycT7_XsjJBgDJmotYjIhCeg687hcDp8XQ6m4-VYWsDwVijp4amBoIFUDB_gS8xIrIVFdT-0OtgNGW7Q3RPVwaPBZDnV6i3x4BG3nAyiKJXsxZJGaruSodqDfHkNPep8nCXGQl667L9StPunJywKIy-YiUYmKwBZYh_wCwl99Y0l60yuv80IEILAQiMjvxzopIi4Ukil4a9Q7px5iS1QyJADWBHpJir3vL8MG4LZK2mANK4ACaqQKj3evQ99TjsE67QkH6OrOV8dCkZmIGOi8yQOAotVLWVGcBVapWTku9IHrksmq8phe0fyqZa8MqmYWgNvaUmLUqrIOVDG7SdTm4WwFO_2GBKKuUi1SDjU9VwdinmGvkCmrWlgbyIN3ujvNEQK5YqVb1jRykrfPxse47K3hbQrLrZOw82BGcsYXw4GrmPKcqBz5YkViRTLCdfIHPtJm3QHesdFjJvu6OELajewgwVleJTgrObbBV3IE7pyZ9UskRFlVjto0qy2-WKkbMW3Bm9xCfxW6uKbsiN9oyzoPLT6QTt47Hf7_W7Q_dakCWWdVu-h0wp67fbXx0436Pc6pyb9lzK0mxRiYZX-me3idCWf_gMwNtnZ?type=png)](https://mermaid.live/edit#pako:eNqFVNuO2jAQ_RXLT6zEbrmkZfHDSixsu0hUokG8VEjISgawBDb1pWyK-PeOk5CEDezygBzPnDNnLp4jjVQMlFEDfxzICEaCrzXfLSTB355rKyKx59KS4VZIEfHtcj4m3BSfpDEf39W9nycT7_XsjJBgDJmotYjIhCeg687hcDp8XQ6m4-VYWsDwVijp4amBoIFUDB_gS8xIrIVFdT-0OtgNGW7Q3RPVwaPBZDnV6i3x4BG3nAyiKJXsxZJGaruSodqDfHkNPep8nCXGQl667L9StPunJywKIy-YiUYmKwBZYh_wCwl99Y0l60yuv80IEILAQiMjvxzopIi4Ukil4a9Q7px5iS1QyJADWBHpJir3vL8MG4LZK2mANK4ACaqQKj3evQ99TjsE67QkH6OrOV8dCkZmIGOi8yQOAotVLWVGcBVapWTku9IHrksmq8phe0fyqZa8MqmYWgNvaUmLUqrIOVDG7SdTm4WwFO_2GBKKuUi1SDjU9VwdinmGvkCmrWlgbyIN3ujvNEQK5YqVb1jRykrfPxse47K3hbQrLrZOw82BGcsYXw4GrmPKcqBz5YkViRTLCdfIHPtJm3QHesdFjJvu6OELajewgwVleJTgrObbBV3IE7pyZ9UskRFlVjto0qy2-WKkbMW3Bm9xCfxW6uKbsiN9oyzoPLT6QTt47Hf7_W7Q_dakCWWdVu-h0wp67fbXx0436Pc6pyb9lzK0mxRiYZX-me3idCWf_gMwNtnZ)

**Components**

[![](https://mermaid.ink/img/pako:eNqNU8tuwjAQ_BVrrw0IQlqaHCpRoAKJShTEpYqErGQLloKd2g6PUv69zqOQAH3kkGS9uzM7Y-0eAhEieBBEVKkeowtJVz4n5ulGjLOARvPZkNRqnw_kcTQiHpkpVHlBGmeJSXfcHcw74-F8yDUaBM0Er5Rer6g2m4au4BwDfY7f64zmYym2uwrm6TQrEjHy_mBygZK_M3kVSfs8QchN34wkSWxmQq5JSDU9pib4nqDSZCHFRi9LucMleDruCfQlQbkjscQ1E4nKVVaxZ7EJ8Tj3hhkCjpurXGWe616emKfIQyKLwTPUq9KehNxQmVaqWHCFRItUwu-UJRpjfYAmVzCpcmLNQvxTx-n-9hd-_8O3imc_kny7W7JHC5l3n910akOYQxaaMKwCgwUrlCvKQrMwGaIPeokr9MEzvxwTLWnkg88PppQmWkx3PABPywQtSLK5ixUD741GypzGlL8KUYnB28MWPMeuN1yn6dy7LddtOa07C3bg2Y123W447Wbz9t5uOW7bPljwkSE0LcCQGXnPxUqnn8MX2oU1YA?type=png)](https://mermaid.live/edit#pako:eNqNU8tuwjAQ_BVrrw0IQlqaHCpRoAKJShTEpYqErGQLloKd2g6PUv69zqOQAH3kkGS9uzM7Y-0eAhEieBBEVKkeowtJVz4n5ulGjLOARvPZkNRqnw_kcTQiHpkpVHlBGmeJSXfcHcw74-F8yDUaBM0Er5Rer6g2m4au4BwDfY7f64zmYym2uwrm6TQrEjHy_mBygZK_M3kVSfs8QchN34wkSWxmQq5JSDU9pib4nqDSZCHFRi9LucMleDruCfQlQbkjscQ1E4nKVVaxZ7EJ8Tj3hhkCjpurXGWe616emKfIQyKLwTPUq9KehNxQmVaqWHCFRItUwu-UJRpjfYAmVzCpcmLNQvxTx-n-9hd-_8O3imc_kny7W7JHC5l3n910akOYQxaaMKwCgwUrlCvKQrMwGaIPeokr9MEzvxwTLWnkg88PppQmWkx3PABPywQtSLK5ixUD741GypzGlL8KUYnB28MWPMeuN1yn6dy7LddtOa07C3bg2Y123W447Wbz9t5uOW7bPljwkSE0LcCQGXnPxUqnn8MX2oU1YA)


