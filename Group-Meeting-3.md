# Group Meeting 3
stand up meeting:
- **what have we done so far?**
  - Jingjiao Ni: feedback for glossary and plan and base code for part 4
  - Tianqi Xiao: UI test case for 1&2, and edit UML
  - Jiafeng Wu: part of UML AND modify the test case
  - Xinyi Pan :  part of UML AND modify the UI test case for Expense Item
  - Xinyi Wu: draw UML and use case 3&9 parts, add more UI test code
  - Han Wang: umL, AND TEST case for 8
- **what are the plan for next?**
  - Jingjiao Ni: edit UML . DO part 4
  - Tianqi Xiao: PART 4
  - Jiafeng Wu: test case
  - Xinyi Pan : edit Ui test case and uml
  - Xinyi Wu: edit UI and do the part 4
  - Han Wang: do more on test case
- **what block you now?**
  - Jingjiao Ni: UML
  - Tianqi Xiao: UML problem
  - Jiafeng Wu: UML problem.
  - Xinyi Pan:  UI test code 
  - Xinyi Wu: how to test textview menu
  - Han Wang: UML problem

**UML**
- problem: some view, model and one controller
- the controller is change something, the function is wrong 

  (add, remove should in controller not in model)

- a claim has items, should have a black diamond to item, black item to all the parts.
  (eg: in C, pointer --- white diamond, not a part of me)

- claim (setter, getter, revolution)

- thing to modify goes to the controller

- broke class to view, controller(changing the model--add/remove), model(getter/setter)

- want controller to get data fom model, extend

- otherclass, manipulate those object

- when user want to edit a claim, it goes to the controller, and controller is a part of user interface

- 6 models, and for read-only interface, it does not need controller.
  (eg: claimant-controller-claimlist(model), approver(view)-claimlist(model))

- view should be observable

- single line between model, which pinters to each other white diamond - white diamond

- claim model should have a list of observers/listeners (add function: add observer)
  (eg: two people watch one claim different activity at the same time)

- solid single line with triangle --- observerable

**UI test case**:

- eg: us01.01.01
  choose approver and claimant -- ensure they are on screen
  need to test everything in the use case

- needs to write all steps in the test case.

- options menu:(google it)
  make some resources to define the menu

Joshua's Advice:

1. edit UML first, then edit test code, finally write code.

Do the UML now!!!!!!!!