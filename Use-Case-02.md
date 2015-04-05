# US02.01.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US02_01_01_Test.java)

* Use Case Name: ExpenseClaimListing
* Participating actors: Claimant
* Goal: Claimant gets all the expense claims, showing for each claim: the starting date of travel, the destination(s) of travel, the claim status, tags, and total currency amount. 
* Trigger: Claimant click "Claimant" button. 
* Precondition: User choose "Claimant" at the beginning.
* Postcondition: For success, claim listing displayed.
* Basic Flow:
    1. System asks user to input name and choose from “Claimant” or “Approver”.
    2. User clicks "Change user" .
    3. System prompts a dialogue asking user to input name.
    4. User inputs name and click ok.
    5. System back to main page.
    6. User chooses “Claimant”.
    7. System prompts a cliam list of this user. Each claim includes the starting date of travel, the destination(s) of travel, the claim status, tags, and total currency amounts.

# US02.02.01(C)

[Test Code](hhttps://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US02_02_01_Test.java)

* Use Case Name: OrderedClaimListing
* Participating actors: Claimant
* Goal: Claimant gets all the expense claims in order (most recent travel at the top), showing for each claim: the strating date of travel, the destination(s) of travel, the claim status, tags, and total currency amount. 
* Trigger: Claimant click "Claimant" button. 
* Precondition: User choose "Claimant" at the beginning.
* Postcondition: For success, claim listing displayed with starting date as order parameter.
* Basic Flow:
    1. System asks user to input name and choose from “Claimant” or “Approver”.
    2. User clicks "Change user" .
    3. System prompts a dialogue asking user to input name.
    4. User inputs name and click ok.
    5. System back to main page.
    6. User chooses “Claimant”.
    7. System prompts a cliam list of this user, in order from most recent to oldest claim.

* Exception: 
    1. If there is no claim in the list, system promotes an empty list.

# US02.03.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/US02_03_01_Test.java)

* Use Case Name: FirstDestToHomeDistance
* Participating actors: Claimant
* Goal: Claimant view the distance between home location and first destination. 
* Trigger: Claimant click "Claimant" button. 
* Precondition: User choose "Claimant" at the beginning.
* Postcondition: For success, claimant view the distance between home location and first destination, which is in the last line in claim entry.
* Basic Flow:
    1. System asks user to input name and choose from “Claimant” or “Approver”.
    2. User clicks "Change user" .
    3. System prompts a dialogue asking user to input name.
    4. User inputs name and click ok.
    5. System back to main page.
    6. User chooses “Claimant”.
    7. System prompts a cliam list of this user, in the last line of one entry, the distance between home location and first destination is shown.

* Exception:
    7. If there is no home location, system prompts "You haven't set home geolocation yet!"