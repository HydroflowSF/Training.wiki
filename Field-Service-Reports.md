To create a Field Service Report (FSR), do the following in [HydroForce](#HydroForce). [Salesforce](#Salesforce) instructions follow below.

## HydroForce
1a. If you already have a `Site Visit` scheduled for the day, use the FSR button on the `Site Visit` screen. 

<img src="https://github.com/user-attachments/assets/0f3e0825-b56f-40bb-86a1-8b1b01f38041" height="150">

1b. Otherwise go to `Menu` > `Create Visit` then select `Field Service Report` and choose your site

<img src="https://github.com/user-attachments/assets/2896e91f-79fa-486b-8d43-8ccfa08dc2c1" height="200">  
<img src="https://github.com/user-attachments/assets/ffbe5409-dc07-463e-808c-f065b2a4dd44" height="200">

>[!Note]
>Android Users: You currently can't scroll the Site Selection. I'm working on a fix

2. Fill in all fields. Pay attention to the Customer Reference / PO and Quote # fields, as it cannot be invoiced without these
<img src="https://github.com/user-attachments/assets/59f986da-9f2d-4feb-8d2c-e52e29a116d7" height="200">

3. Add photos as required. Use the camera, or upload photos from the Timestamp app. Press Submit.
<img src="https://github.com/user-attachments/assets/6f5f55b3-d811-41df-8667-1abc49b4f6de" height="200">

>[!Note]
>This will generate a report that will be sent to the customer. Invoicing will not receive this report yet, you will need to download the report and send it to @invoicing if needed.

## Salesforce
1. Create a `Site Visit`. Go to `Add Jobs` and select `Field Service Report`. 
<img src="https://github.com/user-attachments/assets/b6bf2595-62a4-4a97-8c3d-5c16f713311a" height="100">

>[!Warning]
>Do not reuse any other Site Visit!

2. Fill in all fields. Pay attention to the Customer Reference / PO and Quote # fields, as it cannot be invoiced without these
<img src="https://github.com/user-attachments/assets/95202b69-d0db-4c5b-a919-c6832eafe8f3" height="250">

3. Add photos as required. Use the camera, or upload photos from the Timestamp app. Press Submit.

>[!Note]
>This will generate a report that will be sent to the customer. Invoicing will not receive this report yet, you will need to download the report and send it to @invoicing if needed.