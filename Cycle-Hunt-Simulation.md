# Overview
Simulation of a scavenger hunt with bicycles on a country scale

# Description and Basic Idea
On one of my many cross country cycling trips I got inspired by the idea of a modified scavenger hunt across an entire country using only bicycles. In this game, two teams would start at opposing ends of a country and travel towards each other. The first team called team A has the objective to reach a specific destination on the other side of the country. The second team called team B must chase team A, while it tries to reach its destination. If the destination is reached by team A before it gets caught it wins the game. Team B wins if they catch team A before they arrive at their destination. The code in this repository is supposed to simulate such a Game inside a Browser.  

- At some point it must be added that the GPS-Position is exchanged in regular intervals

# Structure of the Simulation 
The most important elements of the simulation involve information about available streets and bicycle path, possible routes, the terrain hight and available camping spots. All this necessary information is provided by the google maps api. The application code only processes the information according to the game rules. It also manipulates the position of each team according to the time steps of the simulation, because no real gps-Data can be used. 

# Implemented user functionality 

So far only the client and no server is implemented. The functionalities on the client side can be used by opening the player1.html in a browser window, while the other files of this repository are present in the same folder. A view similar to the one presented in the picture below should be visible. 

![Bildschirmfoto 2024-06-02 um 19 14 28](https://github.com/Le-Div/Cycle-Hunt/assets/27776218/de3d1c8f-25ed-47a6-addd-919c64ff5fa0)

The main part of this UI is the map presented by the google maps API. The map contains a bicycle, a red line and a red marker as the three main elements. The bicycle represents a team and the red marker represents the current waypoint to which the team is currently driving. It does so by following the red line, which is computed by google. 

The user can place the red marker on the map with a left mouse click at the desired position. The route between the marker and bicycle is automatically computed and displayed. After activating the "Move Bicycle" option in the control center, the user can place the bicycle with a left mouse click as well. The route is automatically updated again in such a case. 

After a Bicycle and waypoint position is set, the "Drive!" option can be activated by clicking in the empty square next to it. Is the box activated, the bicycle starts moving towards the red marker across the red line. It is moving with the velocity displayed in the control center. In a moving state, the bicycle and marker can still be updated without stopping the movement of the bicycle. 


# Future functionality 

In upcoming updates a server is needed, that can serve the player.html file and handle the game logic via a web socket. The game logic must be implemented as well which means that the server or a game master must be able to place a destination for team A and start the game. The server must also be able to recognize when Team A has reached its destination or team B has caught team A. 

To make the simulation more realistic to a cross country bicycle trip, a day and night cycle can also be implemented. This includes adding camping spots where the teams must arrive at the end of a day. 

Implementing a more appropriate velocity range would also benefit the realism of the simulation. In a more advanced version the velocity can also be influenced by the incline of the terrain, since this would influence the game dramatically. 









