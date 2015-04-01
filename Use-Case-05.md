#US05.01.01(C)
[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US05_01_01_Test.java)

* Use Case Name:	Expense Item List
* Participating actors:	Claimant
* Goal:	List all the expense item for a claim with their date, category, description, amount, currency, whether there is a photographic receipt, and incompleteness indicator.
* Trigger:	Claimant clicks one claim .
* Precondition:	Entry of an expense item to have minimal required navigation in the user interface. In addition, there must have claim and expense item.
* Postcondition:	On success, expense list with all expense items’ date, category, description, amount, currency, whether there is a photographic receipt, and incompleteness indicator.
* Basic Flow:
    1. System prompts a claim list.
    2. Claimant clicks a claim
    3. System prompts item list of this claim, for each entry, the date the expense was incurred, the category, the textual description, amount spent, unit of currency, whether there is a photographic receipt, whether there is an attached geolocation, and incompleteness indicator are shown

* Exception: 
    2. if there's no claim in the list, back to step 1


