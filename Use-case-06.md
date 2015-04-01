# US 06.01.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseItemReceiptTest.java)

[UI TEST CODE](https://github.com/CMPUT301W15T06/Project/commit/1396f85eace167a85e5f3f728802c3ea184e8e7c)

* Use Case Name:	TakePictureOfReceipt
* Participating actors:	Claimant
* Goal:	Add a picture for expense item in case the physical receipt is lost
* Trigger:	click on the expense item and click photo receipt, then click menu, choose take a photo to go to camera app to take a picture
* Precondition:	The expense item is editable; There is a camera; There is a receipt
* Postcondition:	The picture of receipt save to the expense item
* Basic Flow:
    1. System prompts a item list
    2. Claimant clicks one item
    3. System prompts an option list
    4. Claimant clicks "Photo Recipt"
    5. System show a position for recipt
    6. Claimant clicks option menu
    7. System prompts an option list
    8. Claimant clicks "Add a photographic Receipt"
    9. Sysem prompts a dialogue asking claimant to choose which application to use
    10. Claimant clicks action and choose "Always" or "Just once" to start action
    11. System start another application to get a photographic receipt
    12. Claimant choose to accept it or not
    12.1. If accept: go to step 13
    12.2. If not accept, go to step 11
    13. System prompts photographic receipt.


# US 06.02.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseItemReceiptTest.java)

[UI TEST CODE](https://github.com/CMPUT301W15T06/Project/commit/1396f85eace167a85e5f3f728802c3ea184e8e7c)

* Use Case Name:	ViewReceiptOfItem
* Participating actors:	Claimant
* Goal:	View the picture of expense item
* Trigger:	click on the expense item and click photo receipt
* Precondition:	There is a picture of the expense item
* Postcondition:	The picture shows
* Basic Flow:
    1. System prompts a item list
    2. Claimant clicks one item
    3. System prompts an option list
    4. Claimant clicks "Photo Recipt"
    5.1. If receipt exists, system prompts receipt
    5.2. If receipt doesn't exist, system prompts position reserved for receipt


# US 06.03.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseItemReceiptTest.java)

[UI TEST CODE](https://github.com/CMPUT301W15T06/Project/commit/1396f85eace167a85e5f3f728802c3ea184e8e7c)

* Use Case Name:	DeleteReceiptOfItem
* Participating actors:	Claimant
* Goal:	Delete the picture of expense item
* Trigger:	Long click on the expense item and click photo receipt, choose delete
* Precondition:	There is a picture of the expense item
* Postcondition:	The picture is deleted
* Basic Flow:
    1. System prompts a item list
    2. Claimant clicks one item
    3. System prompts an option list
    4. Claimant clicks "Photo Recipt"
    5. System prompts receipt
    6. Claimant clicks option menu
    7. System prompts option list
    8. Claimant clicks "Delete this photographic Receipt"
    9. System deletes photo and prompts blank page

# US 06.04.01(C)

[Test Code](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ExpenseItemReceiptTest.java)

[UI test ](https://github.com/CMPUT301W15T06/Project/blob/master/AppTest/src/ca/ualberta/CMPUT301W15T06/test/ApproverReciptActivityUITest.java)

* Use Case Name:	Picture size

* Participating actors:	Sysadmin

* Goal:	Want each receipt image file to be under 65536 bytes in size

* Trigger:	Save picture

* Precondition:	Take a picture

* Postcondition:	The picture size is under 65536 bytes in size

Basic Flow:

    1. Claimant choose to accept a image file

    2.	Sysadmin will test the image file to be under 65536 bytes in size

       2.1	Image size under 65536 bytes

       2.2	Image size more than 65536 bytes

    3.	Save the image

       3.1 if image size more than 65536 bytes, resize the image


