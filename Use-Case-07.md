# US 07.01.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US07_01_01_Test.java)

* Use Case Name:	SubmitClaimForApproval
* Participating actors:	Claimant
* Goal:	Claim status as submitted
* Trigger:	Claimant clicks on option menu and choose "Submit this claim"
* Precondition:	There is a claim which is approval but not submitted. User is a claimant
* Postcondition:	User submits this claim
* Basic Flow:
    1. System prompts details of a claim
    2. Claimant clicks option menu
    3. System prompts an option list
    4. Claimant clicks "Submit this claim"
    5. System change claim status to "submitted"

# US 07.02.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US07_02_01_Test.java)

* Use Case Name:	WarningForMissingValueBeforeSubmit
* Participating actors:	Claimant
* Goal:	Visual warning when submit a claim if there are missing value for expense item
* Trigger:	Submit the claim 
* Precondition:	There is a claim; the claim is not submitted; the claim is approval; there is missing value of expense item
* Postcondition:	Warning shows.
* Basic Flow:
    1. System prompts details of a claim
    2. Claimant clicks option menu
    3. System prompts an option list
    4. Claimant clicks "Submit this claim"
    5. System prompts a warning dialogue, to tell user there are missing values, and ask whether to submit it or not


# US 07.03.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US07_03_01_Test.java)

* Use Case Name:	SubmitReturnedClaim
* Participating actors:	Claimant
* Goal:	Submit claim which status of returned
* Trigger:	Claimant clicks "Submit this claim"
* Precondition:	There is a claim; the claim is returned.
* Postcondition:	User submits a returned claim
* Basic Flow:
    1. System prompts a claim list
    2. Claimant clicks on a returned claim
    3. System prompts item list of this claim
    4. Claimant clicks option menu
    5. System prompts a dialogue of option list
    6. Claimant clicks "Submit this claim"
    7. System change state of this claim to "Submitted"


# US 07.04.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US07_04_01_Test.java)

* Use Case Name:	DenoteApprovedClaim
* Participating actors:	Claimant
* Goal:	Denote an approved claim's state as approved
* Trigger:	Submit the claim 
* Precondition:	There is an approved claim.
* Postcondition:	Claimant denote an approved claim as "approved" and no further change is allowed
* Basic Flow:
    1. System prompts a claim list
    2. Claimant clicks an approved claim
    3. System prompts the item list of this claim
    4. Claimant edits this claim

       a. Claimant clicks "Add item"

       b. Claimant clicks option menu and choose "delete this claim"

       c. Claimant clicks option menu and choose "Edit this claim"
    5. System prompts warning message and refuse request of edition to an approved claim


# US 07.05.01

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US07_05_01_Test.java)

* Use Case Name:	See the name of the approver and any comment(s)
* Participating actors:	Claimant
* Goal:	See the name of the approver and any comment(s)
* Trigger:	Click on "Approver and Comments" in option menu
* Precondition:	The claim is approved or submitted
* Postcondition:	Approver and comments are prompted
* Basic Flow:
    1. System prompts claim list
    2. Claimant clicks one claim
    3. System prompts item list of this claim
    4. Claimant clicks option menu
    5. System prompts option list
    6. Claimant prompts infomation of approver and their comment