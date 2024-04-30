
![TODesk Logo](https://github.com/caOcampo/TODesk-Tournament-Organizer-App/assets/144382760/8c23b95d-0f73-4c91-b81c-80a23e0aeecd)


***


# Welcome to the TODesk-Tournament-Organizer-App wiki!


## Design Document for TODesk
#### Authors: Jonathan Chen, Remi Ngo, Calvin Adrian Ocampo


## Concept Summary

TODesk is a comprehensive esports tournament organization tool designed to simplify and enhance the management of competitive gaming events. The platform offers a user-friendly interface for efficient tournament configuration and player entry while also enabling convenient sharing. This software competes with other tournament tools such as Microsoft's Start.gg and Challonge.com. Organizers benefit from a streamlined tournament creation process, enabling them to set up and customize events with options for defining rules, player seeds, and scores.

First, Tournament Organizers (Hereby referred to as TOs) may create a tournament, specifying what competitive format will be used. Currently, we have the tournament format of Swiss Pools, in which after the first round, players play against other players who have the same score as them until the best player is identified. A TO can register players to tournaments manually, entering their personal information such as their name, Gamertag, and recent rankings. These players may be added to active tournaments, and players may also register themselves to tournaments. TOs can seed the bracket, using player data to predict where each player should start in the tournament appropriately for their skill level. During a tournament, TOs can report game scores, advance players through a bracket, or disqualify players until the tournament is completed. Optionally, collaborators can configure the tournament and add players using an access code.


## Audience/Customer
The main demographic for this software is the esports industry. Tournament organizers, players, and competitors can each find utility in TODesk.



## Background
In “Invitationals,” a common esports event in which top players are invited to the tournament, organizers usually already know an entrant’s information in advance, and can make decisions on behalf of the player when registering them. TODesk combines the format calculating power of other tournament software with the freedom of pen-and-paper brackets that many local TOs may already be used to.


## Application Cost and Projected Success
Our main expense as a service would be using Google Firestore as a database to store player information and tournament archives. Tournament organizers may use this software for free. However, they may choose to charge players for things such as registration fees, venue fees, and service fees. If a tournament is monetized in this way, we may take a cut to support our development.

## Interface Mockups
[TODesk - Esports Utility - GUI Prototype.pdf](https://github.com/caOcampo/TODesk-Tournament-Organizer-App/files/15136918/TODesk.-.Esports.Utility.-.GUI.Prototype.pdf)



## Design - Use Case Diagram(s)  

![image1](https://github.com/caOcampo/CS401-Group-6-Project-2/assets/93887942/75c35cec-2ec8-487f-93cc-f80e7bce774f)



## Design - Detailed Design
Modules:
Start Menu
Manager Menu
Player Entry
Tournament Entry
View past tournaments through code Menu
Access Menu
Tournament initialization
Live Tournament Management Menu
“Home” button alert




## Related Work:
[Start.gg](http://start.gg/)
[Challonge.com](https://challonge.com/)
https://github.com/topics/tournament-bracket 


## Frameworks/Services/Cloud/Backends:

Bracket Generation tools
Scoring and Result Tracking tools
Event Registration Platforms
Tournament Management Software
Google Firebase
Android Studio


## Testing:

 Testing will be executed through IntelliJ.
Travis Ci (TBD)
	

## Schedule:

The schedule consists of about 9 weeks of the semester meaning about 1.5 completed modules per week before the project is turned in.


## Dependencies:

Dependencies needed for work are some predetermined  information such as tournament formatting and configuration for initialization. However, player data and entries can be modified or added post-configuration.