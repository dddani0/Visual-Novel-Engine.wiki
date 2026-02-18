## introduction
Visual Novel Engine is a simple Game engine with a graphical user interface. The Editor layer is responsible for housing all the game development capabilities. On the other hand, the Game layer is responsible for running the exported projects.
The Game layer can only understand build files.

<img width="453" height="77" alt="kép" src="https://github.com/user-attachments/assets/5dc1d310-c76f-417b-9717-ce5b9a52ac2f" />

Keep in mind, that the build files are NOT encrypted, meaning it can be accessed and manually modified. It's saved in a JSON format. Naturally, one doesn't require to understand the format for game development.

<img width="282" height="157" alt="Build file structure" src="https://github.com/user-attachments/assets/d9c92a50-1239-4c2e-a233-e7507b849377" />

The engine supports:
- Simple Linear and kinetic novel game development,
- Game development without programming
- Transparent game development.

The engine is open source and is available on GitHub.

### Installation
There's no deployment for the project. The main way to run the project is through a supported IDE (like Visual Studio Code).
That being said, the main way to install the project is already established before in the Development documentation. (link here)

### Manual
The manual is responsible for decreasing the errors, that could occur during development.

***

#### Engine
The engine is responsible for creating a new project and opening an editor, opening the editor with an already existing project or running a build file.

<img width="484" height="204" alt="kép" src="https://github.com/user-attachments/assets/23cca571-224c-4688-80fe-56b487e18e53" />

***

#### Game
The layer has a simple navigational system, in a visual novel frame.
Progress the gameplay with the left mouse button and close the software with the escape key.

***

#### Editor
To reduce errors, please consider the following guide lines:
1. When building a project, please don't leave components with default values, like with actions and components.
2. When working with Block oriented objects, always consider creating the Block before the component. This is built in by default in the engine, but incase...
3. It's enabled, but it's not recommended to use whitespace and symbols for naming objects.
4. The first scene is always the primary active scene.
5. I recommend using unique names for naming components.
6. Variables can only be manually deleted.
7. When changing resolution from the default 800 x 800, it can lead to obstruction and bugs.

The editor provides the following tools:
1. SceneBar: The list of scenes, with creating and deleting buttons.
2. Toolbar: 