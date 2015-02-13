`````__**US09.01.01**__`````
* Use name case                    PushExpenseOnline
* Participating actor              Claimant
* Goal                             Edit claims and items offline and push info online while connected
* Tigger                           As claimant, click “push online” in menu list
* Precondition                     should be claimant and get connectivity
* Postcondition                    None(claims are pushed)
Basic Flow:
1. Claimant click the menu (setting) list
2. Claimant click “push online”
Exception: if click "push online" and no internet, a dialog will appears to notify "no internet connect".

TestCode: https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/TagInClaimTest.java


`````__****US03.01.01****__`````
* Use name case                  GiveClaimTags
* Participating actor            Claimant
* Goal                           Give an expense claim one or more alphanumeric tags
* Tigger                         As claimant, long click expense claim and click “tags”
* Precondition                   Should be claimant,has tags in tagList and know which claim should be added tags, which tags should be added in
* Postcondition
After select “tags”, click “ok” to confirm or “cancel” to undo “tags”
* Basic Flow:
1. System promotes a list of expense claims.
2. Claimant long click one of the expense claims.
3. Claimant click “tags”.
4. Claimant select one or more tags on the “tags” menu.
5. After select them/it, 
    a.claimant click “ok” to confirm the action
    b.Or claimant click “cancel” to undo the action

testCode: https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/TagInClaimTest.java

TagActivityTest: https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantTagListActivityTest.java

``````__**US03.02.01**__``````
* Use name case                     ManageClaimTags
* Participating actor               Claimant
* Goal                              Mange the list of available tags (including add tags, rename tags and delete tags)
* Tigger                            As claimant, click “tags manage” on menu(setting).
* Precondition                      Should be claimant,
a. To add, should know what tag you are going to add
b. To rename, should have some tag in tag list and know which tag you are going to remove.
c. To delete, should have some tag in tag list and know which tag you are going to delete.
* Postcondition                   
a. if adding a new tag, after type in the new tag name, click “add”
b. if deleting a tag, long click the tag you want to delete and click “delete”
c. if renaming a tag, after rename the tag, click “cancel” to undo the action or “ok” to confirm the action
* Basic Flow:
1. Claimant click tags on the menu(setting).
2. After select ”tags manage”,
    a. if adding a new tag, type in the name of new tag and click “add”. To continue add a new tag, repeat the same action.
    b. if deleting a tag, long click the tag you want to delete and click ”delete”
    c. if renaming a tag, long click the tag you want to rename and click “rename”. Next,    type in the new name of the tag on the shown dialog. Click “ok” if confirming the action or click “cancel” to undo the action.
Exception: if add same name of tag, a dialog will show up to notice that the same tagName has been added.

TestCode: https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/TagListTest.java

UI(add)test: https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantTagListActivityUITest.java


``````__****US03.03.01****__``````
* Use name case                       FilterByTags
* Participating actor                 Claimant
* Goal                                To search(filter) the claims by tags ( show only the claims that satisfy at least one of the selected tags)
* Tigger                              As claimant, click “filter by tag” on menu(setting).
* Precondition                        Should be claimant, have some tags in tag list and know what tags you would like to select
* Postcondition                       Click “ok” to confirm the action or “cancel” to undo the action
* Basic Flow:
1. Claimant click tags on the menu(setting).
2. After select ”tags”, a dialog called “select tags” appears.
3. Select one or more tags 
4. a. click “ok” to filter the expense claims by the selected tags
    b. click “cancel” to undo the action

TestCode: https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/TagInClaimTest.java























