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

***

### Commands
A command executes a function when called. They are comparable to Action objects, but their scope are the Editor and Engine layers.

Button objects and other components can execute commands when paired to them.

All commands inherit from the ICommand interface.

***

### Engine
The Engine class is the bridge between the Game and Editor layer. It mediates data between them.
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
| Method | Description | Type |
|--------|-------------|------|
| Engine() | Parameterless constructor. | Engine |
| Process() | Function that runs the main loop of the program. Runs until the Exit condition becomes false. | void |
| ChangeState() | Function used to change the engine's state. | void |
| ChangeTitle() | Function used to change the window's title. | void |
| CreateEditor() | Return method that creates an Editor object. Parameterized method: project file path, project file title. | Editor |
| CreateEditor() | Return method that loads an existing Editor object. Parameterized method: project file path. | Editor |
| CreateGame() | Return method that loads an existing Game object. Parameterized method: game file path. | Game |

***

### Engine type of Input Field
The Input field can execute ceratin actions with given string values. The Input field also has an optinal Button.
| Member | Description | Type |
|--------|-------------|------|
| XPosition | The Input Field's position on the X axis. | int |
| YPosition | The Input Field's position on the Y axis. | int |
| Width | The Input Field's width. | int |
| Height | The Input Field's height. | int |
| Button | The Button associated with the Input Field. The Button value can be null. | Button |
| Text | The text associated with the Input Field. | string |
| Color | The Input Field's color. | Color |
| TextColor | The color of the Input Field's text. | Color |
| HoverColor | The hover color of the Input Field. | Color |
| Hover | Variable indicating whether the Input Field is being hovered over. | bool |
| Active | Variable indicating whether the Input Field is active. | bool |

| Method | Description | Type |
|--------|-------------|------|
| InputField() | Parameterized constructor: Input Field x position, Input Field y position, Input Field width, Input Field height, Input Field color, Input Field hover color, Button command associated with the Input Field. | Button |
| InputField() | Parameterized constructor: Input Field x position, Input Field y position, Input Field width, Input Field height, Input Field color, Input Field hover color. | Button |
| Render() | Function used to display the Input Field. | void |
| Update() | Function used to update the Input Field. | void |

***

### Window
A simple window defines a structure for showcasing objects (for example: Input Field component).
| Member | Description | Type |
|--------|-------------|------|
| Engine | Engine object. | Engine |
| Type | The Window's type: NewProject, ImportProject, PlayProject. | WindowType |
| XPosition | The Window's position on the X axis. | int |
| YPosition | The Window's position on the Y axis. | int |
| Width | The Window's width. | int |
| Height | The Window's height. | int |
| CloseButton | Button used to close the Window. | Button |
| ProjectPathInputField | Input Field associated with the project's file path. | InputField |

| Method | Description | Type |
|--------|-------------|------|
| Window() | Parameterized constructor: Engine object, Window X position, Window Y position, Window width, Window height, Window type. | Window |
| Show() | Function used to display the Window. | void |

***

### Editor
Editor component defines the Editor layer. Gives it's services a Graphical User Interface.
Editor is customizable with it's configuration file. There's mutual dependence with the Engine and Editor.
| Member | Description | Type |
|--------|-------------|------|
| Engine | Engine object. | Engine |
| FolderPath | The file path of the Project folder. | String |
| EditorConfigPath | The file path of the configuration file associated with the Editor. | String |
| SaveFilePath | The save path of the project file. | String |
| BuildPath | The build file path of the project. | String |
| Game | The Game object. | Game |
| Toolbar | The toolbar available in the Editor menu. | Group |
| ProjectName | The name of the project. | String |
| IDGenerator | Object that creates unique identifiers. | IDGenerator |
| EditorEXIMManager | Object that performs Import and Export tasks. | EditorEXIMManager |
| SceneList | List of available scenes. | List<Scene> |
| ActiveScene | The active Scene object. | Scene |
| SceneBar | MiniWindow object displaying the list of available scenes. | MiniWindow |
| ErrorWindow | ErrorWindow object designated for errors or warnings in the Editor. | ErrorWindow |

| Method | Description | Type |
|--------|-------------|------|
| Editor() | Parameterized constructor: The Engine object, the project's file path. | Editor |
| EditorConfigImport() | Function used to load and read the Editor's configuration file and template file. | void |
| Build() | Function used to build the Editor project file. | void |
| Save() | Function used to save the Editor project file. | void |
| Update() | Function that updates the Editor. This is the main loop for the layer's code. | void |
| ExitWindow() | Function used to exit the Editor. | void |
| MoveCamera() | Function used to move the Editor camera. | void |
| DisableComponents() | Function responsible for disabling all interactive static components. | void |
| EnableComponents() | Function responsible for enabling all interactive static components. | void |
| GenerateID() | Function used to create a unique identifier. | Integer |

***

### Editor type of Button
The button executes commands within the Editor layer. Editor type of button differs from the Game type of Button.
The Button only executes objects which inherit from ICommand.
| Member | Description | Type |
|--------|-------------|------|
| Editor | Editor object. | Editor |
| XPosition | The Button's position on the X axis. | int |
| YPosition | The Button's position on the Y axis. | int |
| Text | The Button's text. | string |
| Width | The Button's width. | int |
| Height | The Button's height. | int |
| BorderWidth | The Button's border width. | int |
| Color | The Button's base color. | Color |
| BorderColor | The Button's border color. | Color |
| HoverColor | The Button's hover color. | Color |
| Active | Variable indicating the Button's visibility. | bool |
| IsLocked | Variable indicating the Button's interactivity. | bool |
| Selected | Variable indicating the Button's selection state. | bool |
| IsExecuted | Variable indicating the Button's execution state. | bool |
| IsHover | Variable indicating the Button's hover state. | bool |
| Command | The command assigned to the Button object. | ICommand |
| Component | The component assigned to the Button object. | IComponent |
| Action | The action assigned to the Button object. | IAction |
| ButtonType | The Button's type: Trigger, Hold, Toggle. | ButtonType |
| Timer | The Timer assigned to the Button object. | Timer |
| PositionType | The Text Box position type assigned to the Button object. | PositionType |
| SceneBackgroundOption | Background option assigned to the Button object. | BackgroundOption |
| VariableType | Variable type assigned to the Button object. | VariableType |

| Method | Description | Type |
|--------|-------------|------|
| Button() | Parameterized constructor: Editor object, Button X position, Y position, Button text, Button width, Button height, Button border thickness, Button color, Button border color, Button hover color, Button command, Button type. | Button |
| Button() | Parameterized constructor: Editor object, Drop Down object, Button text, Button color, Button border color, Button hover color, Component assignable to the Button object. | Button |
| Render() | Function used to display the Button. | void |
| Update() | Function used to update the Button. | void |
| AddCommand() | Sets the command associated with the Button object. Parameterized function: Command object assignable to the Button object. | void |
| Click() | Executes the Button object's command. | void |

***

### Component
Component embbeds other Editor layer objects with itself. Embedded objects are mostly found within the Game layer: IRenderingObject objects.
Component objects can be created (directly or indirectly), be edited, be saved and also be deleted.
Components are movable within the Editor GUI.
There can't be empty components.
| Member | Description | Type |
|--------|-------------|------|
| Editor | Editor object. | Editor |
| ID | Component's unique identifier. | int |
| Name | Component's name. | string |
| XPosition | Component's position on the X axis. | int |
| YPosition | Component's position on the Y axis. | int |
| Width | Component's width. | int |
| Height | Component's height. | int |
| CloseButtonXPosition | X axis offset position that can be specified for the delete Button object assigned to the Component object. | int |
| InspectorButtonXPosition | X axis offset position that can be specified for the modification Button object assigned to the Component object. | int |
| BorderWidth | Component's border width. | int |
| IsObjectStatic | Variable indicating the static state associated with the Component object. | bool |
| IsSelected | Variable indicating the Component object's selection state. | bool |
| IsLocked | Variable indicating the Component's lockability. | bool |
| IsHover | Variable indicating the Component's hover state. | bool |
| IsMoving | Variable indicating the Component's movement state. | bool |
| IsRenaming | Variable indicating the Component's current rename state. | bool |
| CloseButton | Button object associated with the Component object, used for deletion. | Button |
| InspectorButton | Button object associated with the Component object, used for modification. | Button |
| Color | Component's color. | Color |
| BorderColor | Component's border color. | Color |
| SelectedColor | Component's selection color. | Color |
| HoverColor | Color indicating the Component's hover state. | Color |
| MoveTimer | Timer object that dampens the Component's movement. | Timer |
| Group | Instance of a Group that can contain the Component. The Group object value can be null. | Group |
| RenderingObject | Polymorphic *IRenderingObject* object assigned to the Component object. | IRenderingObject |

| Method | Description | Type |
|--------|-------------|------|
| Component() | Parameterized constructor: Unique identifier, Editor object, Group object, Component name, Component X position, Component Y position, Component width, Component height, Component color, Component border thickness, Component border color, Component selection indicator color, Component hover indicator color, IRenderingObject object. | Component |
| Render() | Function responsible for displaying the Component. | void |
| Update() | Function that updates the Component's interactivity. | void |
| Move() | Function that performs the Component's movement. | void |
| IsInGroup() | Method indicating the Component's Group hierarchy. | bool |

***

### Dropdown
Dropdown is selector for objects. A filter can be applied for search criteria.
Dropdown and Dropbox are not the same.
| Member | Description | Type |
|--------|-------------|------|
| Filter | Dropdown filter type. | FilterType |
| Editor | Editor object. | Editor |
| XPosition | Dropdown's position on the X axis. | int |
| YPosition | Dropdown's position on the Y axis. | int |
| Width | Dropdown's width. | int |
| Height | Dropdown's height. | int |
| BorderWidth | Dropdown's border width. | int |
| Text | Dropdown's text. Can be null. | string |
| IsHover | Variable indicating the Dropdown's hover state. | bool |
| IsSelected | Variable indicating the Dropdown's selection state. | bool |
| Button | Button object associated with the Dropdown object. | Button |
| ButtonList | List of Buttons associated with the Dropdown object. | List<Button> |
| FilteredButtonList | Filtered list of Buttons associated with the Dropdown object. | List<Button> |

| Method | Description | Type |
|--------|-------------|------|
| Dropdown() | Parameterized constructor: Editor object, Dropdown X position, Dropdown Y position, Dropdown width, Dropdown height, Dropdown border width, Dropdown filter type. | Dropdown |
| UpdateComponentList() | Function for updating the Dropdown object's dropdown list. | void |
| UpdateComponentPosition() | Function for setting the positions of the Dropdown object's dropdown list options. | void |
| Update() | Function that updates the Dropdown object's interactivity. | void |
| Render() | Function for displaying the Dropdown. | void |

***

### Error Window
Display an error or a warning with a Window object.
| Member | Description | Type |
|--------|-------------|------|
| Editor | Editor object. | Editor |
| Message | Error Window message. | string |
| XPosition | Error Window's position on the X axis. | int |
| YPosition | Error Window's position on the Y axis. | int |
| Width | Error Window's width. | int |
| Height | Error Window's height. | int |
| CancelButton | Error Window's cancel Button object. Can be null. | Button |
| Buttons | Array object of buttons associated with the Error Window object. | Button[] |

| Method | Description | Type |
|--------|-------------|------|
| ErrorWindow() | Parameterized constructor: Editor object, Error Window message, array object of buttons to be associated with the Error Window object, Error Window width, Error Window height. | ErrorWindow |
| UpdateButtonPositions() | Function responsible for the uniform placement of buttons associated with the Error Window object. | void |
| Show() | Function for displaying the Error Window. | void |

***

### Group (Concept)
A Group is a container object, which hold multiple objects to maintain an order.
it would be created when dragging multiple objects on top of each other.
Group is only a concept, not available in the Editor.
| Member | Description | Type |
|--------|-------------|------|
| Editor | Editor object. | Editor |
| XPosition | Group's position on the X axis. | int |
| YPosition | Group's position on the Y axis. | int |
| Width | Group's width. | int |
| Height | Group's height. | int |
| ComponentList | List of Component objects assigned to the Group object. | List<IComponent> |
| BackgroundType | Background type set for the Group object. | GroupType |
| Color | Group's color. | Color |
| BorderColor | Group's border color. | Color |
| HoverColor | Group's hover color. | Color |
| IsActive | Variable indicating the Group's activity. | bool |
| IsSelected | Variable indicating the Group's selection state. | bool |
| IsHover | Variable indicating the Group's hover state. | bool |
| IsStatic | Variable indicating the Group's static state. | bool |
| MaximumHorizontalComponentCount | Number of Component objects allowed per row in the Group. | int |
| ButtonDependency | Group's Button object dependency object. | Button |

| Method | Description | Type |
|--------|-------------|------|
| Group() | Parameterized constructor: Editor object, Group X position, Group Y position, Group width, Group height, Group border thickness, Group color, Group border color, Group hover color, Group type, number of Component objects allowed per row in the Group object, Component objects to be assigned to the Group object. | Group |
| Group() | Parameterized constructor: Editor object, Group X position, Group Y position, Group width, Group height, Group border thickness, Group color, Group border color, Group hover color, Group type, Component objects to be assigned to the Group object. | Group |
| UpdateComponentPosition() | Function for the regular placement of objects assigned to the Group object. | void |
| AddComponent() | Adds a Component object to the Group object. Parameterized function: The Component object to be added. | void |
| AddComponents() | Adds multiple Component objects to the Group object. Parameterized function: Array object of Component objects to be added. | void |
| RemoveComponents() | Removes Component objects from the object. Parameterized function: The Component object(s) to be removed. | void |
| Update() | Function that operates the Group's interactivity. | void |
| Move() | Function that operates the Group's movement. | void |
| Show() | Function for displaying the Group. | void |

***

### ID Generator
