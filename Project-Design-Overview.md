### Motivation
When creating a character by hand for an RPG one does (roughly) the following: make a choice/collection of choices with respect to some aspect of the character (ex. starting ability scores), consult the rules to confirm that one's choice is valid/legal (ex. consult point-buy rules), follow through with consequential rules (ex. adjust ability modifier), repeat the process until no more choices need to be made.  The design for this project mimics this process.
### Description
The project is consists of three *layers*: Choices, Validators, and RuleMasters.  These are coordinated by a single Controller class, and recording the output of said coordination is the responsibility of a Writer class.  The Choices layer consists of a collection of Choice objects, each Choice object being a container for related user input (ex. base ability scores chosen by the user).  Each Choice object in the Choices layer has a corresponding Validator object in the Validation layer and RuleMaster object in the RuleMasters layer.  Once a choice object is updated, the Controller class will check the legality of the choice using the correct Validator.  On a successful Validation, the Controller calls the appropriate RuleMasters to determine derived data, and feeds that into the Writer which records the data to a DisplayCharacter object.  The collection of all choices needed to uniquely determine a character are organized in the CoreCharacter object.
### Class Overview
* **Choice**: An abstract container for user input.  All aspects of a character should be traceable back to a Choice.
* **Controller**: The class responsible for the business logic of character creation _independent_ of game logic.  The coordinator detects when a CoreCharacter has been changed, investigates the change, calls the appropriate Validators, 
calls the appropriate RuleMaster on a successful validation, and forwards the appropriate commands to the Writer object.  
  * This class should be usable with minimal changes for character creators in other game systems.
  * This class should be unique (???)
* **CoreCharacter**: An organized collection of Choice objects.
  * Lightweight class.
  * Multiple Instances should be reasonable.
* **DisplayCharacter**: An organized collection of all values which will be output, or are accessible, on the interface.
  * Heavy class.
  * Should be unique.
* **RuleMaster**: An object responsible for generating derived outcomes.  For instance, if choosing a particular race results in an increase in the Strength attribute, then handling this consequence is the responsibility of a RuleMaster object.  Each coherent collection of consequences should be the responsibility of their own RuleMaster.
* **Validator**: An abstract object for validating the contents of a Choice object (i.e. user input) against game rules.  Each different type of choice should come with its own Validator (ex. A unique Validator for Ability Score point buys).  The validator can also supply a default choice of the type that it validates.
  * **Question:** Should validation output booleans or error codes?
* **Writer**: An object responsible for correctly updating a DisplayCharacter objects with data forwarded from the RuleMaster objects from the Controller.
  * Should be unique.(???)

### Example
* The Choice object for the ability score point buy is an object with six fields, one each for strength, constitution, dexterity, intelligence, wisdom, and charisma scores.
* The Validator checks to ensure that each attribute has an assigned score between 7 and 18 inclusive, then sums to costs of each attribute score and compares it to the 15 point maximum.  In the event that the score exceeds this maximum [an error is thrown/false is returned/the appropriate error code is returned] and no further work is done.  Otherwise the RuleMaster is called.
* The RuleMaster for the ability score buy generates instructions to add the ability scores to the displayed base ability scores, then adds half (rounded down) of ten less than these scores to the ability score modifiers.
* These instructions are carried out by the writer.