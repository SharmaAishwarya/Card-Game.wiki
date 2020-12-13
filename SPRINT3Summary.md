# Summary
For this sprint, we plan to focus on:
1. Third-party authentication.
- Focused on enhancing our web application to allow users to login with Facebook and Twitter while also having to log in through our website as an option.
- We used ``` gem omniauth-facebook ``` and ``` gem omniauth-twitter ``` along side ``` gem devise ``` to configure and use these two platforms.
- This story was chased by Aishwarya and Zeeshan. It also incurred a lot of research and pair programming from the team to work on it.
2. Reset the room.
- Although looks like a mini-feature for our application. The reset feature is an enhancement that allows a user to reset a game while playing and after a game is finished.
- It was done by Elias and was completed in the first half of the sprint along with testing.
3. Enhancing UI.
- This was done by Zeeshan and helped push the quality of our application perceived by the end-user.
- He used bootstrap to work along with HTML and CSS.
4. Trade Feature 
- This was implemented by Isha.
- This feature allows a user/player to trade cards amongst themselves so that they can set the rules of the games themselves.
- It was also pair programmed on by Isha and Elias to figure out some complexities within the story.
5. Add Deck
- By realizing that our users might need to add more decks to play with their other teammates we added a facility to add more decks to a game.
- This feature was an enhancement to our application and was worked upon by Elias.
6. Showing player cards and who played them.
- This feature was implemented by Alfredo and he worked all sprint with various new gems like ``` gem gon ``` and ``` gem factory-bot```
- With this story incurring research and time Alfredo came up with new ideas and worked upon it with javascript, Pusher api and rails and integrated everything beautifully.
- He also added a confirm option which makes sure a user notices that 
5. Testing.
- We made a pact to test our application rigorously so as to test all the parts of our application.
## Issues Completed
With the issues listed above most of them were completed before we finished our sprint.

1. Third party auth was completed.
2. Add Decks was completed.
3. Trade feature was completed.
4. Testing was completed
5. Showing player cards and who played them was completed.
6. Reset room feature was completed.
7. We also enhanced the frontend.

## Problems Encountered
- Customer issues: session token too long and did not like the checkboxes
- Cucumber framework is nonfunctional w/ devise
- Rspec testing needed to be given a facelift to work w/ devise 
- Problems were encountered while deploying a third-party application to Heroku due to problems with facebook integrating with our application and being in dev mode.
- We also faced issues with converting each card as a checkbox.
- Image load issue with card issues.
- We faced issues with 
## Actions Taken

- Assigned roles based on customer feedback, features that we had in the backlog
- Developed familiarity with devise testing, and ruby engines that would allow for us to integrate it. 
- Created seperate branch for majority of feature testing
- Conceived and implemented integration testing for Devise
- Changed Rspec tests to implement Devise macros

# Acceptance testing for the features

![](https://raw.githubusercontent.com/UIOWAjohnsonhj/Team1_SELT2020/main/images/Add_Deck_feature.png?token=AQXGL4EZOBJ4SSODKUSDEGS734CIY)
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/Team1_SELT2020/main/images/Reset_feature.png?token=AQXGL4DM3HBDUDMLCCADFSS734CJS)
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/Team1_SELT2020/main/images/Trade_feature.png?token=AQXGL4G4NEDYA3RK2IJNYX2734CL2)
# Code Coverage
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/Team1_SELT2020/main/images/codeCoverage-sp3.png?token=AQXGL4ECWSKODG6Y5VYGALC734C3K)

# MVP
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/Team1_SELT2020/main/images/signup-form.png?token=AQXGL4AXKIA335QHB473UDK734CRS)
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/Team1_SELT2020/main/images/email-confirmation.png?token=AQXGL4DZPQXEGXMF4UL4H7C734CXY)
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/Team1_SELT2020/main/images/email-confirmed.png?token=AQXGL4GGV6MKICZW7EYXMOS734CXI)
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/Team1_SELT2020/main/images/room-index.png?token=AQXGL4APENXFN7EQMVW7OHC734CTW)
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/Team1_SELT2020/main/images/create-room.png?token=AQXGL4GV36AK6JNRHTRGDWS734C2I)
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/Team1_SELT2020/main/images/room-show.png?token=AQXGL4HAL7UI7ZFPD6AREDS734CS6)
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/Team1_SELT2020/main/images/pusher-popup.png?token=AQXGL4HUVY2V4VQGNLJFIRC734CU6)
![](https://raw.githubusercontent.com/UIOWAjohnsonhj/Team1_SELT2020/main/images/trade-feature.png?token=AQXGL4G3QANZPUU3CK5ZNU2734CRC)
# Heroku app
[heroku app](https://fall2020-team01-sprint3.herokuapp.com/)