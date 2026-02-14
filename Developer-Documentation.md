## Project overview
Visual novel engine is a software, where the user can create simple visual novel games with graphics and execute them.

In the Engine, the Editor is the layer which can be used to create games. A project's descriptor is the saving file.

The Editor must also be able to save the project file to the filepath. Also, it must be able to open existing project files, import them without any loss, and to also build the project files.

In the building process, the Editor builds an executable file for the Game layer. This implicates the purpose of the Game layer, which is to read and execute build files.

The project is not perfect, during execution bugs can be expected.

## Project overview
<img width="502" height="369" alt="kép" src="https://github.com/user-attachments/assets/c8a91d9b-4187-4efe-a3a7-48913345a564" />

As the diagram suggest, each layer has it's own attributes and components. There are objects, which share layers. A primary example, is objects which inherit the IRenderableObject interface.

### Action

The Game layer is action oriented. Each Action moves the gameplay.

The Action is a class, which execution is called by the Timeline. Sequental execution.
With Timeline dependent Action there is no opportunity for concurrence.

When we state actions, we differentiate Timeline dependent- and Timeline independent (general) actions.

You can pair general- and Timeline dependent actions to Timelines. These actions move the timeline and thus, the gameplay.
All the actions inherit the IAction interface.

On the other hand, Timeline independent action's won't move the timeline. These actions are paired with static objects, which is not the case with Timeline dependent actions. These types of actions are inherited from IAction, ISettingsAction and IButtonAction.

The thought behind this separation, is that general actions supposed to progress the gameplay, while Timeline independent actions move other aspects of the game.

<img width="569" height="332" alt="kép" src="https://github.com/user-attachments/assets/02bd6479-7ef6-42c6-9ab6-d40c1dbe5b59" />

### Commands
A command executes a function when called. They are comparable to Action objects, but their scope are the Editor and Engine layers.

Button objects and other components can execute commands when paired to them.

All commands inherit from the ICommand interface.

### Engine
The Engine class is the bridge between the Game and Editor layer. It mediates data between them.
#### Attributes
| Member | Description | Type |
|--------|-------------|------|
| Editor | Editor object. | Editor |
| Game | Game object. | Game |
| State | The current state of the Engine object. | EngineState |
| Title | The window's title. | String |
| Width | The window's width. | Integer |
| Height | The window's height. | Integer |
| Exit | Exit condition of the program. | Boolean |
| ImportProject | Button object for importing an existing project. | Button |
| NewProject | Button object for creating a new project. | Button |
| ImportBuild | Button object for importing a game build. | Button |
| OpenRepository | Button object for opening the GitHub page. | Button |
| Window | Info window used by the Engine object. If not null, the window is rendered. | Window |

#### Functions
| Method | Description | Type |
|--------|-------------|------|
| Engine() | Parameterless constructor. | Engine |
| Process() | Function that runs the main loop of the program. Runs until the Exit condition becomes false. | void |
| ChangeState() | Function used to change the engine's state. | void |
| ChangeTitle() | Function used to change the window's title. | void |
| CreateEditor() | Return method that creates an Editor object. Parameterized method: project file path, project file title. | Editor |
| CreateEditor() | Return method that loads an existing Editor object. Parameterized method: project file path. | Editor |
| CreateGame() | Return method that loads an existing Game object. Parameterized method: game file path. | Game |