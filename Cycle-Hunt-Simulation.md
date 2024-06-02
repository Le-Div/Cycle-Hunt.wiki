# Overview
Simulation of a scavenger hunt with bicycles on a country scale

# Description and Basic Idea
On one of my many cross country cycling trips I got inspired by the idea of a modified scavenger hunt across an entire country using only bicycles. In this game, two teams would start at opposing ends of a country and travel towards each other. The first team called team A has the objective to reach a specific destination on the other side of the country. The second team called team B must chase team A, while it tries to reach its destination. If the destination is reached by team A before it gets caught it wins the game. Team B wins if they catch team A before they arrive at their destination. The code in this repository is supposed to simulate such a Game inside a Browser.  

- At some point it must be added that the GPS-Position is exchanged in regular intervals

# Structure of the Simulation 
The most important elements of the simulation involve information about available streets and bicycle path, possible routes, the terrain hight and available camping spots. All this necessary information is provided by the google maps api. The application code only processes the information according to the game rules. It also manipulates the position of each team according to the time steps of the simulation, because no real gps-Data can be used. 

# Implemented user functionality 

![Bildschirmfoto 2024-06-02 um 19 14 28](https://github.com/Le-Div/Cycle-Hunt/assets/27776218/de3d1c8f-25ed-47a6-addd-919c64ff5fa0)








