# Objective:
- implement a room system that allows for people to play punto together.
- should be quick and easy
- ability to create a room or join a room
- should be able to re-join the room if you get accidentally disconnected
- rooms should be identified by a unique 4 digit code

# Implementation

Room Object will have: 
- an ID
- a list of players joined (maximum 4) **
- list of the events that have already happened in the room

\*\* It might be a nice idea to have a spectator type player


The room object should decay after 20 minutes.


## Room Creation

Request is made to the server. Make a new room object and add it to the server. Send the user back that room and the user will be redirected to the appropriate url and will then start the join sequence. 

## Room Join

Request is made to the server with a room id. If it exists then the user will be added to that room. The client will make a request to that room based on room params






