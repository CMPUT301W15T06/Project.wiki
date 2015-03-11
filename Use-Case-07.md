# US 07.01.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseClaimStatus.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US07_01_01_UiTest.java)

Use Case Name:	SubmitClaimForApproval

Participating actors:	Claimant

Goal:	Claim status as submitted

Trigger:	Claimant long clicks on claim and choose "Submit this claim"

Precondition:	There is a claim which is approval but not submitted. User is a claimant

Postcondition:	User submits this claim

Basic Flow:

1.	System prompts a list of claim list

2.	Claimant long clicks a claim

3.	System prompts a dialog allowing claimant to choose which action to execute

4.	Claimant chooses "Submit this claim"
5.      System promotes claim list with updated state (submitted)

Exception: 

5.If there are missing values in this claim, system promotes a dialogue, asking the claimant whether to submit it or not
 
--------------------------------------------------------------------------------------------------------------------

# US 07.02.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseClaimStatus.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US07_02_01_UiTest_UNFINISHED.java)

Use Case Name:	WarningForMissingValueBeforeSubmit

Participating actors:	Claimant

Goal:	Visual warning when submit a claim if there are missing value for expense item

Trigger:	Submit the claim 

Precondition:	There is a claim; the claim is not submitted; the claim is approval; there is missing value of expense item

Postcondition:	Warning shows.

Basic Flow:

1.	System prompts a list of claim list

2.	Claimant long clicks a claim

3.	System prompts a dialogue allowing claimant to choose which action to be executed

4.	Claimant chooses Submit this claim

5.	System prompts a dialog shows that there is/are missing value for which expense item, and allows claimant to choose whether to submit it or not

6. Claimant chooses to submit

7. System prompts an updated claim list

Exception:

 6.Claimant chooses not to submit, system goes back to step 1

--------------------------------------------------------------------------------------------------------------------


# US 07.03.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseClaimStatus.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US07_03_01_UiTest.java)

Use Case Name:	SubmitReturnedClaim

Participating actors:	Claimant

Goal:	Submit claim which status of returned

Trigger:	Claimant clicks "Submit this claim"

Precondition:	There is a claim; the claim is returned.

Postcondition:	User submits a returned claim

Basic Flow:

1.	System prompts a list of claim list

2.	Claimant long clicks a claim

3.	System prompts a dialog allowing claimant to choose which action to execute

4.	Claimant chooses submit

--------------------------------------------------------------------------------------------------------------------


# US 07.04.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseClaimStatus.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US07_04_01_UiTest.java)

Use Case Name:	DenoteApprovedClaim

Participating actors:	Claimant

Goal:	Denote an approved claim's state as approved

Trigger:	Submit the claim 

Precondition:	There is an approved claim.

Postcondition:	Claimant denote an approved claim as "approved" and no further change is allowed

Basic Flow:

1.	System prompts a list of claim list

2.	Claimant long clicks a claim

3.	System prompts a dialog allowing claimant to choose which action to execute

4.	Claimant chooses "Approve this claim"

5. System promopts an updated claim list with the state of that claim being modified as "approved"

Exception:

5. If the claim has been submitted or approved, system returns to step 1

--------------------------------------------------------------------------------------------------------------------


# US 07.05.01

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseClaimStatus.java)

Use Case Name:	See the name of the approver and any comment(s)

Participating actors:	Claimant

Goal:	See the name of the approver and any comment(s)

Trigger:	Long click on claim, choose approve info

Precondition:	There is a claim; the claim is approved or submitted

Postcondition:	See the informations

Basic Flow:

1.	System prompt a list of claim list

2.	Claimant long click a claim

3.	System prompt a dialog allowing claimant to choose which action to execute

4.	Claimant choose approved info

5.	System prompt show the approver’s name and comments.