# Done:

- Rename: 

  - we change class name " CliamList " to "User". Because we notice that"claimList" is not a good name, it contains info of users.

- Long method:

  - In ApproverClaimDetailListActivity.java, it extracted a method outside of onItemClick function, and 

create a new method called showLocation().

  - In ApproverClaimListActivity.java, it extracted a method outside of onClick function, and create a 

some new method that separate each if-else into methods called itemChoice(), approve(), returnClaim(), 

comment(), addComment().

   - In ApproverItenListActivity.java, it extracted a method outside of onClick function, and create a 

new method called click().

- God Class: At the beginning, we only have one controller. But now we change the controller to several controllers that controller different functions.

- Type Checking: Replace conditional with Polymorphism. At the beginning, we create unmodifiableClaim condition and unmodifiableClaim condition in one class. But now, we Replace conditional with Polymorphism and create more classes that different classes contain different conditions. 


# Not Done

- God class:

  - Extract Class:  In Claim.java, it suggests that to add "private ClaimProduct claimProduct = new ClaimProduct()" and to delete "protected String status". But we didn't perform it.

- Long method(extract method)

  - In Claim.java, it suggests that to add a new function called approver. But we didn't perform it.

- Type checking: 
   
  -In ClaimantClaimDetailActivity.class, it suggests that change "SHOW_LOCATION" and "SET_LOCATION" form "private" to "public" and create a new method "getWhichObject". We didn't perform it, because the original function is in click and cannot be inherented.


- Feature Envy:
  -It suggessts to make changes in "ClaimantClaimDetailController.java" and "AppModel.java". It suggests that create the function "addDestination" in "AppModel.java" instead of creating it in "ClaimantClaimDetailController.java". However, we have to make change on model throgh controoler.

