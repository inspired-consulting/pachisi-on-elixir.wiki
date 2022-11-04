# Pachisi Game

```mermaid
graph TB;

Game_Board(Game Board)
Gatekeeper(Gatekeeper)
User(User)
Table(Table)
Lobby(Lobby)

Gatekeeper -- registers --> User
Lobby -- hosts --> User
Lobby -- manages --> Table

Table -- has a --> Game_Board

User -- sits at one --> Table
Game_Board -- manages participation of --> User
User -- can watch watches --> Game_Board

```

## User

* The `User` is an actual person.
* The `User` registers at the `Gatekeeper`.
* The `User` asks the `Lobby` to create a `Table`.
* The `User` can only join one `Table` at a time.
* The `User` may watch a `Game Board`.
* The `User` asks the `Game Board` for participation.

## Gatekeeper

* The `Gatekeeper` is like a landing page.
* The `Gatekeeper` registers `User`.
* The `Gatekeeper` sends `User` to the `Lobby`.

## Lobby

* The `Lobby` creates a `Table`.

## Table
* includes instance of Game Board
* has infinite watcher-seats
* has finite player-seats

## Game Board
* consists of UI
* incorporates instance of game

* provides the game.
* has states: waiting for participants, started, ended.
