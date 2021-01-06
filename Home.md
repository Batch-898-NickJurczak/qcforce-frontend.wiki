# QC Force - Front End

## Description

At Revature, the Quality Control (QC) Team manually distributes surveys using links that direct to Google Forms. This process currently does not allow single submission per associate and is rather tedious and unreliable. The QC Force Front End is responsible for rendering a page provided the link with a generated token. This token is sent to the Sync Service to retrieve the survey content and display accordingly in the UI. Associates can fill out the form and submit it.

## Table of Contents

1. Installation
2. Usage
3. Technologies Used

---

### 1. Installation

Git clone the following: 

- [QC-Force Survey Service](https://github.com/Batch-898-NickJurczak/qcforce-survey-service)
- [QC-Force Sync Service](https://github.com/Batch-898-NickJurczak/qcforce-sync-service)
- [QC-Force Training Service](https://github.com/Batch-898-NickJurczak/qcforce-training-service)
- [QC-Force Frontend](https://github.com/Batch-898-NickJurczak/qcforce-frontend)

?? Import the first three as a Maven Project in an IDE such as Spring Tools.
Configure Dependencies accordingly in each application.yml file. 
??

Assuming that all microservices are deployed and managed by the Eureka Server,
open QC-FrontEnd in an Text Editor or IDE, preferably Visual Studio Code.

In a terminal, run `ng serve -o` to open the UI in a browser.

### 2. Usage

The intent of the QC-Front End 
A unique token that contains encrypted data related to the form and an expiration date.

### 3. Technologies Used
- [Angular](https://github.com/Batch-898-NickJurczak/qcforce-frontend/wiki/Angular)
- [NgRX](https://github.com/Batch-898-NickJurczak/qcforce-frontend/wiki/NgRX)
- [Jasmine](https://github.com/Batch-898-NickJurczak/qcforce-frontend/wiki/Jasmine)
- [Bootstrap](https://github.com/Batch-898-NickJurczak/qcforce-frontend/wiki/Bootstrap)


If described, where to put them ???? 

- Services
  - Take Survey 
  - Survey Submission            


