# Galxy.io Requirements
## Product Summary
Galxy.io is an always online game where users can quickly join a game and compete against each other to become the biggest star.  Players move around in 2 dimensions and are affected by gravity of larger players.

## Core Technologies
* Socket.io for communication
* Express for backend
* Typescript frontend and backend
* Webpack to compile frontend code

## Minimal Viable Product
Our finished product will include at a minimum.  A single game lobby where players can join and play.  Minimum acceptable gameplay includes movement, absorbing smaller players, and being caught in the sphere of influence of larger players
Here is break down of our minimal viable product:

* Client can connect to server
* Playable
  * Player can move in 2 dimensions
    * Player will thrust towards cursor when clicked
    * Limited amount of fuel
  * Bigger players absorb smaller players
  * Smaller players will orbit the nearest largest player (some maths)
  * Orbit for the current player is displayed
* Play with other players (support n numbers)

## Game Flow Requirements
* Enter your name
* Start playing
* Start as a small character that is manuverable and must avoid the big characters
* Become larger by avoiding interstellar dust and smaller characters
* Start having others orbit you, try to get them to crash into you or others
* Become big enough to become a target, avoid comets that split you

## Level Requirements
* One black hole in the center that everything orbits
* Enough characters to always have someone to orbit.

## Theme Requirements
* Art for players
* Background
* Interstellar mass

## Stretch Goals
Here are some features that we would like to add to the product, esp. In a v2 product.
* Support multiple rooms (not minimum viable)
* Leaderboard
* Comets that split big stars
* Plotting full path including intersections for the player
* Quick Tutorial
* NPC Bots
