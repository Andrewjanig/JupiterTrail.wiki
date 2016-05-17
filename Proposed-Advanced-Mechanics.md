# Propositions

Following the successful completion and implementation of Version 1.0 (The final working edition of the game) should time constraints allow, several bonus features can be added to the game to introduce complexity and a more rewarding experience for players. These are merely suggestions which are subject to change and purely optional for developers to create and implement.

### Implementation of the streak system

_The streak system is a game mechanic in which players are either positively or negatively awarded based on their performance, for example; a player who allows their crew to persistently suffer from illness will suffer a blow to their morale resulting in a higher probability of negative events unfolding as well as potential complications. This will add complexity and diversity to the game._

Changes to the code will most likely include:
* The introduction of a new 'Karma' resource.
* Manipulation of this resource will influence the 'random' nature of events.
* Another factor for high score calculation. (Higher karma will grant more score)

### Implementation of the Wormhole (Risk vs Reward) system
_Before approaching Jupiter players who choose to play the game on the hardest difficulty setting are given a choice between completing the game and accepting their high score or traveling into a wormhole, this will put their voyage at risk but there are also several more events unique to the wormhole which can have both prosperous and detrimental effect._

Changes to the code will most likely include:
* The introduction of new unique events.
* A 'crossroads' screen in which a player will be prompted to choose between certain victory and a risk.
* Another factor for high score calculation. (Events in the wormhole will act as a score multiplier).

### Implementation of the Caesium investment system
_Throughout the course of the game the player will generate credits as a product of their voyage. This system will allow players to invest any spare credits (at their own risk) for a greater reward which scales in value that can be claimed at the next checkpoint. The investment bonuses will be voided upon collection and the player will have to accrue investment bonuses again from 0%._

Changes to the code will most likely include:
* Introduction of a new menu at each checkpoint including the beginning of the game.
* A display for both the investment bonus (percentage) and the total withdraw-able amount (integer).

