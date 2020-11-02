## Pivotal Tracker
[Pivotal Tracker](https://www.pivotaltracker.com/n/projects/2474486)

## Description/Background
The customer has a family and wants to play card games with them, but wants to do it online because of the pandemic. They would like us to build a SAAS based web interface to simulate a deck of cards.

## Requirements
The Customer does not want any type of rules for any particular card game implemented. It should be a back end with simulated deck, piles, and players. It must have a database that persists through different games played. It can be thought of as a inventory-management system with cards. 

## Features
### Cards
- Deck: All cards - 1 deck of standard playing cards, 2 decks Table = {:suites=> :faceCard=> :number=>}
- Piles: Shared discard pile/ draw pile vs Shared draw player discard => stack
- Shuffle: Way to randomize order 
- Player/Hand cards: Players should have certain number of cards from draw pile
- View associated with Hands: can only see your type of card and not others
### Players
- Session: created when logs in/ destroyed when player logs out
- Users table: A way to store player information: {:username :password :numberOfWins}
- Board View: show number of cards each player has 
- Restart Button: Restarts the game.
- Deal: a way for the Dealer to distribute cards
- Action: Draw/Discard - Players can put/ grab from sink piles
- trades: Players can communicate (send invites to players)/ swap cards according to rules
- Rounds/ Turns: The Players can make moves during rounds which end when each player has made an action (Draw/discard) etc.
- Pass: Players can choose to pass their turn (counts as actions)
- Constraints on hand: how many cards the player can have at any given time

[Lo-Fi sketch of board](https://docs.google.com/document/d/1DXeuNGuYacj_cox-YBRZzSBYAvR9dR2CXJxldHJwin8/edit)
## Process
We will be doing Agile practices using pivotal tracker hold user stories and track our progress. The project will consist of 3-2 week sprints with a final presentation during the final exam. 

## Testing Plan

## How we will go forward with the processes