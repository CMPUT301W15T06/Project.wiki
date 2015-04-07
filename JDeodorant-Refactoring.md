# Done:

- Rename: 

  - We rename some class and function names to make them more appropriate. For exmaple, we change class name " CliamList " to "User". Because we notice that"claimList" is not a good name, it not just a list of claims,it also contain some user informations such as user name and user home location, so we think "User" is a better name.

- Long method:

  - In ApproverClaimDetailListActivity.java, it extracted a method outside of onItemClick function, and create a new method called showLocation().

  - In ApproverClaimListActivity.java, it extracted a method outside of onClick function, and create a some new method that separate each if-else into methods called itemChoice(), approve(), returnClaim(), comment(), addComment().

   - In ApproverItenListActivity.java, it extracted a method outside of onClick function, and create a new method called click().

- God Class: At the beginning, we only have one controller "ClaimListController". But then we realized that is a God Class so we seperate it to different controllers which is more meaningful.

- Type Checking: Replace conditional with Polymorphism. At the beginning, we use if else condition check to check if a model class(ex: claim,item,destination,receipt) is modifiable. But now, we Replace conditional with Polymorphism. We create Modifiable and UnModifiable subclasses for those model classes.


# Not Done

- God class:

  - Extract Class:  In Claim.java, it suggests that to add "private ClaimProduct claimProduct = new ClaimProduct()" and to delete "protected String status". But we didn't perform it.

- Long method(extract method)

  - In Claim.java, it suggests that to add a new function called approver. But we didn't perform it.

- Type checking: 
   
  -In ClaimantClaimDetailActivity.class, it suggests that change "SHOW_LOCATION" and "SET_LOCATION" form "private" to "public" and create a new method "getWhichObject". We didn't perform it, because the original function is in click and cannot be inherented.


- Feature Envy:
  -It suggessts to make changes in "ClaimantClaimDetailController.java" and "AppModel.java". It suggests that create the function "addDestination" in "AppModel.java" instead of creating it in "ClaimantClaimDetailController.java". However, we have to make change on model throgh controoler.

