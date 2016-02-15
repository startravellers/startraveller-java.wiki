## Choice Subclasses
In general a Choice object describes the a collection of related choices that a player made with respect to the creation of their character, ex. ability scores, race, name, etc.  The structure of each of these choices is, however, quite different and so we have multiple subclasses of the (abstract) Choice class.
### PointBuy
This subclass is intended to describe any choice which requires that a player distribute points from a pool into a known (small) number of 'categories'.  The prototypical example is the ability score point buy system:  a player chooses values for their Strength, Dexterity, Constitution, Intelligence, Wisdom, and Charisma attributes, then compares their chosen values to a chart to determine the cost of each value, sums these, and must obtain a total not exceeding 15.  Another use case could include investing XP in skills during level-up in some games.
### SingleChoice
This subclass is intended for choices in which the player must choose exactly one option from a known (small) list.  The prototypical example is `species': a player is often given a fixed list of playable races, from which they choose one.
### MultipleChoice
This class is  intended for choices in which players must select a fixed number of things from a fixed (small) list.  Repeats are enabled within the choice object, it is the responsibility of the associated Validator to determine whether the character was allowed to repeat a choice.  The prototypcial example within Star Traveler is class selection: a player must choose three classes from a fixed list for their character.
### Declaration
This subclass is intended for choices in which the player simply declares their choice.  The prototypical example being a character's name.  This class could also be a substitute for SingleChoice for choosing a species.
