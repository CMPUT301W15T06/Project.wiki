# US09.01.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/TagInClaimTest.java)

[UI Test Code] (https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantClaimListActivityUITest.java)

* Use name case:                PushExpenseOnline
* Participating actor:              Claimant
* Goal                :             Edit claims and items offline and push info online while connected
* Tigger               :            As claimant, click “push online” in menu list
* Precondition:      should be claimant and get connectivity
* Postcondition:                    None(claims are pushed)
* Basic Flow:
    1. Claimant chooses to add a new claim
    2. System pushes claim online as soon as it gets connectivity
    3. Claimant edits claim
    4. System updates information as soon as it gets connectivity
* Exception: if click "push online" and no internet, a dialog will appears to notify "no internet connect".
