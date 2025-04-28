# **Use Cases - Bridal Salon System**

## **Bride Card Management**
Players:
Association employees, administrator
Prerequisites:
Bride already in the system
Normal flow:
• The team opens a new bride card or searches for an existing bride
• Name, phone number, wedding date, seamstress, and measurements are entered
• The team uploads before and after pictures
Exceptions:
• Lack of information – the system marks missing fields
Final result:
Bride card complete and updated

## **Bride fills out a measurement form**
Players:
Bride
Prerequisites:
Bride receives a link from the system
Normal flow:
• Bride fills out a first/second measurement form
• Marks whether a correction is required, whether dry cleaning was performed
• The form is saved in the bride's profile
Final result:
Measurement details updated in the profile

## **Update the organization form**
Players:
Association employees, administrator
Prerequisites:
Bride profile already exists
Flow Normal:
• The team opens a bride's organization form
• Marks: makeup artist, hairstylist, breakfast, salon cleaning
• The system saves the data
Final result:
Complete and up-to-date organization form

## **Manage appointments in the diary**
Players:
Association employees, manager
Prerequisites:
The bride is registered in the system
Normal flow:
• The team opens a diary
• Selects a date and time for the bride and appointment type
• The system sends a reminder to the bride via SMS a week before the appointment
Alternative flows:
• Select an alternative date if the appointment is taken
Exceptions:
• Change or cancel an appointment - a notification is sent to the team
Final result:
The appointment is updated in the diary and a reminder is sent

## **Payment tracking**
Players:
Association employees, manager
Prerequisites:
Services ordered by the bride
Normal flow:
• The team updates a payment received
• The system saves the data
• Manager Generates monthly reports
Alternative flows:
• Late payment update – notification to the bride
Exceptions:
• Inconsistency between amount and documentation
Final result:
Payment status is updated and reportable

## **Automatic alerts to the team**
Actors:
System
Prerequisites:
There is a change or cancellation of an appointment
Normal flow:
• The system identifies a change/cancellation
• An SMS message is sent to the relevant team
Final result:
The salon team is updated on the changes

## **Bride history**
Actors:
Association employees, manager
Prerequisites:
Bride database exists
Normal flow:
• The team enters the list of brides
• Selects the filter Finished/In progress
• The system displays the data
Final result:
The team sees a snapshot of the brides in the system

## **Registering an employee's login and logout**
Actors:
Employee, manager
Prerequisites:
The employee is logged into the system with a valid username and password
Flow Normal:
• The employee logs into the system
• Clicks on Log in to work → the system records
• When finished, clicks on Log out → the system calculates the duration
• The data is attached to a monthly hours report
Alternative flows:
• Forgot to click Log out – the manager updates manually
• Clicks Log in twice – an error appears
Final result:
The employee's hours are saved and the report is updated automatically
