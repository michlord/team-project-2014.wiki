![Diagram](http://i.imgur.com/iP7ikuM.png)

The above diagram shows the logical breakdown of the game structure. The game is divided into four main layers (Game, Engine App, Engine Systems, Base) where layers on top can use functionality provided by layers below them. The Game layer doesn’t have a very well defined structure because it is up to the user how it is going to be realized. The only requirement is to create an Engine App instance and supply scenes to it.

Other sections explain how various mechanisms of this engine work and how they are supposed to be used.
