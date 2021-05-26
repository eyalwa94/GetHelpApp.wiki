# Use Case UML #
![](https://i.ibb.co/wsDfvBD/UML.png)

# Use Case Template #

### Registration ###
**Name:** Register to system

**Brief Description:** Enter Email and name.

**Actors:** User

**Pre Condition:** 

**Alternate Flows:** User enter email and name -> System check for validation -> User moved to help screen -> User choose the wanted help type -> User press on the button -> user get the wanted help.

**Exception Flows:** Email / Name not valid.

**Post Condition:** Successful login and reached the wanted help.

### Emergency Call ###
**Name:** Phone call to emergency center.

**Brief Description:** Push Emergency call button to make the call.

**Actors:** User, Emergency center worker.

**Pre Condition:** Open the application

**Alternate Flows:** User press on the Emergency call button -> User connected to the emergency center.

**Exception Flows:** Emergency center closed / No signal / Another call going.

**Post Condition:** Successful call made to emergency center.

### Make an appointment to any type of help ###

**Name:** Create an appointment.

**Brief Description:** The user can choose which help he want : Place to sleep , Food , Phone call with Rabbi .

**Actors:** User , Service provider.

**Pre Condition:** Successful login.

**Alternate Flows:** User choose between the help options -> User will see short description about the service provider -> Choose date and time for the service -> connection with the wanted DATABASE (Firebase / Calendly) -> Meeting summited -> User get email with the appointment. 

**Exception Flows:** Failed in login.

**Post Condition:** Choose the wanted help / Login.

##Conditions##
***Functional:**
1. When a user enters, she will need to enter an email address and cell phone number.
2. The user will be able to choose the type of summons you want to make (place to stay, food, conversation with a rabbi, encouragement call)
3. An emergency button will always be displayed in the lower right corner that will allow an emergency call to the hotline.
4. The application will be written using the react native platform.
5. The language of the application will be Hebrew.
6. The app will work on Android in versions 5 and above and on iOS in versions 10 and above.

**Non-Functional:**
1. The app should be easy to use.
2. The association's logo will appear in the upper right corner.
3. The app will be available 24/7.
4. Sending an email about a summons will be done within 3 minutes from the moment the summons is coordinated.