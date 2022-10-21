# Pachisi Game

```mermaid
graph TD;

Game_Board(Game Board)

Gatekeeper -- registers --> User;
Lobby -- hosts --> User
Lobby -- manages --> Table

Table -- has a --> Game_Board

User -- sits at one --> Table;
Game_Board -- manages participation of --> User
User -- can watch watches --> Game_Board;

```

## User

* The `User` is an actual person.
* The `User` registers at the `Gatekeeper`.
* The `User` asks the `Lobby` to create a `Table`.

## Gatekeeper
* 

## Lobby

* The `Lobby` creates a `Table`.

## Table

## Game Board (UI and logics)