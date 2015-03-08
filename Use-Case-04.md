#US04.01.01(C)

[US 04.01.01 Test Case](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseListTest.java)

[US 04.01.01 User Interface Test (1)](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantAddItemUITest.java)

[US 04.01.01 User Interface Test (2)](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantEditItemUITest.java)

Use Case Name:	Add Expense Item

Participating Actors:	Claimant

Goal:	Add one or more expense item to an expense claim with date, category, description, amount, unit of currency

Trigger:	Claimant long click one claim and choose Item List from pop out dialog, then click “Add an item” button

Precondition:	Entry of an expense item to have minimal required navigation in the user interface and Claimant should have exist claim in claim list.

Postcondition:	New expense item is saved or canceled

Basic Flow:

1.	System prompts user to choose from “Claimant” or “Approver”.

2.	User choose “Claimant”.

3.	System listing the claim, prompting for a selection.

4.	Claimant browse and select a claim.

5.	System prompt dialog with a list of option.

6.	Claimant select “Item List”.

7.	System listing the expense item list.

8.	Claimant click “Add an item”.

9.	System prompts claimant to enter the information for the new expense item.

10.	Claimant enter item name and date, then select category from spinner, and enter description, amount, then select unit of currency from spinner, then click “Finish”.

Exception:

4.  If there is no claim, system return to add claim.

10.  If claimant enter the wrong format of date, system display error message.

10.  If claimant enter the amount is not number, system display error message.


#US04.02.01(C)

[US 04.02.01 Test Case](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseTest.java)

[US 04.02.01 User Interface Test](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantEditItemUITest.java)

Use Case Name	Expense Item Category

Participating actors:	Claimant

Goal:	Choose category for an expense item from one of air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.

Trigger:	Claimant click the category spinner, select category from spinner.

Precondition:	Category options includes air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.

Postcondition:	On success, expense item category displayed.

Basic Flow:

1.	System prompts claimant to enter the information for the new expense item.

2.	Claimant choose one of category from category spinner (air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies).

3.	System present the category of this expense item.


#US04.03.01(C)

[US 04.03.01 Test Case](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseTest.java)

[US 04.03.01 User Interface Test](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantEditItemUITest.java)

Use Case Name:	Expense Item Currency

Participating actors:	Claimant

Goal:	Choose unit of currency for an expense item from CAD, USD, EUR, GBP, CHF, JPY, or CNY.

Trigger:	Claimant click the unit of currency spinner, select currency from spinner.

Precondition:	Unit of currency options include CAD, USD, EUR, GBP, CHF, JPY, or CNY.

Postcondition:	On success, unit of currency for expense item displayed.

Basic Flow:

1.	System prompts claimant to enter the information for the new expense item.

2.	Claimant choose one of currency from unit of currency spinner (CAD, USD, EUR, GBP, CHF, JPY, or CNY.).

3.	System present the unit of currency for this expense item.


#US04.04.01(C)

[US 04.04.01 Test Case](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseTest.java)

[US 04.04.01 User Interface Test](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantEditItemUITest.java)


Use Case Name:	Flag Incompleteness

Participating actors:	Claimant

Goal:	Flag an expense item with an incompleteness indicator, even if all item fields have values, so that I am reminded that the item needs further editing.

Trigger:	Claimant long click one claim and choose Item List from pop out dialog, then long click one expense item from expense item list, and select “Flag” from pop out dialog.

Precondition:	Claimant should have exist item in item list.

Postcondition:	On success, expense item is flagged for further editing.

Basic Flow:

1.	System prompts user to choose from “Claimant” or “Approver”.

2.	User choose “Claimant”.

3.	System listing the claim, prompting for a selection.

4.	Claimant browse and select a claim.

5.	System prompt dialog with a list of option.

6.	Claimant select “Item List”.

7.	System listing the expense item list.

8.	Claimant browse and select an expense item.

9.	System prompts dialog with a list of option.

10.	Claimant select “Flag”.

Exception:

4.	If there is no claim, system return to add claim.

8.  If there is no expense item in the list, system return to add expense item.


#US04.05.01(C)

[US 04.05.01 Test Case](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseTest.java)

[US 04.05.01 User Interface Test](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantEditItemUITest.java)


Use Case Name:	 View Expense Item

Participating actors:	Claimant

Goal:	View an expense item and its details.

Trigger:	Claimant long click one claim and choose Item List from pop out dialog, then long click one expense item from expense item list, and select “Detail” from pop out dialog.

Precondition:	Claimant should have exist item in item list.

Postcondition：	On success, expense item detail displayed.

Basic Flow:

1.	System prompts user to choose from “Claimant” or “Approver”.

2.	User choose “Claimant”.

3.	System listing the claim, prompting for a selection.

4.	Claimant browse and select a claim.

5.	System prompt dialog with a list of option.

6.	Claimant select “Item List”.

7.	System listing the expense item list.

8.	Claimant browse and select an expense item.

9.	System prompts dialog with a list of option.

10.	Claimant select “Detail”.

11.	System display the detail of this expense item.

Exception:

4.	If there is no claim, system return to add claim.

11.  If expense item has incomplete information, leave it as blanket and proceed.


#US04.06.01(C)

[US 04.06.01 Test Case](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseListTest.java)

[US 04.06.01 User Interface Test](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantEditItemUITest.java)

Use Case Name:	Edit Expense Item

Participating actors:	Claimant

Goal:	Edit an expense item when it allowed changes.

Trigger:	Claimant long click one claim and choose Item List from pop out dialog, then long click one expense item from expense item list, and select “Detail” from pop out dialog. Next, click “Edit this item”.

Precondition:	Claimant selected claim list’s status should be “In progress” or “Returned”. In addition, it should have exist item in item list for this claim.

Postcondition:	On success, editable item detail displayed.

Basic Flow:

1.	System prompts user to choose from “Claimant” or “Approver”.

2.	User choose “Claimant”.

3.	System listing the claim, prompting for a selection.

4.	Claimant browse and select a claim.

5.	System prompt dialog with a list of option.

6.	Claimant select “Item List”.

7.	System listing the expense item list.

8.	Claimant browse and select an expense item.

9.	System prompts dialog with a list of option.

10.	Claimant select “Detail”.

11.	System display the detail of this expense item.

12.	Claimant click on “Edit this item”.

13.	System display the editable detail of this expense item. 

Exception:

4.  If there is no claim in the list, system return to add claim.

8.   If there is no expense item in the list, system return to add item.

13.  If this expense item is not belong to the claim which status is “In progress” or “Returned”, display error message “This expense item is not editable”.


#US04.07.01(C)

[US 04.07.01 Test Case](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseListTest.java)

[US 04.07.01 User Interface Test](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantEditItemUITest.java)


Use Case Name:	Delete Expense Item

Participating actors:	Claimant

Goal:	Delete an expense item when it allowed changes.

Trigger:	Claimant long click one claim and choose Item List from pop out dialog, then long click one expense item from expense item list, and select “Detail” from pop out dialog. Next, click “Delete this item”.

Precondition:	Claimant selected claim list’s status should be “In progress” or “Returned”. In addition, it should have exist item in item list for this claim.

Postcondition:	On success, item deleted.

Basic Flow:

1.	System prompts user to choose from “Claimant” or “Approver”.

2.	User choose “Claimant”.

3.	System listing the claim, prompting for a selection.

4.	Claimant browse and select a claim.

5.	System prompt dialog with a list of option.

6.	Claimant select “Item List”.

7.	System listing the expense item list.

8.	Claimant browse and select an expense item.

9.	System prompts dialog with a list of option.

10.	Claimant select “Detail”.

11.	System display the detail of this expense item.

12.	Claimant click on “Delete this item”.

Exception:

4.	If there is no claim in the list, system return to add claim.

8.   If there is no expense item in the list, system return to add expense item.

12.  If this expense item is not belong to the claim which status is “In progress” or “Returned”, display error message “This expense item cannot be deleted”.


#US04.08.01(C)


[US 04.08.01 Test Case and UI test](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseListTest.java)

Use Case Name:	Expense List Navigation

Participating actors:	Claimant

Goal:	an expense item to have minimal navigation steps in the user interface

Trigger:	User choose “claimant” from main page, then long click one of claims and select “Item list”

Precondition:	There must have claim, and the procedure before item list as simple as possible.

Postcondition:	On success, user could go into Item list with 3 simple clicks.

Basic Flow:

1.	System prompts user to choose from “Claimant” or “Approver”.

2.	User choose “Claimant”.

3.	System listing the claim, prompting for a selection.

4.	Claimant browse and select a claim.

5.	System prompt dialog with a list of option.

6.	Claimant select “Item List”.

7.	System presents Item list.

Exception: 

4.	If there is no claim in the list, system return to add claim.

7.   If there is no expense item in the list, then User Interface is blanket.


