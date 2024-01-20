## Requirements

### Functional Requirements

**Patient**<br>
FR1. The system shall allow the patient to book an appointment<br>
FR2. The system shall allow the patient to review an appointment time<br>
FR3. The system shall allow the patient to cancel their appointment<br>
FR4. The system shall allow the patient to review the doctor's information.<br>
FR6. The system shall allow the patient to update their information<br>
FR7. The system shall allow the patient to review the map<br>
FR8. The system shall allow the patient to login to the website<br>
FR9. The system shall allow the patient to logout from the website<br>
FR10. The system shall allow the patient to enable notifications<br>

**Dentist**<br>
FR11. The system shall allow the dentist to view appointments<br>
FR12. The system shall allow the dentist to update bookable timeslots<br>
FR13. The system shall allow the dentist to log in to the website.<br>
FR14. The system shall allow the dentist to logout from the website<br>
FR15. The system shall allow the dentist to update their information.<br>
FR16. The system shall allow the dentist to publish the available slots on the map<br>
FR17. The system shall allow the dentist to publish the notification<br>

**Admin**<br>
FR18. The system shall allow administrators to manage user accounts<br>
FR19. The system shall allow administrators to see system logs<br>
FR20. The system shall allow administrators to see patient statistics<br>
FR21. The system shall allow administrators to see dentist statistics<br>
FR22. The system shall allow administrators to see map<br>

### Non-functional Requirements
**Quality Attribute Requirements**<br>
QAR1. The user interface shall be intuitive and easy to navigate, ensuring that both patients and dentists can perform their tasks without any delays. [Usability]<br>
QAR2. The distributed system shall feel like one whole system to the users [Usability]<br>
QAR3. The system shall have appropriate authentication systems for patients, dentists, and admins. [Security]<br>
QAR4. The system shall have a low amount of latency, max 300ms. [Performance]<br>
QAR5. The system shall handle concurrent requests. [Performance]<br>
QAR6. The system shall be scalable to accommodate an influx of thousands of additional users. [Scalability]<br>
QAR7. The system shall be modifiable such that an upgrade to a new front-end framework should take fewer than 2 work-weeks to implement for each user view [Modifiability].<br>
QAR8. The system shall have availability of 99.9% uptime, as measured by ping-echo health check. [Availability]<br>
QAR9. The system shall have unit tests in the continuous integration pipeline [Testability].<br>
QAR10. The system shall work on all major web browsers [Interoperability].<br>

### Constraints
**Technical Constraints**<br>
TC1. The system must be composed of components running on independent machines<br>
TC2. The stakeholders have asked that the project be easily scalable to accommodate an entire city of users.<br>

**Business Constraints**<br>
BC1. The project consists of three milestones (MS1, MS2, and MS3) of two weeks each, final release deadline on 2024-01-09 (Tue), and final presentation on 2024-01-09 (Wed).<br>
BC2. The project team consists of five developers who must self-organize and work using an agile development process.<br>
BC3. There will be an updated list of customer requirements in December 2023 which may change the scope of the project.<br>

### Assumptions
**Domain Assumptions**<br>
DA1. Users can connect to the internet via popular web browsers such as Chrome.<br>
DA2. Users want to have a web-based dentist-appointment booking system.<br>