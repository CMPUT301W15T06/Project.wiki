#US05.01.01(C)

[US 05.01.01 Test Case (1)](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseTest.java)

[US 05.01.01 Test Case (2)](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseListTest.java)

[US05.01.01 UI test](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantEditItemUITest.java)



Use Case Name:	Expense Item List

Participating actors:	Claimant

Goal:	List all the expense item for a claim with their date, category, description, amount, currency, whether there is a photographic receipt, and incompleteness indicator.

Trigger:	Claimant long click one claim and choose “Item List” from pop out dialog.

Precondition:	Entry of an expense item to have minimal required navigation in the user interface. In addition, there must have claim and expense item.

Postcondition:	On success, expense list with all expense items’ date, category, description, amount, currency, whether there is a photographic receipt, and incompleteness indicator.

Basic Flow:

1.	System prompts user to choose from “Claimant” or “Approver”.

2.	User choose “Claimant”.

3.	System listing the claim, prompting for a selection.

4.	Claimant browse and select a claim.

5.	System prompt dialog with a list of option.

6.	Claimant select “Item List”.

7.	System listing the expense item list with each item’s information.

Exception: 

4.   If there is no claim in the list, system return to add claim.

7.   If there is no expense item in the list, then User interface is blanket.


