# US08.01.01

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverClaimListTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverClaimListActivityUITest.java)

* Use case name:              ViewExpenseClaimList
* Participating actors:       Approver
* Goal:                       View submitted claims and details
* Trigger:                    User chooses “approver” option
* Precondition:               User is an approver
* Postcondition:              System promotes claim list and part of details
* Basic Flow:
    1. System asks user to input name and choose from “Claimant” or “Approver”.
    2. User clicks "Change user" .
    3. System prompts a dialogue asking user to input name.
    4. User inputs name and click ok. 
    5. System back to main page. 
    6. User chooses “Approver”.
    7. System prompts a submitted claim list
    8. Approver long clicks a claim
    9. System prompts a dialogue with options
    10. Approver clicks "Return this claim"

# US08.02.01:

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverClaimListTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverClaimListActivityUITest.java)

* Use case name:              ListClaimsByDate
* Participating actors:       None
* Goal:                       List of submitted claims is sorted by starting date
* Trigger:                    Approver chooses “approver” role
* Precondition:               User is an approver
* Postcondition:              Claims are listed from oldest to most recent
* Basic Flow:
    1. System asks user to input name and choose from “Claimant” or “Approver”.
    2. User clicks "Change user" .
    3. System prompts a dialogue asking user to input name.
    4. User inputs name and click ok. 
    5. System back to main page. 
    6. User chooses “Approver”.
    7. System prompts a submitted claim list, ordered by starting date


# US08.03.01:

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverClaimDetailListTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverClaimDetailListActivityUITest.java)


* Use case name:              ViewSubmittedClaimDetials
* Participating actors:       Approver
* Goal:                       Get submitted claims’ details
* Trigger:                    Approver long clicks one claim and choose “details”
* Precondition:               Approver knows which claim to choose
* Postcondition:              Story book shows all the details of one expense claim
* Basic Flow:
    1. System asks user to input name and choose from “Claimant” or “Approver”.
    2. User clicks "Change user" .
    3. System prompts a dialogue asking user to input name.
    4. User inputs name and click ok. 
    5. System back to main page. 
    6. User chooses “Approver”.
    7. System prompts a submitted claim list
    8. Approver clicks one claim
    9. System prompts option list
    10. Approver clicks "Details"
    11. System prompts all details of this claim

# US08.04.01:

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverItemListTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverItemListActivityUITest.java)

* Use case name:              ViewExpenseItemList
* Participating actors:       Approver
* Goal:                       View all expense items in one claim
* Trigger:                    Approver long clicks one claim and choose “Item List”
* Precondition:               Approver knows which claim to choose
* Postcondition:              Story book promotes expense item list of this expense claim, and some of its details.
* Basic Flow:
* 1. System promote a list of expense claims
* 2. Approver long clicks one expense claim which approver wants to get expense item list from
* 3. System promotes a dialogue asking approver to choose action
* 4. Approver choose “Item List”
* 5. System promotes expense item list of this expense claim, including its name, date, category, description, price (amount and unit of currency) and whether a photographic receipt exists.


# US08.05.01:

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverReciptTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverReciptActivityUITest.java)

* Use case name:              ViewPhotoReceipt
* Participating actors:       Approver
* Goal:                       View attached photographic receipt for expense item
* Trigger:                    Approver long clicks an expense item and choose “Photo recipt
* Precondition:               Approver knows which item’s receipt they want to check
* Postcondition:              Story book promotes the photographic receipt for the item
* Basic Flow:
* 1. System promotes a list of expense item
* 2. Approver long click one item which contains photo receipt
* 3. System promotes a dialogue allowing approver to choose which action to execute
* 4. Approver choose “Photo recipt”
* 5. System checks if there is a recipt
*   5.1. If there exists a recipt, system promotes recipt
*   5.2. If recipt does not exist, system promotes dialogue to warning user there is no recipt


# US08.06.01:

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverClaimListTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverClaimListActivityUITest.java)

* Use case name:              AddExpenseClaimComment
* Participating actors:       Approver
* Goal:                       Add comment for submitted expense claim to commit updates
* Trigger:                    Approver long clicks expense claim and choose “Comment”
* Precondition:               Approver knows which claim should be added comment
* Postcondition:              Comment for the claim is saved or canceled
* Basic Flow:
* 1. System promotes a list of expense claims
* 2. Approver long click one claim which they want to add comment for
* 3. System promotes a dialogue allowing approver to choose which action to execute
* 4. Approver click “Comment”
* 5. System promotes a dialogue allowing approver to input comment
* 6. Approver enters comment
* 7. Last chance for approver to choose to save comment or not
*   7.1. Approver choose “Ok”
*     7.1.1. System saves comment and returns to claim list view
*   7.2. Approver choose “Cancel”
*     7.2.1. System returns to claim list view without saving comment


# US08.07.01:

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverClaimListTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverClaimListActivityUITest.java)

* Use case name:              ReturnExpenseClaim
* Participating actors:       Approver
* Goal:                       Return a submitted expense claim to update claim, and ask approver to set name
* Trigger:                    Approver long clicks one of the claims and choose “Return”
* Precondition:               Approver knows which claim to return
* Postcondition:              The claim is returned and more update is allowed
* Basic Flow:
* 1. System promotes expense item list
* 2. Approver long clicks the claim to be returned
* 3. System promotes a list of actions for approver to choose
* 4. Approver choose “Approve”
* 5. System promotes space for approver to set name
* 6. Approver inputs name
* 7. Last chance for approver to choose to return claim or not
*   7.1. Approver clicks “Ok”
*     7.1.1. System saves name, changes state to “returned” and returns to list view
*   7.2. Approver clicks “Cancel”
*     7.2.1. System returns to list view without saving or changing state


# US08.08.01:

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverClaimListTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverClaimListActivityUITest.java)

* Use case name:              ApproveExpenseClaim
* Participating actors:       Approver
* Goal:                       Approve a submitted expense claim as a final version, and set approver’s name
* Trigger:                    Approver long clicks one expense claim and choose “Approve”
* Precondition:               Approver knows which claim to approve
* Postcondition:              Claim is approved and no further change is allowed
* Basic Flow:
* 1. System promotes list view of expense claims
* 2. Approver long clicks one expense cliam
* 3. System promotes a list of actions
* 4. Approver chooses “Approve”
* 5. System promotes space for Approver setting name
* 6. Approver inputs name
* 7. Last chance for approver to choose to approve claim or not
*   7.1. Approver chooses “Ok”
*     7.1.1. System saves name, changes state to “approved” and returns to list view
*   7.2. Approver chooses “Cancel”
*     7.2.1. System returns to list view without saving or changing state


# US08.09.01:

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverClaimListTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverClaimListActivityUITest.java)

* Use case name:            RefuseClaimantChanging
* Participating actors:     Claimant
* Goal:                     Refuse claimants' request of changing status
* Trigger:                  Claiment long clicks claim and chooses 'return' or 'approve' option
* Precondition:             User is a claimant
* Postcondition:            Claim is not returned or approved
* Basic Flow:
* 1. System promotes list view of expense claims
* 2. Claimant long clicks one expense cliam
* 3. System promotes a list of actions
*   4.1. Claimant chooses "Approve"
*   4.2. Claimant chooses "Return"
* 5. System promotes warning to tell claimant request is refused
* 6. System promotes list view without changing anything