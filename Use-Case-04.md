#US04.01.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US04_01_01_Test.java)

* Use Case Name:	AddExpenseItem
* Participating Actors:	Claimant
* Goal:	Add one or more expense item to an expense claim with date, category, description, amount, unit of currency
* Trigger:	Claimant long click one claim and choose Item List from pop out dialog, then click “Add an item” button
* Precondition:	Entry of an expense item to have minimal required navigation in the user interface and Claimant should have exist claim in claim list.
* Postcondition:	New expense item is saved or canceled
* Basic Flow:
     1. System prompts claim list.
     2. Claimant clicks one cliam
     3. System prompts details
     4. Claimant clicks "Add an item"
     5. System prompts claimant to enter the information for the new expense item. 
     6. Claimant enter item date, then select category from spinner, and enter description, amount, then select unit of currency from spinner, and return to item list.
     7. System prompts updated item list

#US04.02.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US04_02_01_Test.java)

* Use Case Name:	ExpenseItemCategory
* Participating actors:	Claimant
* Goal:	Choose category for an expense item from one of air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.
* Trigger:	Claimant click the category spinner, select category from spinner.
* Precondition:	Category options includes air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies.
* Postcondition:	On success, expense item category displayed.
* Basic Flow:
    1. System prompts interface asking claimant to edit item
    2. Claimant clicks spinner under "category"
    3. System prompts category list, including air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, and supplies.
    4. Claimant choose one of these options
    5. System prompts updated interface


#US04.03.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US04_03_01_Test.java)

* Use Case Name:	ExpenseItemCurrency
* Participating actors:	Claimant
* Goal:	Choose unit of currency for an expense item from CAD, USD, EUR, GBP, CHF, JPY, or CNY.
* Trigger:	Claimant click the unit of currency spinner, select currency from spinner.
* Precondition:	Unit of currency options include CAD, USD, EUR, GBP, CHF, JPY, or CNY.
* Postcondition:	On success, unit of currency for expense item displayed.
* Basic Flow:
    1. System prompts interface asking claimant to edit item
    2. Claimant clicks spinner under "category"
    3. System prompts currency list, including CAD, USD, EUR, GBP, CHF, JPY, and CNY
    4. Claimant clicks one of them
    5. System prompts updated interface


#US04.04.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US04_04_01_Test.java)

* Use Case Name:	FlagIncompleteness
* Participating actors:	Claimant
* Goal:	Flag an expense item with an incompleteness indicator, even if all item fields have values, so that I am reminded that the item needs further editing.
* Trigger:	Claimant long click one claim and choose Item List from pop out dialog, then long click one expense item from expense item list, and select “Flag” from pop out dialog.
* Precondition:	Claimant should have exist item in item list.
* Postcondition:	On success, expense item is flagged for further editing.
* Basic Flow:
    1. System prompts an item list
    2. Claimant clicks one item
    3. System prompts a dialogue with options
    4. Claimant clicks "Flag/Deflag for Incompleteness"
    5. System change state of "Incompleteness" of this item and prompts updated item list

#US04.05.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US04_05_01_Test.java)

* Use Case Name:	 ViewExpenseItem
* Participating actors:	Claimant
* Goal:	View an expense item and its details.
* Trigger:	Claimant click one claim, then click one item from Item List, and select “Detail” from pop out dialog.
* Precondition:	Claimant should have exist item in item list.
* Postcondition：	On success, expense item detail displayed.
* Basic Flow:
    1. System prompts item list
    2. Claimant clicks one item
    3. System prompts a dialogue with options
    4. Claimant clicks "Details"
    5. System prompts item details

#US04.06.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US04_06_01_Test.java)

* Use Case Name:	EditExpenseItem
* Participating actors:	Claimant
* Goal:	Edit an expense item when it allowed changes.
* Trigger:   Claimant click one claim, then click one item from Item List, and select “Detail” from pop out dialog. Next, click “Edit this item”.
* Precondition:	Claimant selected claim list’s status should be “In progress” or “Returned”. In addition, it should have exist item in item list for this claim.
* Postcondition:	On success, editable item detail displayed.
* Basic Flow:
    1. System prompts item list
    2. Claimant clicks one item
    3. System prompts a dialogue with options
    4. Claimant clicks "Details"
    5. System prompts item details
    6. Claimant clicks "Edit this Item"
    7. System prompts the interface that allows claimant to edit.
    8. Claimant edit whatever he/she wants then goes back to item list.
    9. System prompts an updated item list.
* Exception:
    7. If the state of the claim is "submitted" or "approved", system prompts warning and reject edition, and go back to step 5.





#US04.07.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US04_07_01_Test.java)

* Use Case Name:	DeleteExpenseItem
* Participating actors:	Claimant
* Goal:	Delete an expense item when it allowed changes.
* Trigger:  Claimant click one claim, then click one item from Item List, and select “Detail” from pop out dialog.  Next, click “Delete this item”.
* Precondition:	Claimant selected claim list’s status should be “In progress” or “Returned”. In addition, it should have exist item in item list for this claim.
* Postcondition:	On success, item deleted.
* Basic Flow:
    1. System prompts item list
    2. Claimant clicks one item
    3. System prompts a dialogue with options
    4. Claimant clicks "Details"
    5. System prompts item details
    6. Claimant clicks "Delete this Item"
    7. System deletes this itme and prompts an updated item list.
* Exception:
    7. If the state of the claim is "submitted" or "approved", system prompts warning and reject deleting, and go back to step 5.


#US04.08.01(C)


[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US04_08_01_Test.java)

* Use Case Name:	ExpenseListNavigation
* Participating actors:	Claimant
* Goal:	an expense item to have minimal navigation steps in the user interface
* Trigger:	User choose “claimant” from main page, then long click one of claims and select “Item list”
* Precondition:	There must have claim, and the procedure before item list as simple as possible.
* Postcondition:	On success, user could go into Item list with 3 simple clicks.
* Basic Flow:
    1. System asks user to input name and choose from “Claimant” or “Approver”.
    2. User clicks "Change user" .
    3. System prompts a dialogue asking user to input name.
    4. User inputs name and click ok. 
    5. System back to main page. 
    6. User chooses “Claimant”. 
    7. System prompts a claim list of this user. 
    8. Claimant clicks one claim
    9. System prompts item list of this claim


#US04.09.01(C)


[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US04_09_01_Test.java)

* Use Case Name:	GeolocationToItem
* Participating actors:	Claimant
* Goal:	attach a geolocation to an editable expense item
* Trigger:	Claimant clicks "Attach a geolocation" in dialogue
* Precondition:	There exists at least one item
* Postcondition:	On success, claimant add geolocation to an item.
* Basic Flow:
    1. System prompts an item list.
    2. User clicks an item.
    3. System prompts a list of options.
    4. User clicks "Attach a geolocation. 
    5. System prompts a map. 
    6. User chooses geolocation on map. 
    7. System prompts longitute and latitute. 
    8. Claimant back to item list
    9. System marks "Geolocation" of this item as "HAVE"