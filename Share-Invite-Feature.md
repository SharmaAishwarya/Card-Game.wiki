# Share/Invite Feature:

## Overview:
Functionality to generate a custom url that a user can share for his friends/family to join the game. An invitation token will be generated that would embed in this url to have a distinct URL for each game.

## Related Work:
A ruby gem called [devise_invitable](https://github.com/scambra/devise_invitable) has a similar functionality implemented that can facilitate in-app invitations via email. Doing so, other users can accept these invitations and generate a password. Moreover this gem also facilitates in creating an active record migration that would generate a database with related invitation parameters. These records include when the invitation token was generated, when it was sent, when it was accepted. It also has some default views that can be generated. Alongwith views it helps in generating controllers and some controller methods. 



