# US01.01.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimTest.java)

[UI Test Code 1](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/MainActivityUITest.java) ClaimOverall(MainActivity)

[UI Test Code 2](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantAddClaimActivityUITest.java) (ClaimantAddClaimActivity)

* Use Case Name: RecordClaimantInfo
* Participating Actors: Claimant
* Goal: Start a new claim, record the name of the claimant, starting date of travel, and an ending date of travel.
* Trigger: Claimant click the option button, then click “Add a claim” button in the pop-out option dialog.
* Precondition: User is a claimant.
* Postcondition: Claimant saves or cancels new expense claim.
* Basic Flow:
    1. System asks user to choose from “Claimant” or “Approver”.
    2. User chooses “Claimant”.
    3. System promotes the claim list
    4. Claimant clicks on the option button.
    5. System promotes a dialog with a list of option.
    6. Claimant selects “Add a new claim”.
    7. System promotes the information form, with "Name". "starting date" and "ending date".
    8. Claimant enters his/her name under "Name", the starting date of the travel under "starting date", and the ending date of the travel under "ending date".
    11. Claimant clicks “Finish”.
    12. System promotes updated claim list.

# US01.02.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimTest.java)

[UI Test Code 1](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantDestinationReasonActivityUITest.java)


[UI Test Code 2](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantClaimDetailActivityUITest.java)

* Use Case Name: AddDestinationReason
* Participating actors: Claimant
* Goal: Add destinations of travel and an associated reason for travel to each destination.
* Trigger: Claimant click on a claim, then choose "Detail" in the pop-out option dialog.
* Precondition: At least one claim is present in the claim list.
* Postcondition: Claimant saves or cancels new destination and reason.
* Basic Flow:
    1. System asks user to choose from “Claimant” or “Approver”.
    2. Claimant chooses “Claimant”.
    3. System listing the claims.
    4. Claimant long clicks on a desired claim. 
    5. System promotes a option dialog.
    6. Claimant choose "Detail".
    7. System promotes the Claimant's information, and a button "Add destination".
    8. Claimant click on "Add destination".
    9. System promotes the destination form, with "destination" and "reason".
    10. Claimant enters the destination of travel under "destination".
    11. Claimant enters the reason of the destination under "reason".
    12. Claimant clicks "Finish".
* Exception: 
    4. If there is no claim, system return to step 2.

# US01.03.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantAddClaimActivityUITest.java)

* Use Case Name: ViewExpenseClaim
* Participating actors: Claimant
* Goal: Claimant gets an expense claim and the details.
* Trigger: Claimant clicks one claim and select “Detail” in the pop-out option dialog.
* Precondition: At least one claim is present in the claim list.
* Postcondition： For success, claimant gets expense claim detail.
* Basic Flow:
    1. System asks user to choose from “Claimant” or “Approver”.
    2. User chooses “Claimant”.
    3. System promotes the claim list.
    4. Claimant clicks on a desired claim. 
    5. System displays an option dialog.
    6. Claimant chooses "Detail".
    7. System displays the detail of the expense claim. 
* Exception: 
    4. If there is no claim, system returns to step 2.
    7. If expense item has incomplete information, leave it as blanket and proceed.

# US01.04.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantAddClaimActivityUITest.java)

* Use Case Name: EditExpenseClaim
* Participating actors: Claimant
* Goal: Edit an expense claim while changes are allowed.
* Trigger: Claimant clicks one claim and click “Edit”. in the pop-out option dialog.
* Precondition: At least one claim is present in the claim list, and claimant knows which one should be editted 
* Postcondition: For success, the edited information saved and displayed.
* Basic Flow:
    1. System asks user to choose from “Claimant” or “Approver”.
    2. User choose “Claimant”.
    3. System listing the claims.
    4. Claimant long clicks a desired claim. 
    5. System promotes an option dialog.
    6. Claimant clicks “Edit this claim”.
    7. System promotes the editable detail of this expense item. 
    8. Claimant changes the detail information.
    9. Claimant click "Finish".

# US01.05.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantAddClaimActivityUITest.java)

* Use Case Name: DeleteExpenseClaim
* Participating actors: Claimant
* Goal: Delete an expense claim while changes are allowed.
* Trigger: Claimant click one claim and click “Delete” in the pop-out option dialog.
* Precondition: At least one claim is present in the claim list, and claimant knows which one should be deleted 
* Postcondition: For success, claimant delete item.
* Basic Flow:
    1. System asks user to choose from “Claimant” or “Approver”.
    2. User choose “Claimant”.
    3. System lists the claims.
    4. Claimant long clicks on a desired claim. 
    5. System displays an option dialog.
    6. Claimant clicks on “Delete”.

# US01.06.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimTest.java)

[UI Test Case](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantAddClaimActivityUITest.java)

* Use Case Name: SaveInfo
* Participating actors: Claimant
* Goal: Save the information claimant entered
* Trigger: claimant clicks "Finish" button after enter information
* Precondition: User is a claimant
* Postcondition: For success, user saves information in system
* Basic Flow:
    1. Claimant enters information.
    2. Claimant click "Finish" button
    3. System saves the information
* Exception:
    1. If user clicks "Cancel" instead of "Finish", the system saves nothing.