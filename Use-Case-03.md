# US03.01.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/TagInClaimTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantTagListActivityUITest.java)

* Use name case                  GiveClaimTags
* Participating actor            Claimant
* Goal                           Give an expense claim one or more alphanumeric tags
* Tigger                         As claimant, long click expense claim and click “tags”
* Precondition                   Should be claimant,has tags in tagList and know which claim should be added tags, which tags should be added in
* Postcondition
After select “tags”, click “ok” to confirm or “cancel” to undo “tags”
* Basic Flow:
    1. System prompts a claim list.
    2. Claimant clicks a cliam
    3. System prompts detail of the claim
    4. Claimant clicks option menu
    5. System prompts a dialogue with option list
    6. Claimant clicks "Change Tags"
    7. System prompts a tag list
    8. Claimant checks desired tag(s) and goes back to claim list
    9. System prompts an updated claim list

* Exception: 
    1. step 7: If there's no tag, system goes back to step 1
         1. Claimant clicks option menu
         2. System prompts a dialogue with option list
         3. Claimant clicks "Manage Tag"
         4. System prompts a tag list
         5. Claimant inputs new tag and click "Add"
         6. System prompts an updated tag list
         7. System goes back to step 1



# US03.02.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/TagListTest.java)


[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantTagListActivityUITest.java)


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
    b. if deleting a tag, click the tag you want to delete and click “delete”
    c. if renaming a tag, after rename the tag,  click “Ok” or "Cancel"
* Basic Flow:
    1. System prompts claim list
    2. Claimant clicks option menu
    3. System prompts a dialogue with option list
    4. Claimant clicks "Manage Tag"
    5. System prompts a tag list
    6. 1. If add new tag: Claimant inputs new tag and click "Add"
       2. If rename tage: 
          1. Claimant clicks tag
          2. System prompts a dialogue with option list
          3. Claimant clicks "Edit"
          4. System prompts a dialogue asking claimant to input new name
          5. Claimant inputs new name and goes back to tag list
             1.Claimant clicks "cancel", no change will be done
             2. Claimant clicks "OK"
       3. If delete tage: 
          1. Claimant clicks tag
          2. System prompts a dialogue with option list
          3. Claimant clicks "Delete"
    6. System prompts an updated tag list


# US03.03.01

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/TagInClaimTest.java)

[UI Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ClaimantTagListActivityUITest.java)


* Use name case                       FilterByTags
* Participating actor                 Claimant
* Goal                                To search(filter) the claims by tags ( show only the claims that satisfy at least one of the selected tags)
* Tigger                              As claimant, click “filter by tag” on menu(setting).
* Precondition                        Should be claimant, have some tags in tag list and know what tags you would like to select
* Postcondition                       Click “ok” to confirm the action or “cancel” to undo the action
* Basic Flow:
    1. System prompts a claim list.
    2. Claimant clicks option menu
    3. System prompts an option list
    4. Claimant clicks "Fliter by Tags"
    5. System prompts tag list
    6. Claimant check zero or more tag
       1. Filter
         1. Claimant clicks "Filter Model"
         2. System prompts claims who has checked tag(s)
       2. Not Filter
         1. Claimant clicks "Show All Model"
         2. System prompts all claims





















