
Design Document for TODesk
Authors:Jonathan Chen, Remi Ngo, Calvin Adrian Ocampo
Date:2/19/24
Status: Proposal

## Concept Summary

TODesk is a comprehensive esports tournament organization tool designed to simplify and enhance the management of competitive gaming events. The platform offers a user-friendly interface for efficient player signups, allowing participants to easily register for upcoming tournaments. This software competes with other tournament tools such as Microsoft's Start.gg and Challonge.com. Organizers benefit from a streamlined tournament creation process, enabling them to set up and customize events with options for defining rules, player seeds, and scores.

First, Tournament Organizers (Hereby refered to as TOs) may create a tournament, specifying what competitive format will be used. This includes double elimination round robin, and swiss pools. Players may login or create accounts, entering their personal information such as their name, gamertag, and recent rankings. After creating their account, they can register for listed tournaments. Optionally, a TO can register players to tournaments manually. Once all players have entered, TOs can seed the bracket, using player data to predict where each player should start in the tournament appropriately for their skill level. During a tournament, TOs can report game scores, advance players through a bracket, or disqualify players until the tournament is completed.


## Audience/Customer
The main demographic for this software is the esports industry. Tournament organizers, players, and competitors can each find utility in TODesk.


## Background

In “Invitationals,” a common esports event in which top players are invited to the tournament, organizers usually already know an entrant’s information in advance. TODesk combines the format calculating power of other tournament software with the freedom of pen-and-paper brackets that many local TOs may already be used to.


## Application Cost and Projected success (optional)

Tournament organizers may use this software for free. However, they may choose to charge players for things such as registration fees, venue fees, and service fees. If a tournament is monetized in this way, we may take a cut to support our development.


## Interface Mockups

![TODesk - Esports Utility - GUI Prototype (1)](https://github.com/caOcampo/CS401-Group-6-Project-2/assets/144382760/4ad1a925-caf7-495c-b213-4262eca67c49)


## Design - Use Case Diagram(s)  


![TODesk - Esports Utility - Design Chart](https://github.com/caOcampo/CS401-Group-6-Project-2/assets/144382760/ced43a08-f23c-4234-8cc9-98006917ee9a)




## Design - Detailed Design

Modules:
* Identification Menu
* Manager Menu
* Player Entry
* View past tournaments
* Tournament initialization
* Live Tournament Management Menu


## Related Work

* [Start.gg](https://www.start.gg/)
* [Challonge.com](https://challonge.com/)


## Frameworks/Services/Cloud/Backends

* Bracket Generation tools
* Scoring and Result Tracking tools
* Event Registration Platforms
* Tournament Management Software


## Testing

Testing will be executed through IntelliJ.



## Schedule

The schedule consists of about 9 weeks of the semester meaning about 1.5 completed modules per week before the project is turned in.


## Dependencies

Dependencies needed for work are some predetermined info, like player data and registration.



# Design Document

[Design Document for TODesk.pdf](https://github.com/caOcampo/CS401-Group-6-Project-2/files/14343498/Design.Document.for.TODesk.pdf)
