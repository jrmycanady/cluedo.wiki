
# Tracked Information
* Turns
  * Player's
  * Turn Type
  * Guessed Cards
  * Shown Cards (if any)
  * Stopping Player

* Player State
  * # Guesses with card.
  * Cards they may have
    * When a player stops someone they may have any of the three cards. Eliminate any you know they don't have and then add the remaining to the user's cards they may have. If already present increment times used. 
    * If the card was used only in stopping guesses that include no other cards we know they have then denote that. 
  * 
# Game Processing Algorithms

## Standard Back Calculation
1. Start at the first turn in the turn history.
3. Remove all cards the stopper cannot have.
3. If only one card left the stopper must have the card, update accordingly
4. Mark that information has been found.
5. Process all remaining tasks.
6. If no information was found exit. If information was found start back at step 1.

## Basic Hand Limit
1. If the number of known cards matches the hand limit, mark all other cards as not having.

## Further Hand Limit
1. We know how many cards they don't know.
2. We know how many cards they don't know.
3. We know how many cards we have no info on.
4. We know what cards they could have used to stop.
5. If the possible unique stopping cards plus the known cards is as large as the player hand then we know they can't have the other cards. 
