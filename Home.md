# QC Force - Front End

## Description

At Revature, the Quality Control (QC) Team manually distributes surveys using links that direct to Google Forms. This process currently does not allow single submission per associate and is rather tedious and unreliable. It also relies on the usage of Google's API to generate forms, which the current code will replace.

For admins (the Quality Control team), the QC Force Front End is responsible for providing a UI template for creating custom questions, retrieving questions, and using them to generate new surveys.

For associates, the QC Force Front End is responsible for rendering a page provided the link with a generated token. This token is sent to the Sync Service to retrieve the survey content and display accordingly in the UI. Associates can fill out the form and submit it.

## Table of Contents

1. Installation
2. Usage
3. Technologies Used

---

### 1. Installation

Git clone the following: 

- [qcforce-survey-service](https://github.com/Batch-898-NickJurczak/qcforce-survey-service)
- [qcforce-sync-service](https://github.com/Batch-898-NickJurczak/qcforce-sync-service)
- [qcforce-training-service](https://github.com/Batch-898-NickJurczak/qcforce-training-service)
- [qcforce-frontend](https://github.com/Batch-898-NickJurczak/qcforce-frontend)

Assuming that all microservices are deployed and managed by the Eureka Server,
open QC-FrontEnd in an Text Editor or IDE, preferably Visual Studio Code.
Checkout to the `dev` branch. 

In a terminal, run `ng serve -o` to open the UI in a browser.

### 2. Usage

The intent of the QC-Front End is to provide associates access to a site in which they can complete an assigned survey and submit. 
After a link gets sent via email, an Associate can click and redirect to the QC force page.
This link has a unique token containing encrypted data related to the survey and an expiration date. This token gets authenticated behind scenes and renders the content in the UI. 
For more analysis, please install the Chrome extensions for Angular and NgRx called 'Redux Dev Tools' and 'Augury'.

### 3. Technologies Used
- [Angular](https://github.com/Batch-898-NickJurczak/qcforce-frontend/wiki/Angular)
- [NgRX](https://github.com/Batch-898-NickJurczak/qcforce-frontend/wiki/NgRX)
- [Jasmine](https://github.com/Batch-898-NickJurczak/qcforce-frontend/wiki/Jasmine)
- [Bootstrap](https://github.com/Batch-898-NickJurczak/qcforce-frontend/wiki/Bootstrap)


If described, where to put them ???? 

## Services
 
(Admin Services)
  - Create a new survey question
  - Pull existing questions from the database
  - Generate a new survey based on selected questions

 (Associate Services)
  - Take Survey 
  - Survey Submission            


