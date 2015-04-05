# US01.01.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US01_01_01_Test.java)

* Use Case Name: RecordClaimantInfo
* Participating Actors: Claimant
* Goal: Start a new claim, record the name of the claimant, starting date of travel, and an ending date of travel.
* Trigger: Claimant click the option button, then click “Add a claim” button in the pop-out option dialog.
* Precondition: User is a claimant.
* Postcondition: Claimant saves or cancels new expense claim.
* Basic Flow:
    1. System asks user to input name and choose from “Claimant” or “Approver”.
    2. User clicks "Change user" .
    3. System prompts a dialogue asking user to input name.
    4. User inputs name and click ok. 
    5. System back to main page. 
    6. User chooses “Claimant”. 
    7. System prompts a cliam list of this user. 
    8. Claimant clicks on the option button.
    11. System prompts a dialog with a list of option.
    12. Claimant selects “Add a new claim”. System promotes updated claim list.
    13. System prompts the information form, with "starting date" and "ending date".
    14. Claimant chooses the starting date of the travel under "starting date", and the ending date of the travel under "ending date".
    15. System prompts an updated claim list.

# US01.02.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US01_02_01_Test.java)

* Use Case Name: AddDestinationReason
* Participating actors: Claimant
* Goal: Add destinations of travel and an associated reason for travel to each destination.
* Trigger: Claimant click on a claim, then choose "Detail" in the pop-out option dialog.
* Precondition: At least one claim is present in the claim list.
* Postcondition: Claimant saves or cancels new destination and reason.
* Basic Flow:
    1. System asks user to input name and choose from “Claimant” or “Approver”.
    2. User clicks "Change user" .
    3. System prompts a dialogue asking user to input name.
    4. User inputs name and click ok. 
    5. System back to main page. 
    6. User chooses “Claimant”. 
    7. System prompts a cliam list of this user. 
    8. Claimant clicks one claim
    9. System prompts the detail of this claim
    10. Claimant clicks option menu
    11. System prompts a dialogue of options
    12. Claimant clicks "Detail and Destinations"
    13. System prompts a destination list
    14. Claimant clicks "Add destination" button
    15. System ask claimant to input name of destination and reason
    16. Claimant input name and reason, and goes back to destination list
    17. System prompts an updated destination list

* Exception: 
    8. If there is no claim, system return to step 7.

# US01.03.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US01_03_01_Test.java)

* Use Case Name: ViewExpenseClaim
* Participating actors: Claimant
* Goal: Claimant gets an expense claim and the details.
* Trigger: Claimant clicks one claim and select “Detail” in the pop-out option dialog.
* Precondition: At least one claim is present in the claim list.
* Postcondition： For success, claimant gets expense claim detail.
* Basic Flow:
    1. System asks user to input name and choose from “Claimant” or “Approver”.
    2. User clicks "Change user" .
    3. System prompts a dialogue asking user to input name.
    4. User inputs name and click ok. 
    5. System back to main page. 
    6. User chooses “Claimant”. 
    7. System prompts a cliam list of this user. 
    8. Claimant clicks one claim
    9. System prompts the detail of this claim
* Exception: 
    8. If there is no claim, system returns to step 7.
    9. If expense item has incomplete information, leave it as blanket and proceed.

# US01.04.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US01_04_01_Test.java)

* Use Case Name: EditExpenseClaim
* Participating actors: Claimant
* Goal: Edit an expense claim while changes are allowed.
* Trigger: Claimant clicks one claim and click “Edit”. in the pop-out option dialog.
* Precondition: At least one claim is present in the claim list, and claimant knows which one should be editted 
* Postcondition: For success, the edited information saved and displayed.
* Basic Flow:
    1. System prompts claim list
    2. Claimant clicks a desired claim. 
    3. System prompts cliam details
    4. Claimant clicks option menu.
    5. System prompts a dialogue with option list.
    6. claimant clicks "Edit this claim"
    7. System prompts interface of changing starting date and ending date
    8. Claimant changes dates.
    9. System prompts updated item list.
* Exception:
    2. If there is no cliam, go back to step 1.

# US01.05.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US01_05_01_Test.java)

* Use Case Name: DeleteExpenseClaim
* Participating actors: Claimant
* Goal: Delete an expense claim while changes are allowed.
* Trigger: Claimant click one claim and click “Delete” in the pop-out option dialog.
* Precondition: At least one claim is present in the claim list, and claimant knows which one should be deleted 
* Postcondition: For success, claimant delete item.
* Basic Flow:
    1. System prompts a cliam list
    2. Claimant clicks desired claim.
    3. System prompts detail of the cliam
    4. Claimant clicks option menu.
    5. System prompts a dialogue with option list
    6. Claimant clicks “Delete this Claim”.
    7. System prompts an updated claim list.
* Exception:
    2. If there is no cliam, go back to step 1.

# US01.06.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US01_06_01_Test.java)

* Use Case Name: SaveInfo
* Participating actors: Claimant
* Goal: Save the information claimant entered
* Trigger: Claimant choose to make change to claim list or claim
* Precondition: User is a claimant
* Postcondition: For success, user saves information in system
* Basic Flow:
    1. System asks user to input name and choose from “Claimant” or “Approver”.
    2. User clicks "Change user" .
    3. System prompts a dialogue asking user to input name.
    4. User inputs name and click ok. 
    5. System back to main page. 
    6. User chooses “Claimant”. 
    7. System prompts a cliam list of this user. 
    8. Claimant choose to make change.
    9. System save data.


# US01.07.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US01_07_01_Test.java)

* Use Case Name: AttachGeolocation
* Participating actors: Claimant
* Goal: Save the information claimant entered
* Trigger: Claimant choose to make change to claim list or claim
* Precondition: User is a claimant
* Postcondition: For success, user saves information in system
* Basic Flow:
    1. System prompts a destination list.
    2. Claimant clicks "Add a destination" .
    3. System prompts space for user to fill in destination and reason.
    4. Claimant inputs destination and reason and go back to destination list. 
    5. System prompts updated destination list. 
    6. Claimant clicks one destination. 
    7. System prompts a dialogue with option list. 
    8. Claimant chooses "Attach a geolocation".
    9. System prompts a map.
    10. Claimant clicks on the map
    11. System saves the GPS location of the spot chosen by claimant.
