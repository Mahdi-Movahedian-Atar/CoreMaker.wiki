> InputManagement's job is to set up controls from multiple input types for various actions.

***

> Package dependencies: [CM.ApplicationManagement](https://github.com/Mahdi-Movahedian-Atar/CoreMaker/wiki/CM.ApplicationManagement), [CM.DataManagement](https://github.com/Mahdi-Movahedian-Atar/CoreMaker/wiki/CM.DataManagement)

***

> # InputManagement's map
> ![UML2_5](https://user-images.githubusercontent.com/110589825/225132795-7871ce7e-fe17-4749-b8b9-00b60e8951bd.jpeg)
> (May not be 100% accurate)

***

> # Overview
>> ## What does InputManagement do?
>> - Multiple type of input for a single action.
>> - Multiple input tables.
>> - Ability to be changed and saved after being built.
>
>> ## How to use
>>> ### Creating key map
>>> 1. Create a new InputTable Set buttons up.
>>> 2. Add Input Table to the list of input tables in the InputManager asset(with if you follow the standard implementation should be in CM_InputSystemGameObject) and make sure that the InpuTableNames list is the same size as your InputTable list and make sure to name them.
>>> 3. Set the current input table by index.
>>
>>> ### InputManager manipulation in code
>>> - Use `InputManager.CurrentInputManager.GetEvent(inputTableName,keyName)` to get a specific `UnityEvent` and add a certain method to it.
>>> - Use `InputManager.CurrentInputManager.GetAxesEvent(inputTableName, axesType)` to get a specific `UnityEvent<float, float>` and add a certain method to it.
>>> - Use `InputManager.CurrentInputManager.ChangeCurrentInputTable(inputTableName)` Change the current input table with is tracked.
>>>   - This system can be used to change the input maps for various gameplay scenarios or menus.
>>>
>>> - Use `InputManager.CurrentInputManager.ChangeKey(inputTableName, keyName, keyCode)` to change a key in a table, to be used in the setting as an example.
>>>   - The keys `w`,`s`, `a`, and `d`, the mouse and the joysticks are used for axes and cannot be changed.
>>>
>>> - Use `InputManager.CurrentInputManager.ChangeMode(inputTableName, keyName, keyMode)` to change a type of event condition in a table, to be used in the setting as an example.

***

> # Standard implementation
> 1. Put CM_InputSystemGameObject in  `\Packages\CoreMaker\Prefabs`, in the scene that needs to use InputManagement.
> 2. At (Project Setting\input Manager) change input Managers preset to InputManagerSetting in `\Packages\CoreMaker\DefaultSetting`.
> 3. Make sure that`CM.InputManagement` is added to ApplicationManagerSetting in (CoreMaker/ApplicationManagerSetting) after the required packages.

***

># CLasses details
>> ## `InputManager`
>>
>> Inherits from: `MonoBehaviour`
>>
>> Manages the key events, axes events and input tables.
>>>### Variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | `private static InputManager` | `_currentInputManager` | Singleton pattern. |
>>> | `public static InputManager` | `CurrentInputManager` | Singleton pattern. |
>>> | `public InputTable[]` | `InputTables` | Added input tables. |
>>> | `private int[]` | `_downKeyCodeIndex` | List of the current keys witch will be tracked if they have been pressed. will be changed once the input table or the Controller has been changed. |
>>> | `private int[]` | `_holdKeyCodeIndex` | List of the current keys witch will be tracked if they have been held. will be changed once the input table or the Controller has been changed. |
>>> | `private int[]` | `_upKeyCodeIndex` | List of the current keys witch will be tracked if they have been released. will be changed once the input table or the Controller has been changed. |
>>> | `public int` | `CurrentInputTableIndex` | Index of the current input table. |
>>> | `private ControllerMode[]` | `_controllersModes` | List of all available controllers. |
>>> | `private ControllerMode` | `_currentControllerMode` | The current controller mode. |
>>
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | `public static bool` | `GetKey(CMKeyCode keyCode)` | Returns True if a certain key has been pressed. |
>>> | `public static bool` | `GetKeyDown(CMKeyCode keyCode)` | Returns True if a certain key has been held. |
>>> | `public static bool` | `GetKeyUp(CMKeyCode keyCode)` | Returns True if a certain key has been released. |
>>> | `public UnityEvent` | `GetEvent(string inputTableName, string keyName)` | Returns the event of a specific key name in a specific input table. |
>>> | `public UnityEvent<float, float>` | `GetAxesEvent(string inputTableName, AxesType axesType)` | Returns the event of a specific axes in a specific input table. |
>>> | `public void` | `ChangeCurrentInputTable(string inputTableName)` | Change the current input table. |
>>> | `public void` | `ChangeKey(string inputTableName, string keyName, CMKeyCode keyCode)` | Change the key of an event. |
>>> | `public void` | `ChangeMode(string inputTableName, string keyName, KeyMode keyMode)` | Change the mode of an event. |
>>> | `public void` | `SetKeys()` | Sets `_downKeyCodeIndex`, `_holdKeyCodeIndex` and `_upKeyCodeIndex` when the `CurrentInputTableIndex` or the `_currentControllerMode` has been changed. |
>
>> ## `InputTable`
>> Inherits from: `ScriptableObject`
>>
>> Template for a set of events which can be swapped with another template.
>>>### Variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | `public bool` | `FirstXInvert` | Inverts the first parameter of FirstAxesEvent. |
>>> | `public bool` | `FirstYInvert` | Inverts the second parameter of FirstAxesEvent. |
>>> | `public bool` | `SecondXInvert` | Inverts the first parameter of SecondAxesEvent. |
>>> | `public bool` | `SecondYInvert` | Inverts the second parameter of SecondAxesEvent. |
>>> | `public float` | `FirstXSensitivity` | The number with the first parameter of FirstAxesEvent will be multiplied with. |
>>> | `public float` | `FirstYSensitivity` | The number with the second parameter of FirstAxesEvent will be multiplied with. |
>>> | `public float` | `SecondXSensitivity` | The number with the first parameter of SecondAxesEvent will be multiplied with. |
>>> | `public float` | `SecondYSensitivity` | The number with the second parameter of SecondAxesEvent will be multiplied with. |
>>> | `public string[]` | `KeyNames` | Name of the events. |
>>> | `public KeyMode[]` | `KeyModes` | Mode of the events. |
>>> | `public CMKeyCode[]` | `KeyBoardKeyCode` | Keyboard keys assigned to the events. |
>>> | `public CMKeyCode[]` | `XBoxKeyCode` | Xbox Controller keys assigned to the events. |
>>> | `public CMKeyCode[]` | `PsKeyCode` | Playstation Controller keys assigned to the events. |
>>> | `public UnityEvent[]` | `KeyCodeEvent` | Event with the keys will be assigned to. |
>>> | `public UnityEvent<float , float>` | `FirstAxesEvent` | Event for the first axes. |
>>> | `public UnityEvent<float , float>` | `SecondAxesEvent` | Event for the second axes. |
>
>> ## `InputSystemStartUp`
>> Inherits from: `ScriptableObject`
>>
>> `CM.ApplicationManagement` Implementation.
>
>> ## `InputSystemData`
>> Inherits from: `DataManagerSettingMainObject`, `IDataManagerMainObject`
>>
>> `CM.DataManagement` Implementation.
>
>> ## `InputTableSerializationSurrogate`
>> Inherits from: `ISerializationSurrogate`
>>
>> Makes `InputTable` serializable.
>
>> ## Enumerators
>>> ### `ControllerMode`
>>> Type of controllers.
>>> | Members | Description |
>>> |----------|----------|
>>> | KeyBoard | Keyboard type |
>>> | XBox | Xbox type |
>>> | Ps | Playstation type |
>>
>>> ### `AxesType`
>>> Type of axes.
>>> | Members | Description |
>>> |----------|----------|
>>> | FirstAxes | First axes |
>>> | SecondAxes | Second axes |
>>
>>> ### `KeyMode`
>>> Conditions for pressing key.
>>> | Members | Description |
>>> |----------|----------|
>>> | Up | Releasing key. |
>>> | Hold | Holding a key. |
>>> | Down | Pressing a key. |
>>
>>> ### `CMKeyCode`
>>> All Members in the `KeyCode` enumerators plus some joystick keys that normally only can access with input axes.
>>> | Members |
>>> |----------|
>>> | All Members of `KeyCode` enumerator |
>>> | ScrollUp |
>>> | ScrollDown |
>>> | JoystickButton20 |
>>> | JoystickButton21 |
>>> | JoystickButton22 |
>>> | JoystickButton23 |
>>> | JoystickButton24 |
>>> | JoystickButton25 |