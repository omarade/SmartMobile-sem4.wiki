# Exercise Stock App:
The app allows users to manage the inventory of the business, by listing the items, viewing an overview of the items, and updating the items.

## Database:
inventory_table: This resource stores the data for the inventory [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/stockApp.yml#L5-28). It is set to be public, meaning that all person resource actions are public by default. The schema for this resource includes the properties: brand, type, amount, cost_price, selling_price, and image. 


## List Page:  
This page displays a list of all the items in the inventory_table resource. It uses a data-loader [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/stockApp.yml#L34-44) block to query the resource and display the data in a list block [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/stockApp.yml#L46-60). The list block uses the parameters header, image, and fields to display the brand, type, amount, cost_price, selling_price of each item in the inventory_table.

![image](uploads/978c0b2e7ec59d0634a040a4535337b9/image.png)  

Additionally, the page has a button to open a form dialog, which allows the user to update an item in the inventory_table [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/stockApp.yml#L61-86).

![image](uploads/0000f3ad9c1802d3dd655150ee541283/image.png)  

## Overview Page    
This page displays a table of all the items in the inventory_table resource [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/stockApp.yml#L100-118). It uses a data-loader block to query the resource and display the data in a table block [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/stockApp.yml#L88-99). The table block uses the parameters fields to display the brand, type, amount, cost_price, selling_price, and image of each item in the inventory_table.

![image](uploads/3f19f402489e008a40fb07731ec2c323/image.png)


# Industry Project:
## Reservation App:  
A reservation app that allows users to make reservations for a restaurant. 
The app uses a three step flow to gather information from the user starting with the reservation information, personal information, and confirmation.   
On the home page, there is a markdown block that welcomes the user and invites them to start the reservation process by clicking on a button [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/reservationApp.yml#L9-37).  
The first step of the flow, "Step 1 - Reservation Info", allows the user to select the number of people, date, and time for the reservation [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/reservationApp.yml#L65-90). 
The second step, "Step 2 - Personal Info", allows the user to enter their name, phone number, email, and any additional information they would like to provide [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/reservationApp.yml#L92-122).  
The final step, "Step 3 - Confirmation" shows a summary of the reservation information, including the name, phone number, email, number of guests, and date and time of the reservation, and allows the user to confirm the reservation [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/reservationApp.yml#L124-153).  
The app also uses an API to create the reservation and redirect to a success page on successful submission [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/reservationApp.yml#L48-62)  

## Restaurant Management App:
An app which is used to manage the tables and reservations of a restaurant. The app has two main pages, "Tables" and "Reservations".

The "Tables" page uses a "data-loader" block to retrieve the data of tables from an API endpoint using a post request method [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/reservationManagementApp.yml#L12-22). The data is then emitted and displayed in a "table" block which shows the properties of each table like "number","ID", "shape" and "seats" [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/reservationManagementApp.yml#L10-37).  

The "Reservations" page uses a similar "data-loader" [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/reservationManagementApp.yml#L41-58) block to retrieve the data of reservations from an API endpoint using a post request method [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/reservationManagementApp.yml#L44-55). The data is then emitted and displayed in a "table" block which shows the properties of each reservation like "startDate","Name","Email","Phone" and "People" [**_here_**](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/Appsemble/reservationManagementApp.yml#L59-75)

The app is using a post method to get the data from the API endpoint and it also uses a log function to log the data that is retrieved from the API. This app also using a limit of 10 and sort the data based on createdAt in descending order 