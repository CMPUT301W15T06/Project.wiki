# US02.01.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimListTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantClaimListActivityUITest.java)

* Use Case Name: ExpenseClaimListing
* Participating actors: Claimant
* Goal: Claimant gets all the expense claims, showing for each claim: the starting date of travel, the destination(s) of travel, the claim status, tags, and total currency amount. 
* Trigger: Claimant click "Claimant" button. 
* Precondition: User choose "Claimant" at the beginning.
* Postcondition: For success, claim listing displayed.
* Basic Flow:
    1. System asks user to choose from “Claimant” or “Approver”.
    2. User chooses “Claimant”.
    3. System promotes all the claims with information.
* Exception: 
    1. If there is no claim in the list, system promotes an empty list.

# US02.02.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimListTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantClaimListActivityUITest.java)

* Use Case Name: OrderedClaimListing
* Participating actors: Claimant
* Goal: Claimant gets all the expense claims in order (most recent travel at the top), showing for each claim: the strating date of travel, the destination(s) of travel, the claim status, tags, and total currency amount. 
* Trigger: Claimant click "Claimant" button. 
* Precondition: User choose "Claimant" at the beginning.
* Postcondition: For success, claim listing displayed with starting date as order parameter.
* Basic Flow:
    1. System asks user to choose from “Claimant” or “Approver”.
    2. User choose “Claimant”.
    3. System listing all the claims with information in starting date descendant order.
* Exception: 
    1. If there is no claim in the list, system promotes an empty list.