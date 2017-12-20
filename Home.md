# Match-3-Together
### The Game:
Match-3-Together is a 2 player match-3-puzzle game, however it differs from ordinary match-3-games like candy crush, because it supports two players simultaneously. The players play in a team on one gameboard and try to reach the goal of getting at least one elimination on each predifined postition. However during the whole game time is running and if the two players don't reach the goal until time runs out they lose.

### How does it work?
A player selects two Elements which then get swapped, as long as one player has selected an element the other is not allowed to select the same. By this rule it's not possible to disturb the other player's swaps. When there are 3 or more elements in one row verticaly or horizontaly they get eliminated.

### Swap-3-Together's Apperance:
The game is planned to be implemented with the help of Phaser.io and therefore will support rather fancy graphics when compared to ascii-graphic games.

### Is there going to be another gamemode too?
Yes, it is, however the focus is set on the basic game at first but as soon as that is finished the implementation of the "Lightning-mode" starts.
Basic: After an unsuccessful swap the elements don't go back to their original position immediently 
After a player swaps two elements of the gameboard a short timer starts running, while this timer is running the players are still allowed to keep swapping until time runs out and the swapped element goes back to it's original position step by step while the element is going back it is locked and no further swaps can be made with it. If 3 or more elements are in one line on any moment during the swapping processes they get eliminated.

 