# Match-3-Together
### The Game:
Match-3-Together is a 2 player match-3-puzzle game, however it differs from ordinary match-3-games like candy crush, because it supports two players simultaneously. The players play in a team on one gameboard and try to reach the goal of getting at least one elimination on each predifined postition. However during the whole game time is running and if the two players don't reach the goal until time runs out they lose.

### How does it work?
A player selects two Elements which then get swapped, as long as one player has selected an element the other is not allowed to select the same. By this rule it's not possible to disturb the other player's swaps. When there are 3 or more elements in one row verticaly or horizontaly they get eliminated.

### Swap-3-Together's Apperance:
The game is planned to be implemented with the help of Phaser.io and therefore will support rather fancy graphics when compared to ascii-graphic games.

### Is there going to be another gamemode too?
Yes, it is, however the focus is set on the basic game at first but as soon as the basic game is finished the implementation of the "Sticky-mode" starts.
#### Sticky-mode: 
After an unsuccessful swap the elements don't go back to their original position immediately, however a time starts running for each element, and as long as it doesn't run out the element sticks to it's position. Therefore it's possible for the player to switch multiple elements while the first one is still in it's swapped position. In order to make the mode not too easy swapped elements are locked and cannot be swapped multiple times. If 3 or more elements are in one line on any moment during the swapping processes they get eliminated. 


 