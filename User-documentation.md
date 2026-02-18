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
1. Scenebar: The list of scenes, with creating and deleting buttons.
2. Toolbar: The list of tools for creating components, like a Button component. Also contains the means to save and build projects, configure the engine and project and lastly to manage variables.
3. Editor space: The created components, are shown in a 2D space, where they can be managed. Move them with the cursor or delete them easily. Every scene has it's own editor space.
4. Timeline: Contains ordered list of actions. In the upper row, IAction and IButtonAction actions are in the same rows. Below that are the ISettingsAction type of actions.
To create actions, use the Action button on the top left side.

<img width="488" height="508" alt="kép" src="https://github.com/user-attachments/assets/7ed31821-c5eb-4a22-8c80-b953eadaed39" />

The Editor can be manually customized with the EditorConfig.Json file.

| Name | Value | Description |
|------|-------|-------------|
| ComponentWidth | 100 | Width of the component. |
| ComponentHeight | 50 | Height of the component. |
| ComponentBorderWidth | 1 | Border thickness of the component. |
| ButtonWidth | 100 | Width of the button. |
| ButtonHeight | 50 | Height of the button. |
| ButtonBorderWidth | 2 | Border thickness of the button. |
| SmallButtonWidth | 20 | Width of the small button. |
| SmallButtonHeight | 20 | Height of the small button. |
| SmallButtonBorderWidth | 2 | Border thickness of the small button. |
| SideButtonWidth | 100 | Width of the side button. |
| SideButtonHeight | 25 | Height of the side button. |
| SideButtonBorderWidth | 2 | Border thickness of the side button. |
| ComponentEnabledCharacterCount | 6 | Maximum number of characters allowed in the component. |
| InspectorWindowWidth | 500 | Width of the Inspector window. |
| InspectorWindowHeight | 700 | Height of the Inspector window. |
| InspectorWindowBorderWidth | 1 | Border thickness of the Inspector window. |
| MiniWindowWidth | 500 | Width of the mini window. |
| MiniWindowHeight | 300 | Height of the mini window. |
| MiniWindowBorderWidth | 1 | Border thickness of the mini window. |
| BaseColor | [239, 150, 81, 255] | Base color. |
| BorderColor | [63, 125, 88, 255] | Border color. |
| TextColor | [239, 239, 239, 255] | Text color. |
| HoverColor | [236, 82, 40, 255] | Mouse hover color. |
| EditorColor | [63, 125, 88, 255] | Editor background color. |
| InspectorButtonBaseColor | [239, 239, 239, 255] | Base color of Inspector buttons. |
| InspectorButtonBorderColor | [63, 125, 88, 255] | Border color of Inspector buttons. |
| InspectorButtonHoverColor | [236, 82, 40, 255] | Hover color of Inspector buttons. |
| CloseButtonBaseColor | [236, 82, 40, 255] | Base color of the close button. |
| CloseButtonBorderColor | [63, 125, 88, 255] | Border color of the close button. |
| CloseButtonHoverColor | [63, 125, 88, 255] | Hover color of the close button. |

***

## Safety and Data Privacy
It's important to note that the software doesn't collect and store any user data. When considering using it, it's not recommended to use any sensitive information, since it could be easily accessed.