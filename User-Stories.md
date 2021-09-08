## User Story


| Use Story ID  | Title | Priority | Estimate | Description | Acceptance Criteria |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1  | Queue Reservation| Must Have | TBA | **As a** "Service taker" App <br/> **I want to** fetch the name, date, queue time, location, vaccine, same data for the second dose <br/> **So that I can** show name, vaccine, date, queue time and estimate wait time, location for that vaccination | **Given** user already registered for the vaccine at a particular vaccination site and day <br/> **When** I send the GET request to fetch date, queue time, location, vaccine <br/> **Then** "Service site" return the exact data |
| 2  | Register the Vaccine | Must Have | TBA | As a “Service taker” User
I want to register for a vaccination with the exact vaccine, date time, the location that I choose, and know what the second dose is. And also book for the multiple vaccination site. The person who already takes the vaccine cannot book for more vaccines.
So that I can make the right decision when registering for vaccination and book for another vaccine site. | Given I am at the service provider website before booking for the vaccine.
When I want to book a vaccine and be able to book for more than one site.
Then I can get the booking for all service sites that I want. |
| 3  | CRUD data to service site | Must Have | TBA | As a “Service taker” App
I want to be able to send registered data to the service site through API
So that I can register data to the database | Given the registration data from the service taker
When sending to service site
Then I can send data to store in the database |
| 4  | Time calculation | Must Have| TBA | As a “Service taker” User
I want to know how long would it take from start to finish the vaccination
So that I can arrange my schedule for that day. | Given the user ask for the duration time of all the operations
When the user sends a GET request to fetch the time duration
Then the application calculates the overall time and sends it back to the user |
| 5  | Booking Notification | Should Have| TBA | As a “Service taker” User
I want to know if it is the day I have to go vaccinated
So that I can get notified and be able to prepare myself for the vaccination. | Given I already booked for vaccine 
When the day I have to take the injection
Then the application sends a notification to me |
| 6  | Vaccine confirmation | Should Have | TBA | As a “Service taker” App
I want to confirm that the user will take the vaccine on the appointment day
So that I can calculate the amount of vaccine left on that day | Given the user might be busy on the appointment day
When the day that the user has to take the injection
Then the application ask for confirmation from the user |
| 7  | Walk-in | Should Have | TBA | As a “Service taker” App
I want to know if there are vaccines left for the current day and the person who already book cannot walk in 
So that I can Walk-in to take the vaccine even I didn’t book for the vaccine | Given At the vaccination site
When there are vaccines left for people who didn’t book for vaccination
Then The website calculates and displays the amount for the person that available for walk-in |
| 8  | Queue Cancellation | Must Have | TBA | As a “Service taker” User
I want to cancel the reserved queue
So that I can postpone the vaccine appointment due to the specific situation  | Given the user cancel their booking queue
When users cancel their reserved appointment
Then the application cancels the user-selected queue |
| 9  | Web Application UI | Must Have | TBA | As a “Service taker” App
I want to have an easy understanding of web application
So that I can provide ease to the user during reserving the vaccine. | Given all types of users must be able to use the application easily
When users use the application
Then the application provides the user-friendly interface |
| 10  | Priority change | Must Have | TBA | As a “Service taker” App
I want to know if the user is in the 7 group diseases or in a priority risk group.
So that I can let the user book the vaccination date first. ? | Given the user that is in the priority change group.
When a user booking the vaccination date.
Then let the service site know to arrange the vaccination queue.
*Have to discuss this with the service site again.
 |

