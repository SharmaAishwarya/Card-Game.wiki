## Pivotal Tracker
This is how we keep track of our user stories.
[Pivotal Tracker](https://www.pivotaltracker.com/n/projects/2474486)

## Description/Background

The customer has a family and wants to play card games with them, but wants to do it online because of the pandemic. They would like us to build a SAAS based web interface to simulate a deck of cards and also simulate a way to exchange cards between the family members. 
This would include simulating draw pile, discard pile, and other relevant features.

The web application will not implement any rules but simply allow the customer with a platform to play and keep in touch with their families.

## Requirements

The Customer does not want any type of rules for any particular card game implemented. The website should have a simulated deck, piles, and players. It will have a database that persists data related to the players. It can be thought of as an inventory-management system with cards where resources can be distributed to all the participants/players.

## Features
Many more features related to the application were added. More like adding more decks to a game, more players could be added, a user/player can log in using Facebook, Twitter, and also using our own signup page.

### Cards
- Deck: Our application will provide a standard deck of 52 cards.1 deck of standard playing cards number 52, 2 decks Table = {:suites=> :faceCard=> :number=>}
- Piles: We will have a shared discard pile and draw pile or shared draw pile or a discard stack.
- Shuffle: Our application will provide a way to randomize the order. 
- Player/Hand cards: Players can have a certain number of cards from the draw pile to play with.
- View associated with Hands: A player can only see their own type of card and not others.

### Players
- Session: A session will be created when the player logs in and destroyed when the player logs out
- Users table: This will be a way to store player information particularly {:username :password :numberOfWins}
- Board View/Page: This will show the number of cards each player has.
- Restart Button: This will provide the functionality to restart the game.
- Deal: This will be a way for the dealer to distribute cards.
- Actions: These actions will help Draw/Discard cards - Players can put/grab from sink piles
- Trades: Players can communicate (send invites to players)/ swap cards according to rules
- Turns: A player can make moves during rounds which end when each player has made an action (Play/Draw/discard) etc.
- Pass: Players can choose to pass their turn (counts as actions)
- Constraints on hand: how many cards the player can have at any given time

[Lo-Fi sketch of board](https://docs.google.com/document/d/1DXeuNGuYacj_cox-YBRZzSBYAvR9dR2CXJxldHJwin8/edit)

## Process
We will be using Agile methodology particularly scrum, using a pivotal tracker to hold user stories and track our progress. We plan on having scrum meetings almost every day where we will answer three crucial questions. 
- What we did?
- What I plan on doing today?
- What issues or problems I faced or what is blocking my progress?


The process consists of 3-2 week sprints with a final presentation during the final exam. 

We plan on having a sprint review and retrospective following with the scrum guidelines to portray our work to the customer and also give feedback within the team for constructive criticism.

The review will be of our minimal viable product at the end of each sprint.

## Testing Plan
To ensure a robust testing method we plan on using the principles of Behaviour and Test-Driven Development. 
Also to ensure that our application is well tested we plan on achieving a code-coverage between 90-100%. To achieve this, we will be using capybara and cucumber for behavior driven development, and rspec for TDD.


## How we will go forward with the processes.

We have mapped user requirements into user-stories and refined these requirements. The present user stories are present in the pivotal tracker whose link is mentioned above in the same document.
Each user story will be picked up by a developer and move through different swimlanes affecting the progress of the story. Some of them are like so:
- Icebox: These are stories that are to be covered until the project deadline.
- Backlog: This contains user stories which are aimed to be completed by the end of the spring or current iteration.
- Done: These are stories that pass all acceptance criteria for our project which would be Capybara tests.
- Closed: The stories will be closed only when the respective module is well tested and has a high code coverage.

The above-mentioned steps will provide us with a good process to go over each sprint for each user story in order to have a good product.

## Frontend
- Frontend is created with HTML and erb files. 
- We currently have a green background as a board.

## Backend
- We used ruby on rails on the backend.
- Used convention over configuration to set up our models, views and controllers.
- Our API can also be used and tested via postman.
## Database
- For the database, we all chose to have four tables as a whole.
- The link below shows how our database structure is.
[Database Link](https://drive.google.com/file/d/1VkKcj6N9_I3YaN2k79t7cVuAOmb2o-PX/view?usp=sharing)
## Deployment

The final product will be deployed to Heroku and the link for the same will be added soon.
[Application Link](https://fall2020-team01-sprint3.herokuapp.com/)

