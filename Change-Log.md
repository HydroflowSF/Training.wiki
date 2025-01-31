## January 2025
31<sup>st</st> - <img src = "https://img.shields.io/badge/Bugfix-ReportSending-purple?style=plastic"/> Ignores signature images and only sends out pdf files
## June 2024
* 3<sup>rd</sup> - <img src = "https://img.shields.io/badge/Feature-Hygiene-brightgreen?style=plastic"/> Forms for Hygiene created, ready for Beta testing
## May 2024
* 30<sup>th</sup> - <img src = "https://img.shields.io/badge/Feature-Form_3-brightgreen?style=plastic"/> Special form completed including a scheduled job to check when everything is ready to complete form
* 3<sup>rd</sup> - <img src = "https://img.shields.io/badge/Feature-Checks-brightgreen?style=plastic"/> Automated a lot of the integrity checks I run frequently to run daily, hopefully that will catch issues earlier. Checks done daily: 
> * Checking for 13 byte corrupted PDF's 
> * Checking Chemical Delivery Requests / Dockets that was not sent out 
> * Check for reports not generated but in the queue

## April 2024
* 29<sup>th</sup> - <img src = "https://img.shields.io/badge/Feature-Schedule-brightgreen?style=plastic"/> New AutoScheduler works on batches to cut down time used. Better and faster scheduling.
* 17<sup>th</sup> - `Improvement` `Reports` Improved the email body with text supplied by Michaal when reports are being sent out.
* 17<sup>th</sup> - <img src = "https://img.shields.io/badge/Bugfix-Signatures-purple?style=plastic"/> Corrected 1300 telephone number typo in signatures and notified whole company.
* 12<sup>th</sup> - `Review` `HydroNex` Portal sent for first review.
* 9<sup>th</sup> - <img src = "https://img.shields.io/badge/Feature-Reports-brightgreen?style=plastic"/> Added more properties to Treated Water forms on request.
* 2<sup>nd</sup> - <img src = "https://img.shields.io/badge/Feature-Hygiene-brightgreen?style=plastic"/> Report for Hygiene validation created and in Alpha state, form not yet ready.

## March 2024
* 26<sup>th</sup> - <img src = "https://img.shields.io/badge/Known_Bug-Reports-red?style=plastic"/> Some reports are still being produced twice. At the moment the code notifies me and I go clear them out as soon as I can.
* 22<sup>nd</sup> - <img src = "https://img.shields.io/badge/Bugfix-Requests-purple?style=plastic"/> Worked on making the requesting code more reliable.
* 21<sup>st</sup> - `Improvement` `Requests` Started sending chemical requests to the requestor too as proof. 
* ~~4<sup>th</sup> - <img src = "https://img.shields.io/badge/Bugfix-Reports-purple?style=plastic"/> Managed to fix a bug that would duplicate some reports when saved twice.~~
* 4<sup>th</sup> - `Improvement` `Reports` Improved the report generation code to be more compliant.
* 1<sup>st</sup> - `Feature` `Signatures` Added our new Email signatures onto Salesforce where users can copy and paste it to their emails to ensure it stays standardised.
* 1<sup>st</sup> - `Feature` `Test Equipment` Added a feature to assign test equipment to a user, and they can log calibrations from the home page. Jake Elliot is assisting in tests.

## February 2024
* 29<sup>th</sup> - `Feature` `User` New and improved signatures created with Michaal's assistance. Spot made on Salesforce where each user can copy and paste their personnalised signatures.
* 28<sup>th</sup> - `Bugfix` `HydroNex` Fixed issue where external users could see all reports related to them, but could not download.
* 27<sup>th</sup> - `Feature` `HydroNex` Portal pushed to production for testing.
* 22<sup>nd</sup> - `Feature` `Admin` Added SiteID field for VIC and NSW Site ID's
* 21<sup>st</sup> - `Feature` `Requests` Added a logging feature to see if and when Chem Requests were emailed out and to whom.
* 21<sup>st</sup> - `Feature` `Compliance` Groundwork for Compliance Documents added. Space made for Service Agreements, RMPs, SWMS etc
* 15<sup>th</sup> - `Feature` `Admin` New Child Accounts view on Parent Accounts to show all related Child accounts
* 15<sup>th</sup> - `Feature` `Requests` Added missing chemicals and equipment
* 14<sup>th</sup> - `Feature` `Admin` Added a way to easily move a whole system with services to a new account, only to be used if an account was split up.
* 14<sup>th</sup> - `Bugfix` `Reports` Added a 1min delay to report generation to hopefully allow all photos to be attached. Will keep an eye on this to see if it 1) works and 2) breaks anything else.

## January 2024
* 22<sup>nd</sup> - `Bugfix` `Reports` Telephone number on reports was an old number. Fixed that.
* 19<sup>th</sup> - `Feature` `Cleans` Cleans reports now indicate if it is a standard, super or start up clean. Youreka already contained this question previously.
* 16<sup>th</sup> - `Bugfix` `Requests` Chemical Requests would resend if site visit details changed after submitted. Fixed by only sending after first submit. Subsequent submits will not resend for now.
* 15<sup>th</sup> - `Feature` `Quotes` Added ReserveQuote to home page to reserve a Quote Number, and UploadQuote to upload quote PDF to a reserved number. Still need to provide training for that.
* 8<sup>th</sup> - `Bugfix` `Reports` Fixed system sorting on reports causing some properties to show under the wrong system column.