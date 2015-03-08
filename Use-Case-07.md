# US 07.01.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseClaimStatus.java)

Use Case Name:	Submit an expense claim for approval

Participating actors:	Claimant

Goal:	Claim status as submitted

Trigger:	Long click on claim and choose Submit 

Precondition:	There is a claim; the claim is not submitted; the claim is approval.

Postcondition:	The claim is submitted

Basic Flow:

1.	System prompt a list of claim list

2.	Claimant long click a claim

3.	System prompt a dialog allowing claimant to choose which action to execute

4.	Claimant choose submit

--------------------------------------------------------------------------------------------------------------------


# US 07.02.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseClaimStatus.java)


Use Case Name:	Visual warning when submit a claim if there are missing value for expense item

Participating actors:	Claimant

Goal:	Show warning

Trigger:	Submit the claim 

Precondition:	There is a claim; the claim is not submitted; the claim is approval; there is missing value of expense item

Postcondition:	Warning shows.

Basic Flow:

1.	System prompt a list of claim list

2.	Claimant long click a claim

3.	System prompt a dialog allowing claimant to choose which action to execute

4.	Claimant choose submit

5.	System prompt a dialog shows that there is/are missing value for which expense item.

--------------------------------------------------------------------------------------------------------------------


# US 07.03.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseClaimStatus.java)


Use Case Name:	Submit claim which status of returned

Participating actors:	Claimant

Goal:	Submit claim which status of returned

Trigger:	Submit the claim 

Precondition:	There is a claim; the claim is returned.

Postcondition:	Submit the claim

Basic Flow:

1.	System prompt a list of claim list

2.	Claimant long click a claim

3.	System prompt a dialog allowing claimant to choose which action to execute

4.	Claimant choose submit

--------------------------------------------------------------------------------------------------------------------


# US 07.04.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseClaimStatus.java)


Use Case Name:	Submit claim which status of approved

Participating actors:	Claimant

Goal:	Submit claim which status of approved

Trigger:	Submit the claim 

Precondition:	There is a claim; the claim is approved.

Postcondition:	Submit the claim

Basic Flow:

1.	System prompt a list of claim list

2.	Claimant long click a claim

3.	System prompt a dialog allowing claimant to choose which action to execute

4.	Claimant choose submit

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