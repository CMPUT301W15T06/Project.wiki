# US01.01.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimTest.java)

[UI Test Code 1](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/MainActivityUITest.java) ClaimOverall(MainActivity)

[UI Test Code 2](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantAddClaimActivityUITest.java) (ClaimantAddClaimActivity)

* Use Case Name: RecordClaimantInfo
* Participating Actors: Claimant
* Goal: Start a new claim, record the name of the claimant, starting date of travel, and an ending date of travel.
* Trigger: Claimant click the option button, then click “Add a claim” button in the pop-out option dialog.
* Precondition: Enter valid Name and date.
* Postcondition: New expense claim is saved or canceled
* Basic Flow:
    1. System asks user to choose from “Claimant” or “Approver”.
    2. User choose “Claimant”.
    3. System listing the claims, with a option button.
    4. User click on the option button.
    5. System shows a dialog with a list of option.
    6. Claimant select “Add a new claim”.
    7. System shows the information form, with "Name". "starting date" and "ending date".
    8. Claimant enter his/her name under "Name".
    9. Claimant enter the starting date of the travel under "starting date".
    10. Claimant enter the ending date of the travel under "ending date".
    11. User click “Finish”.
* Exception:
    1. If claimant enter the wrong format of date, system display error message.

# US01.02.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimTest.java)

[UI Test Code 1](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantDestinationReasonActivityUITest.java)


[UI Test Code 2](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantClaimDetailActivityUITest.java)

* Use Case Name: AddDestinationReason
* Participating actors: Claimant
* Goal: Add destinations of travel and an associated reason for travel to each destination.
* Trigger: Claimant long click on a claim, then choose "Detail" in the pop-out option dialog.
* Precondition: At least one claim is present in the claim list.
* Postcondition: New destination and reason are saved or canceled.
* Basic Flow:
    1. System asks user to choose from “Claimant” or “Approver”.
    2. User choose “Claimant”.
    3. System listing the claims.
    4. User long click on a desired claim. 
    5. System display a option dialog.
    6. User choose "Detail".
    7. System display the Claimant's information, and a button "Add destination".
    8. User click on "Add destination".
    9. System shows the destination form, with "destination" and "reason".
    10. Claimant enter the destination of travel under "destination".
    11. Claimant enter the reason of the destination under "reason".
    12. User click "Finish".
* Exception: 
    1. If there is no claim, system return to add claim.

# US01.03.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantAddClaimActivityUITest.java)

* Use Case Name: ViewExpenseClaim
* Participating actors: Claimant
* Goal: View an expense claim and the details.
* Trigger: Claimant long click one claim and select “Detail” in the pop-out option dialog.
* Precondition: At least one claim is present in the claim list.
* Postcondition： For success, expense claim detail displayed.
* Basic Flow:
    1. System asks user to choose from “Claimant” or “Approver”.
    2. User choose “Claimant”.
    3. System listing the claims.
    4. User long click on a desired claim. 
    5. System display a option dialog.
    6. User choose "Detail".
    7. System display the detail of the expense claim. 
* Exception: 
    1. If there is no claim, system return to add claim.
    2. If expense item has incomplete information, leave it as blanket and proceed.

# US01.04.01

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantAddClaimActivityUITest.java)

* Use Case Name: EditExpenseClaim
* Participating actors: Claimant
* Goal: Edit an expense claim while changes are allowed.
* Trigger: Claimant long click one claim and click “Edit”. in the pop-out option dialog.
* Precondition: At least one claim is present in the claim list. 
* Postcondition: For success, the edited information saved and displayed.
* Basic Flow:
    1. System asks user to choose from “Claimant” or “Approver”.
    2. User choose “Claimant”.
    3. System listing the claims.
    4. User long click on a desired claim. 
    5. System display a option dialog.
    6. Claimant click on “Edit”.
    7. System display the editable detail of this expense item. 
    8. User changes the detail information.
    9. User click "Finish".
* Exception:
    1. If there is no claim, system return to add claim.

# US01.05.01

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantAddClaimActivityUITest.java)

* Use Case Name: DeleteExpenseClaim
* Participating actors: Claimant
* Goal: Delete an expense claim while changes are allowed.
* Trigger: Claimant long click one claim and click “Delete” in the pop-out option dialog.
* Precondition: At least one claim is present in the claim list. 
* Postcondition: For success, item deleted.
* Basic Flow:
    1. System asks user to choose from “Claimant” or “Approver”.
    2. User choose “Claimant”.
    3. System listing the claims.
    4. User long click on a desired claim. 
    5. System display a option dialog.
    6. Claimant click on “Delete”.
* Exception:
    1. If there is no claim in the list, system return to add claim.

# US01.06.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimTest.java)

[UI Test Case](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantAddClaimActivityUITest.java)

* Use Case Name: SaveInfo
* Participating actors: Claimant
* Goal: Save the information claimant entered
* Trigger: claimant click "Finish" button after enter the information
* Precondition: The information entered is not empty
* Postcondition: For success, the information saved, which can be edit and retrieve in future
* Basic Flow:
    1. Claimant enters information.
    2. Claimant click "Finish" button
    3. System save the information
    4. System shows the list of claimant with updated detail information.
* Exception:
    1. If user click "Cancel" instead of "Finish", the system return null.