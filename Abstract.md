A Visual novel is a form of interactive fiction that, as the name suggests, offers narrative depth comparable to a novel. The narrative of a visual novel is either linear or nonlinear, and much like a "Choose Your Own Adventure" book, the player’s choices shape the outcome of the game. 

I want to design a game engine that allows users to create their own visual novel games exactly as they envision, and then play them - all within the same environment.

The engine features a graphical user interface (GUI) editor that enables users to build a complete game without writing a single line of code

This is not a traditional Game engine, in a sense, that the codebase is mostly programmed in RayLib, an already existing technology. It's  written in C# using Visual Studio Code as the integrated development environment.

The program is structured into three core layers:
* The Editor -- A visual tool for creating games.
* The Game -- An enviroment that plays the user created game.
* The Engine -- Foundational layer that manages communication and data flow between the Editor and The Game layers.

In essence, the Engine acts as a mediator, facilitating the exchange of data so that what is built in the Editor can be seamlessly played in the Game.
