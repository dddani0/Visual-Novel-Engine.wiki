## Project overview
Visual novel engine is a software, where the user can create simple visual novel games with graphics and execute them.

In the Engine, the Editor is the layer which can be used to create games. A project's descriptor is the saving file.

The Editor must also be able to save the project file to the filepath. Also, it must be able to open existing project files, import them without any loss, and to also build the project files.

In the building process, the Editor builds an executable file for the Game layer. This implicates the purpose of the Game layer, which is to read and execute build files.

The project is not perfect, during execution bugs can be expected.

## Architecture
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
Class that generates a unique integer value for objects. The largest value is 2^31.
| Member | Description | Type |
|--------|-------------|------|
| ID | Identifier. | int |

| Method | Description | Type |
|--------|-------------|------|
| IDGenerator() | Parameterized constructor: The starting index number. | IDGenerator |
| GenerateID() | Method for creating a new identifier. | int |

***

### Inspector Window
Class to modify Editor and IAction objects in a window.
When closing the window, it saves the modified objects.

| Member | Description | Type |
|--------|-------------|------|
| Editor | Editor object. | Editor |
| XPosition | Inspector Window's position on the X axis. | int |
| YPosition | Inspector Window's position on the Y axis. | int |
| Width | Inspector Window's width. | int |
| Height | Inspector Window's height. | int |
| BorderWidth | Inspector Window's border thickness. | int |
| EnabledRowComponentCount | Number of objects allowed per row in the Inspector Window. | int |
| Color | Inspector Window's color. | Color |
| BorderColor | Inspector Window's border color. | Color |
| Active | Variable indicating the Inspector Window's activity. | bool |
| ActiveComponent | Object associated with the Inspector Window object. Can be null. | Component |
| ActiveAction | Action assigned to the Inspector Window object. Can be null. | IAction |
| CloseButton | Close Button object assigned to the Inspector Window object. | Button |
| DeleteButton | Button object associated with the Inspector Window object for deleting a component or event. Can be null. | Button |
| ComponentList | List of Component objects assigned to the Inspector Window object. | List<IComponent> |
| Scrollbar | Scrollbar object associated with the Inspector Window object. | Scrollbar |

| Method | Description | Type |
|--------|-------------|------|
| InspectorWindow() | Parameterized constructor: Editor object, Inspector Window X position, Inspector Window Y position, number of objects allowed per horizontal row. | InspectorWindow |
| SetActiveComponent() | Attaches an object to the Inspector Window object. Parameterized function: The object to be assigned to the Inspector Window object. | void |
| SetActiveComponent() | Attaches an Action object to the Inspector Window object. Parameterized function: The object to be assigned to the Inspector Window object. | void |
| DropActiveComponent() | Function for deleting the active object. | void |
| UpdateComponentPosition() | Function for arranging the elements of the Component object list assigned to the Inspector Window object. Parameterized function: number of objects allowed per row. | void |
| Show() | Function for displaying the Inspector Window. | void |

***

### Label
Object for displaying string data. Commonly used in Component and Inspector Window objects.
| Member | Description | Type |
|--------|-------------|------|
| XPosition | Label's position on the X axis. | int |
| YPosition | Label's position on the Y axis. | int |
| Text | Label's text content. | string |
| Width | Label's width. | int |
| Height | Label's height. | int |
| Active | Variable indicating the Label's activity. | bool |

| Method | Description | Type |
|--------|-------------|------|
| Label() | Parameterized constructor: Label X position, Label Y position, Label text. | Label |
| Render() | Function for displaying the Label. | void |
| Update() | Function that updates the Label. | void |

***

### Mini Window
A small window, which can be displayed in the Editor. Like other IWindow type of objects, it can be opened with objects paired to it.
| Member | Description | Type |
|--------|-------------|------|
| XPosition | Mini Window's position on the X axis. | int |
| YPosition | Mini Window's position on the Y axis. | int |
| Width | Mini Window's width. | int |
| Height | Mini Window's height. | int |
| BorderWidth | Mini Window's border thickness. | int |
| Color | Mini Window's color. | Color |
| BorderColor | Mini Window's border color. | Color |
| IsHover | Variable indicating the Mini Window's hover state. | bool |
| HasVariableComponent | Variable indicating the Mini Window object's association with a Variable object. | bool |
| HasSceneComponent | Variable indicating the Mini Window object's association with a Scene object. | bool |
| VariableComponentList | List of components related to Variable objects assigned to the Mini Window object. Can be null. | List<IComponent> |
| ButtonComponentList | List of buttons belonging to the Mini Window object. | List<Button> |
| ComponentList | List of Component objects assigned to the Mini Window object. Can be null. | List<IComponent> |
| Scrollbar | Scrollbar object associated with the Mini Window object. | Scrollbar |
| CloseButton | Close Button component assigned to the Mini Window object. Can be null. | Button |

| Method | Description | Type |
|--------|-------------|------|
| MiniWindow() | Parameterized constructor: Editor object, Close Button object to be assigned to the Mini Window object, variable evaluating the connection with Variable objects for the Mini Window object, variable indicating association with a Scene object for the Mini Window object, Mini Window X position, Mini Window Y position, Mini Window width, Mini Window height, Mini Window border width, Mini Window color, Mini Window border color, Mini Window type, array object of Button objects belonging to the Mini Window object. | MiniWindow |
| MiniWindow() | Parameterized constructor: Editor object, Close Button object to be assigned to the Mini Window object, variable indicating association with a Scene object for the Mini Window object, Mini Window X position, Mini Window Y position, Mini Window width, Mini Window height, Mini Window border width, Mini Window color, Mini Window border color, Mini Window type, Component objects belonging to the Mini Window object. | MiniWindow |
| FetchActiveSceneAttributes() | Function for retrieving data related to the active Scene object. | void |
| FetchVariables() | Function for loading Variable objects. | void |
| UpdateComponentPosition() | Function for updating the position of objects bound to the Mini Window object. | void |
| Show() | Function for displaying the Mini Window. | void |

***

### Editor type of Scene
A Scene object is a bundle of Components in a context. In project there can be multiple or single instance of scene. Only one scene can be active at a time.
Editor type of Scene differs from Game type of scene.
| Member | Description | Type |
|--------|-------------|------|
| Editor | Editor object. | Editor |
| ID | Scene's unique identifier. | int |
| Name | Scene's name. | string |
| IsActive | Variable indicating the Scene's interactivity. | bool |
| Timeline | Timeline object bound to the Scene object. | Timeline |
| ComponentList | List of Component objects in the Scene object. | List<IDynamicComponent> |
| ComponentGroupList | List of Group objects in the Scene object. | List<Group> |
| InspectorWindow | Inspector Window bound to the Scene object. Can be null. | InspectorWindow |
| BackgroundOption | The Scene's background type. | BackgroundOption |
| BackgroundColor | The Scene's background color. Can be null. | Color |
| BackgroundImage | The texture of the image set as the Scene's background. Can be null. | Texture2D |
| BackgroundGradientColor | Array of color gradients set for the Scene's background. | Color[] |

| Method | Description | Type |
|--------|-------------|------|
| Scene() | Parameterized constructor: Editor object, Scene object name, list of Component objects belonging to the Scene object, array of Group objects belonging to the Scene object. | Scene |
| Update() | Function that updates the Scene object. | void |
| Show() | Function that displays the Scene object. | void |

***

### Scrollbar
Scrollbar is a navigational object. With it's paired directional button, it can navigate objects in vertical or horizontal sense.
| Member | Description | Type |
|--------|-------------|------|
| Editor | Editor object. | Editor |
| Type | Scrollbar type. | ScrollbarType |
| XPosition | Scrollbar's position on the X axis. | int |
| YPosition | Scrollbar's position on the Y axis. | int |
| Width | Scrollbar's width. | int |
| Height | Scrollbar's height. | int |
| BorderWidth | Scrollbar's border thickness. | int |
| IsStatic | Variable indicating the Scrollbar's static state. | bool |
| Color | Scrollbar's color. | Color |
| BorderColor | Scrollbar's border color. | Color |
| ScrollColor | Scrollbar's scroll color. | Color |
| ScrollHoverColor | Scrollbar's hover color. | Color |
| ScrollBorderColor | Scrollbar's scroll border color. | Color |
| Components | List of Component objects assigned to the Scrollbar object. | List<IComponent> |
| NextButton | Scrollbar's positive direction Button object. | Button |
| PreviousButton | Scrollbar's negative direction Button object. | Button |

| Method | Description | Type |
|--------|-------------|------|
| Scrollbar() | Parameterized constructor: Editor object, Scrollbar X position, Scrollbar Y position, Scrollbar height, Scrollbar width, Scrollbar type, variable indicating Scrollbar static state, objects to be bound to the Scrollbar object. | void |
| Render() | Function that displays the Scrollbar object. | void |
| Update() | Scrollbar update function. | void |
| ScrollForward() | Function that moves objects assigned to the Scrollbar object in a positive direction. | void |
| ScrollBackwards() | Function that moves objects assigned to the Scrollbar object in a negative direction. | void |
| AddComponent() | Parameterized function: Component object to append to the Scrollbar object. | void |
| AddComponent() | Function to insert an object into the Scrollbar object's list based on a given index. Parameterized function: Component object to insert into the Scrollbar object, insertion index value. | void |
| AddComponents() | Function for adding multiple objects to the Scrollbar object at once. Parameterized function: Objects to be added to the Scrollbar. | void |
| DropComponents() | Function used to remove objects associated with the Scrollbar object. | void |

***

### Engine type of Text Field
A simple input field, which string data can be associated with. There's no button object paired to it.
| Member | Description | Type |
|--------|-------------|------|
| Editor | Editor object. | Editor |
| XPosition | Text Field's position on the X axis. | int |
| YPosition | Text Field's position on the Y axis. | int |
| Width | Text Field's width. | int |
| Height | Text Field's height. | int |
| BorderWidth | Text Field's border thickness. | int |
| Text | Text Field's text. Can be null. | string |
| Editing | Variable indicating the Text Field object's waiting state for data input. | bool |
| IsHover | Variable indicating the Text Field object's hover state. | bool |
| IsStatic | Variable indicating the Text Field's static state. | bool |
| Font | Typography bound to the Text Field object. | Font |
| Color | Text Field's color. | Color |
| BorderColor | Text Field's border color. | Color |

| Method | Description | Type |
|--------|-------------|------|
| TextField() | Parameterized constructor: Editor object, Text Field X position, Text Field Y position, Text Field width, Text Field height, typography to be assigned to the Text Field object, variable indicating Text Field static state. | void |
| Render() | Function that displays the Text Field object. | void |
| Update() | Function that updates the Text Field object. | void |

***

### Editor type of Timeline
Timeline is a collection of IAction objects, which it displays and provides the means to create, edit and delete them.
Editor type of Timeline and Game type of timeline differs.
| Member | Description | Type |
|--------|-------------|------|
| Editor | Editor object. | Editor |
| XPosition | Timeline's position on the X axis. | int |
| YPosition | Timeline's position on the Y axis. | int |
| Width | Timeline's width. | int |
| Height | Timeline's height. | int |
| BorderWidth | Timeline's border thickness. | int |
| Actions | List of IAction objects belonging to the Timeline object. | List<IAction> |
| ComponentActions | List of IAction objects assigned to other objects belonging to the Timeline object. | List<IAction> |
| TimelineIndependentActions | List of ISettingsAction objects assigned to the Timeline object. | List<ISettingsEvent> |
| ActionButtons | List of Button objects created from the list of IAction objects belonging to the Timeline object. | List<Button> |
| TimedependentActionButtons | List of objects created from ISettingsAction objects. | List<Button> |
| AddGeneralAction | Button object that creates an IAction object assigned to the Timeline object. | Button |
| RemoveActionsButton | Button object for deleting IAction objects assigned to the Timeline object. | Button |
| Scrollbar | Scrollbar object bound to the Timeline object. | Scrollbar |
| TimelinedependentScrollbar | Scrollbar object bound to the Timeline object, associated with ISettingsAction objects. | Scrollbar |

| Method | Description | Type |
|--------|-------------|------|
| Timeline() | Parameterized constructor: Editor object, Timeline X position, Timeline Y position. | Timeline |
| Show() | Function that displays the Timeline object. | void |
| AddAction() | Function for adding an IAction object to the Timeline object. Parameterized function: IAction object to be assigned to the Timeline object. | void |
| AddComponentAction() | Assigns an IAction object originating from another object to the Timeline. Parameterized function: IAction object to be added. | void |
| AddTimelineIndependentAction() | Function for adding an ISettingsAction object to the Timeline object. Parameterized function: ISettingsAction object. | void |

***

### Toggle Button
A toggle button, which can stimulate bool type of variables.
| Member | Description | Type |
|--------|-------------|------|
| Editor | Editor object. | Editor |
| XPosition | Toggle Button's position on the X axis. | int |
| YPosition | Toggle Button's position on the Y axis. | int |
| Size | Toggle Button's size. | int |
| BorderWidth | Toggle Button's border thickness. | int |
| Text | Text associated with the Toggle Button object. Can be null. | string |
| IsHover | Variable indicating the Toggle Button's hover state. | bool |
| IsToggled | Variable indicating the Toggle Button's toggled state. | bool |
| Color | Toggle Button's color. | Color |
| BorderColor | Toggle Button's border color. | Color |
| HoverColor | Toggle Button's hover color. | Color |

| Method | Description | Type |
|--------|-------------|------|
| ToggleButton() | Parameterized constructor: Editor object, Toggle Button X position, Toggle Button Y position, Toggle Button size, Toggle Button border thickness, Toggle Button text, variable indicating the Toggle Button's toggle state. | ToggleButton |
| Update() | Toggle Button update function. | void |
| Render() | Toggle Button display function. | void |

***

### Game
The Game class represents the Game layer. It provides the means to immitate build files.
There's mutual dependence between Game and Engine layers.
| Member | Description | Type |
|--------|-------------|------|
| Engine | Engine object. | Engine |
| GameEXIMManager | Object that handles export and import tasks related to Game objects. | GameEXIMManager |
| GameBuildPath | File path of the built file assigned to the Game object. | string |
| Scenes | List of Scene objects assigned to the Game object. | List<Scene> |
| Variables | List of Variable objects assigned to the Game object. | List<Variable> |
| ActiveScene | Game's active scene. | Scene |

| Method | Description | Type |
|--------|-------------|------|
| Game() | Parameterized constructor: File path of the built project. | Game |
| SetupGameSettings() | Function for loading settings assigned to the Game object. | void |
| SetupGameWindow() | Function for setting up the display of the Game object. | void |
| SetupVariables() | Function for setting up variables assigned to the Game object. | void |
| SetupScenes() | Function for setting up Scene objects assigned to the Game object. | void |
| Update() | Function containing the main loop of the Game object. | void |

***

### Block
Block provides a frame for Objects. A primer example is a Sprite.
| Member | Description | Type |
|--------|-------------|------|
| ID | Unique identifier. | int |
| XPosition | Block's position on the X axis. | int |
| YPosition | Block's position on the Y axis. | int |
| Component | IRenderableObject object associated with the Block object. | IRenderingObject |

| Method | Description | Type |
|--------|-------------|------|
| Block() | Parameterized constructor: Block X position, Block Y position, object to render for the Block object, unique identifier of the Block object. | Block |
| SetComponent() | Function for displaying an object for the Block object. Parameterized function: IRenderingObject object to render for the Block object. | void |
| Render() | Function for displaying the Block. | void |
| Enable() | Method indicating the Block's activation. | bool |

***

### Game type of Button
A Button object executes IButtonAction type of actions.
A Button can have several types: Default and Static. In the latter, the object can only execute ISettingsAction type of actions.
Game type of Button is not the same as the Editor counterpart.
| Member | Description | Type |
|--------|-------------|------|
| XPosition | Button's position on the X axis. | int |
| YPosition | Button's position on the Y axis. | int |
| Width | Button's width. | int |
| Height | Button's height. | int |
| Text | Button's text. | string |
| isHover | Binary value indicating the Button's hover state. | bool |
| isPressed | Binary value indicating the Button's pressed state. | bool |
| BorderWidth | Button's border thickness. | int |
| TextColor | Color of the Button's text. | Color |
| Color | Button's color. | Color |
| HoverColor | Button's hover color. | Color |
| BorderColor | Button's border color. | Color |
| Action | IAction object assigned to the Button object. | IAction |
| ParentBlock | Block object assigned to the Button object. | Block |
| CharacterWidth | Character width defined for the Button object. | int |
| CharacterHeight | Character height defined for the Button object. | int |
| TextWidth | Length of the Button's text. | int |
| Font | Typography assigned to the Button object. | Font |
| Game | Game object. | Game |

| Method | Description | Type |
|--------|-------------|------|
| Button() | Parameterized constructor: Game object, Block object to be assigned to the Button object, Button X position, Button Y position, Button width, Button height, Button text, Button color, Button border color, Button hover color, IAction object to be assigned to the Button object. | Button |
| Button() | Parameterized constructor: Game object, parent menu, Button X position, Button Y position, Button width, Button height, Button object text, Button object color, Button border color, Button hover color, ISettingsAction object to be assigned to the Button object. | Button |
| ButtonPress() | Function for executing the action assigned to the Button object. | void |
| Render() | Function for displaying the Button object. | void |
| Enabled() | Method indicating the Button object's enabled state. | bool |

***

### Dropbox
Dropbox is a dropdown with a list of static Button objects.
| Member | Description | Type |
|--------|-------------|------|
| XPosition | Dropbox's position on the X axis. | int |
| YPosition | Dropbox's position on the Y axis. | int |
| Width | Dropbox's width. | int |
| Height | Dropbox's height. | int |
| Text | Dropbox's text. | string |
| IsSelected | Variable indicating the Dropbox's selection state. | bool |
| IsVisible | Variable indicating the Dropbox's visibility. | bool |
| IsLocked | Variable indicating the Dropbox's locked state. | bool |
| Options | List containing Button objects assigned to the Dropbox object. | List<Button> |
| SelectedOption | The selected Button object of the Dropbox object. | Button |
| Color | Dropbox's color. | Color |
| BorderColor | Dropbox's border color. | Color |
| HoverColor | Dropbox's hover color. | Color |

| Method | Description | Type |
|--------|-------------|------|
| DropBox() | Parameterized constructor: Block object to be assigned to the Dropbox, Dropbox X position, Dropbox Y position, Dropbox width, Dropbox height, option objects to be assigned to the Dropbox object, Dropbox color, Dropbox border color, Dropbox hover color. | DropBox |
| Enabled() | Method indicating the Dropbox's availability. | bool |
| AddOption() | Function responsible for adding an option object to the Dropbox object. Parameterized function: Button object to be added. | void |
| AddOptions() | Parameterized function: Button objects to be added to the Dropbox object. | void |
| UpdateDropBox() | Updates the Dropbox's interactivity. | void |
| Render() | Displays the Dropbox component. | void |
| GetDropBoxOption() | Method that creates a compatible Button object for the Dropbox object. Parameterized method: Game object, Block object to be assigned to the Dropbox object, typography associated with the Dropbox object, Dropbox X position, Dropbox Y position, Button border thickness, Button width, Button height, Button text, ISettingsAction action to be assigned to the Button object, Button text color, Button color, Button border color, color indicating the Button's hover state. | Button |

***

### Game type of Input Field
The Input Field with a Button provides the means to execute actions with regards to string data.
The Game type of Input Field is different from Editor type of Input Field.
| Member | Description | Type |
|--------|-------------|------|
| XPosition | Input Field's position on the X axis. | int |
| YPosition | Input Field's position on the Y axis. | int |
| ButtonYOffset | Y-axis offset of the Button associated with the Input Field object. | int |
| Width | Input Field's width. | int |
| Height | Input Field's height. | int |
| Text | Text of the Button object associated with the Input Field object. | string |
| Placeholder | Temporary text of the Input Field. | string |
| IsVisible | Variable indicating the Input Field's visibility. | bool |
| IsHover | Variable indicating the Input Field's hover state. | bool |
| IsSelected | Variable indicating the Input Field's selection state. | bool |
| IsLocked | Variable indicating the Input Field's locked state. | bool |
| Button | Button associated with the Input Field object. | Button |
| BorderWidth | Input Field's border width. | int |
| Color | Input Field's color. | Color |
| BorderColor | Input Field's border color. | Color |
| HoverColor | Input Field's hover color. | Color |
| SelectedColor | Color indicating the Input Field's selection state. | Color |

| Method | Description | Type |
|--------|-------------|------|
| InputField() | Parameterized constructor: Game object, Block object to be assigned to the Input Field object, Input Field X position, Input Field Y position, Y-axis offset value for the Button belonging to the Input Field object, Input Field width, Input Field height, Input Field text, Button text belonging to the Input Field object, Input Field color, Input Field border color, Input Field hover color, color indicating Input Field selection state, Button event assigned to the Input Field object. | InputField |
| InputField() | Parameterized constructor: Game object, Block object to be assigned to the Input Field object, Input Field X position, Input Field Y position, Y-axis offset value for the Button belonging to the Input Field object, Input Field width, Input Field height, Input Field text, Button text belonging to the Input Field object, Input Field color, Input Field border color, color indicating Input Field hover state, color indicating Input Field selection state, ISettingsAction object intended for the Button object assigned to the Input Field. | InputField |
| Enabled() | Method indicating the Input Field's visibility. | bool |
| UpdateInputField() | Function for updating the Input Field. | void |
| Render() | Displays the Input Field object. | void |

***

### Menu
Menu contains a list of Blocks. It can be a static Menu, which only holds static blocks, and default menu.
| Member | Description | Type |
|--------|-------------|------|
| ID | Menu identifier. | int |
| XPosition | Menu's position on the X axis. | int |
| YPosition | Menu's position on the Y axis. | int |
| Width | Menu's width. | int |
| Height | Menu's height. | int |
| IsFullScreen | Variable indicating the Menu's fullscreen setting. | bool |
| BlockList | List containing Block objects assigned to the Menu object. | List<Block> |
| Color | Menu's color. | Color |
| BorderColor | Menu's border color. | Color |
| IsVisible | Variable indicating the Menu's visibility. | bool |
| Game | Game object. | Game |

| Method | Description | Type |
|--------|-------------|------|
| Menu() | Parameterized constructor: Game object, Menu identifier, Menu X position, Menu Y position, Menu width, Menu height, variable indicating Menu fullscreen state, List of Blocks to be assigned to the Menu object, Menu color, Menu border color. | Menu |
| Render() | Function for displaying the Menu. | void |
| Enabled() | Method indicating the Menu's visibility. | bool |

***

### Game type of Scene
A Scene is a collection of objects and data, that the Game layer displays. It orders context and relations to objects.
The Game layer can have multiple scenes, but only one can be active at a time.
| Member | Description | Type |
|--------|-------------|------|
| ID | Scene identifier. | int |
| Name | Scene name. | string |
| Timeline | Timeline object belonging to the Scene object. | Timeline |
| Background | Scene background setting. | BackgroundOption |
| solidColor | Scene background color. | Color |
| imageTexture | Texture object for the Scene's image background setting. | Texture2D |
| gradientColor | Array object of color gradients for the Scene. | Color[] |
| Game | Game object. | Game |

| Method | Description | Type |
|--------|-------------|------|
| Scene() | Parameterized constructor: Scene name, Game object. | Scene |
| AddActionsToTimeline() | Function for adding multiple actions to the Timeline object. | void |
| AddActionToTimeline() | Function for adding a single action to the Timeline object. | void |

***

### Slider
Slider class can adjust a set value. A custom value can be paired to the object, where the value is 1 divided by x.
| Member | Description | Type |
|--------|-------------|------|
| Block | Block object assigned to the Slider object. | Block |
| XPosition | Slider's position on the X axis. | int |
| YPosition | Slider's position on the Y axis. | int |
| Width | Slider's width. | int |
| Height | Slider's height. | int |
| BorderWidth | Slider's border thickness. | int |
| SliderDragRadius | Radius of the Slider's handle/grip part. | int |
| IsVisible | Variable indicating the Slider's visibility. | bool |
| IsLocked | Variable indicating the Slider's locked state. | bool |
| UnitValue | Slider's unit value. | float |
| Value | Maximum value assigned to the Slider object. | float |
| DragColor | Color of the Slider's handle/grip. | Color |
| Color | Slider's color. | Color |
| BorderColor | Slider's border color. | Color |
| Action | IAction object assigned to the Slider object. | IAction |

| Method | Description | Type |
|--------|-------------|------|
| Slider() | Parameterized constructor: Block object to be assigned to the Slider object, Slider X position, Slider Y position, Slider width, Slider height, Slider border thickness, Slider handle/grip radius, Slider handle/grip color, Slider color, Slider border color, IAction object assigned to the Slider. | Slider |
| Enabled() | Method indicating the Slider's enabled state. | bool |
| Update() | Function that updates the Slider object. | void |
| Render() | Function that displays the Slider object. | void |
| GetUnitValue() | Method that returns the Slider's unit value. | float |
| GetSliderValue() | Method that returns the Slider's value. | float |

***

### Sprite
Sprite class is a graphic object. Static type of Sprites require pairing to blocks.
| Member | Description | Type |
|--------|-------------|------|
| Name | Sprite file name and extension. | string |
| Path | Sprite file path. | string |
| GameCompatiblePath | File path compatible with the Game layer. | string |
| ImageTexture | Sprite's image texture object. | Texture2D |
| Color | Sprite's color. | Color |
| Enabled | Variable indicating the Sprite's enabled state. | bool |
| X | Sprite's position on the X axis. | int |
| Y | Sprite's position on the Y axis. | int |
| Block | Block object assigned to the Sprite object. | Block |

| Method | Description | Type |
|--------|-------------|------|
| Sprite() | Parameterized constructor: File path of the Sprite's graphic. | Sprite |
| Sprite() | Parameterized constructor: File path of the Sprite's graphic, Block object, Sprite position on the X axis, Sprite position on the Y axis. | Sprite |
| ChangeTint() | Function for setting the Sprite's tint color. Parameterized function: Color object. | void |
| ChangeTexture() | Function for changing the Sprite's texture object. Parameterized function: Texture object. | void |
| AlignItems() | Function for uniformly positioning Sprite objects. Parameterized function: number of enabled Sprite objects, Sprite object index number. | void |
| Render() | Displays the Sprite object. | void |
| IRenderingObjectEnabled() | Method indicating the Sprite's enabled state. | bool |

***

### Text Box
Text Box renders an array of string data in sequence. Text Box cannot be paired to a Block object. Can be called via "CreateTExtBoxAction" action.
Text Box allows customization of text like with the Word wrap attribute.
| Member | Description | Type |
|--------|-------------|------|
| TextBoxPositionType | Position type that can be set for the Text Box object. | PositionType |
| HorizontalTextMargin | Horizontal margin size of the Text Box text. | int |
| VerticalTextMargin | Vertical margin size of the Text Box text. | int |
| SecondTimer | Timer that dampens the Text Box text display. | Timer |
| BlinkingCursorTimer | Timer object for the blinking cursor. | Timer |
| Content | Text array assigned to the Text Box object. | List<String> |
| CurrentLoadedData | Currently loaded and formatted text in the Text Box object. | string |
| Output | Text output of the Text Box object. | string |
| SanatizedOutput | Filtered output of the Text Box object's text. | string |
| SanatizedHeader | Filtered header of the Text Box object. | string |
| Title | Text Box header. Does not display a border if the variable is empty. | string |
| CPSTextSpeed | Characters displayed per second by the Text Box. | double |
| MaximumCharacterCount | Allowed number of characters per line in the Text Box object. | int |
| MaximumRowCount | Number of lines allowed simultaneously in the Text Box object. | int |
| CharacterWidth | Width of a single character in the Text Box object's typography. | int |
| CharacterHeight | Height of a single character in the Text Box object's typography. | int |
| TextIndex | Index number of the currently loaded text in the Text Box object. | int |
| TextCount | Number of characters in the currently loaded text of the Text Box object. | int |
| TextCollectionIndex | Index number of the text array assigned to the Text Box object. | int |
| TextCollectionCount | Number of items in the text array assigned to the Text Box object. | int |
| WordWrap | Variable indicating whether word wrapping is enabled in the Text Box object. | bool |
| TextBatchDone | Variable indicating completion of writing the currently loaded text in the Text Box. | bool |
| IsBlinking | Variable indicating the state of the blinking cursor. | bool |
| XPosition | Text Box's position on the X axis. | int |
| YPosition | Text Box's position on the Y axis. | int |
| XScale | Scale ratio of the Text Box on the X axis. | int |
| YScale | Scale ratio of the Text Box on the Y axis. | int |
| Box | Size of the Text Box. | Rectangle |
| CurrentFont | Font of the Text Box. | Font |
| Color | Text Box's color. | Color |
| BorderColor | Text Box's border color. | Color |

| Method | Description | Type |
|--------|-------------|------|
| IncrementTextDataIndex() | Method that increments the index associated with the Text Box's text array. | int |
| IncrementIndex() | Method that increments the index associated with the Text Box's text array. | int |
| ToggleBlinking() | Method that toggles the blinking state variable on and off. | bool |
| FitLoadedStringToTextBox() | Method that formats the active text for the Text Box object. | string |
| ReferenceVariables() | Method that helps reference variables within the text context. | string |
| WrapLine() | Method that performs word wrapping if enabled. | string |
| ResetTextBox() | Function that resets the (display) process of the Text Box object. | void |
| ToggleNextTextBoxBatch() | Function for loading the next element of the Text Box object's text array. | void |
| ToggleEnability() | Function for toggling the availability state variable of the Text Box object. | void |
| IsFinished() | Method that indicates the completion status of the Text Box object's process. | bool |
| CreateNewTextBox() | Parameterized method: Game object, characters per second, active font, Text Box color, Text Box border, Text Box position, Text Box horizontal margin, Text Box vertical margin, variable indicating Text Box word wrap, Text Box header, Text Box text array. | TextBox |
| Render() | Function for displaying the Text Box. | void |

***

### Game type of Text Field
Input Field allows for displaying text without any limit to the number of rows.
| Member | Description | Type |
|--------|-------------|------|
| XPosition | Text Field's position on the X axis. | int |
| YPosition | Text Field's position on the Y axis. | int |
| Width | Text Field's width. | int |
| Height | Text Field's height. | int |
| BorderWidth | Text Field's border thickness. | int |
| HorizontalTextMargin | Text Field's horizontal margin. | int |
| VerticalTextMargin | Text Field's vertical margin. | int |
| CharacterWidth | Character width of the Text Field's font. | int |
| CharacterHeight | Character height of the Text Field's font. | int |
| Text | Text Field's text. Can be null. | string |
| IsVisible | Variable indicating the Text Field's visibility. | bool |
| WordWrap | Binary variable for Text Field word wrap. | bool |
| Font | Text Field's font type. | Font |
| Color | Text Field's color. | Color |
| BorderColor | Text Field's border color. | Color |
| MaximumCharacterCount | Maximum allowed number of characters per line in the Text Field. | int |

| Method | Description | Type |
|--------|-------------|------|
| TextField() | Parameterized constructor: Block object to be assigned to the Text Field object, Text Field height, Text Field width, Text Field text, Text Field color, Text Field font color. | TextField |
| FormatText() | Function that formats the Text Field object. Parameterized function: Text intended for the Text Field display. | void |
| Render() | Displays the Text Field. | void |
| Enabled() | Method indicating the Text Field's visibility. | bool |
| SanatizedText() | Method for filtering the Text Field's output text. | string |

***

### Timer
Countdown timer.
| Member | Description | Type |
|--------|-------------|------|
| Seconds | Specified seconds of the Timer. | float |
| CurrentTimerValue | Remaining seconds of the Timer object. | float |

| Method | Description | Type |
|--------|-------------|------|
| Timer() | Parameterized constructor: Seconds to be assigned to the Timer object. | Timer |
| OnCooldown() | Method that indicates whether the Timer has expired. | bool |
| DecreaseTimer() | Function for decreasing the Timer. | void |
| Reset() | Function for restarting the Timer. | void |

***

### Toggle
A toggle stimulates a boolean variable.
| Member | Description | Type |
|--------|-------------|------|
| XPosition | Toggle's position on the X axis. | int |
| YPosition | Toggle's position on the Y axis. | int |
| BorderWidth | Toggle's border thickness. | int |
| BoxSize | Toggle's size. | int |
| TextXOffset | X-axis offset of the Toggle's text. | int |
| Text | Text associated with the Toggle object. | string |
| IsVisible | Variable indicating the Toggle's visibility. | bool |
| IsToggled | Variable indicating the Toggle's toggled state. | bool |
| IsLocked | Variable indicating the Toggle's locked state. | bool |
| Font | Toggle's font type. | Font |
| Color | Toggle's color. | Color |
| BorderColor | Toggle's border color. | Color |
| ToggledColor | Toggle's toggled color. | Color |
| SettingsAction | ISettingsAction object associated with the Toggle object. | IAction |

| Method | Description | Type |
|--------|-------------|------|
| Toggle() | Parameterized constructor: Block object associated with the Toggle object, Toggle X position, Toggle Y position, Toggle size, text assigned to the Toggle object, X-axis offset of the Toggle object's text, variable indicating the Toggle's locked state, Toggle color, Toggle border color, Toggle toggled color, ISettingsAction object to be assigned to the Toggle object. | Toggle |
| Update() | Function that updates the Toggle. | void |
| Render() | Function for displaying the Toggle. | void |
| Enabled() | Function indicating the Toggle's visibility. | void |

***

### Variable
Variable saves values, which can be modified.
| Member | Description | Type |
|--------|-------------|------|
| Name | Variable's name. | string |
| Value | Variable's value. | string |
| Type | Variable's type. | VariableType |

| Method | Description | Type |
|--------|-------------|------|
| Variable() | Parameterized constructor: Variable name, Variable value, Variable type. | Variable |
| SetValue() | Function that sets the Variable's value. Parameterized function: string value to be set. | void |
| SetValue() | Function that sets the Variable's value. Parameterized function: int value to be set. | void |
| SetValue() | Function that sets the Variable's value. Parameterized function: float value to be set. | void |
| SetValue() | Function that sets the Variable's value. Parameterized function: bool value to be set. | void |

## Installation
Prerequisits include atleast Windows 10 operating system, or more recent, and the .NET Framework version 8.0.

I highly recommend using Visual Studio Code for when working with the project, but obviously not required.

To get started with the project, open a terminal and clone the Git repository.
```
git clone https://github.com/dddani0/Visual-Novel-Engine.git
```

You can also just download the project file from the website.

## Contribution
The project is open source and anyone can contribute. I recommend forking the project before contribution.

For starting, I recommend the "Issue" tab, where every entry is attributed to the project.

## Testing
The project has unit testing with MSTest and .NET framework. Tests can be found in the Engine.Tests folder.

To test, just run the following command on the terminal.
```
dotnet test Visual-Novel-Engine.csproj
```
You can also execute tests in the IDE.

## Code structure
With clean and redeable code in mind, I used namespaces for each layer and their corresponding classes.

<img width="552" height="221" alt="kép" src="https://github.com/user-attachments/assets/f4907699-ed1b-41c3-a4d1-ac09a5b80b28" />

The namespace root is VisualNovelEngine.

<img width="315" height="202" alt="kép" src="https://github.com/user-attachments/assets/60895d45-55d6-4740-8fd3-0a2bb1f8c0e3" />

## Naming conventions
CamelCase is present in naming conventions. The code uses built-in documention within C#.
For interfaces, their file name implies their purpose: "IAction.cs"

## Engine state machine
The codebase uses a Finite state machine for it's states.
The staring state is the Default state, and the terminating state is the Exit state.

<img width="552" height="409" alt="kép" src="https://github.com/user-attachments/assets/e4c0fd35-a448-43fc-adde-c598b693548b" />

## Future development
There's always room for improvement which is also the case with the project. Here are some ideas for upgrading the software.

***

### Game saving system
The Editor layer has a saving and exporting functionality, however there is no such thing available for the Game layer. 
The concept is that the current Game instance and it's attributes (such as active scene, timeline etc) would be saved in a file. It could be JSON, XML or any other type.
Without this feature, it's hard to create games with longevity in mind. It's in the nature of visual novel games to have a simple and fast saving system.

***

### Frontend
All the visual aspects of the software was done in RayLib. So components and Buttons are programmed. In retrospective, I think I could've brought in another framework for the frontend part.
Optimal counterpart could be the Blazor framework.
To implement a frontend one has to create a layer for it.

***

### Group system
The Group system already exists as the Group class, but is not available. The reason is optimization problems, that occur with it.
How would the objects move within it without stuttering? How would the user add and remove objects easily?

<img width="336" height="174" alt="kép" src="https://github.com/user-attachments/assets/8d0d4bbd-cdb7-4f47-9544-36d28873eafe" />

***

### Logging system
From a developer and user standpoint, logging system would help immensly.
It accelerates the debugging process. User activity could be traced back.
Proactive debugging can save huge amounts of time.

***

### Sound system
A sound system is important for feedback and user experience purposes.
Improves immersion and can be used to give the user cues, like a danger happening ingame.

***

### Data encryption system
All the saved and exported files are not encrypted. Even though the software doesn't process any sensitive information, it can be important to keep the files safe from curious eyes.
In my opinion a simple XOR encryption would be a good encryption for this purpose.

***

### Data processing system
One of the main limitations of the engine comes from the Block and IRenderingObject object relations.
When creating IRenderingObjects, the engine also creates a corresponding Block object. There's no need for anything outside of that, because the context is clear.
When saving the project, the block always goes first. The problem is their relation are not symmetric. If we switch their order, the engine failes to save the project file.

***