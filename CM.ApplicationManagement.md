>ApplicationManagements job is to provide basic structure for interactions between packages.

***

># ApplicationManagements Map
>(May not be 100% accurate)
>![UML2_3](https://user-images.githubusercontent.com/110589825/187030577-31e260d5-75d8-43b9-86b8-3226dbb55172.png)

***

># Overview
>
>># What does ApplicationManagements do?
>>* Setup Packages in a particular order.
>>* Communicate with other packages or packages without directly referencing them.
>>* Scene transition.
>
>>## How to use
>>
>>1. Add CM_ApplicationManagerGameObject in `/Packages/CoreMaker/Prefabs` to the scene that your using.
>>2. Make Sure to correctly setup ApplicationManagerSetting in (CoreMaker/ApplicationManagerSetting).
>> * You should put the names of non editor packages in ApplicationManagerSetting.

***

># ApplicationManager
>
>Used to save and set the fallowing information:
>1. Public Speed
>2. State of packages that need to be setup
>3. State of the whole application
>
>>## How to use
>>
>> Add the name of packages that need to be setup to ApplicationManagerSetting (CoreMaker/ApplicationManagerSetting).
>>
>> Use `ApplicationManager.SetApplicationPartState("PakageName",state);` to set the state of packages (All states set to false by default).

***

># StartUp
>
>Used to prioritize the start of packages and individual classes.
>
>>## PrimaryStartUp
>>Prioritize the start of packages. For example, if your package needs to use CM.DataManager, you need it to setup before your package so your package can use it.
>>
>>You need to specify the execution order in ApplicationManagerSetting in (CoreMaker/ApplicationManagerSetting).
>>
>>>### Standard implementation
>>>
>>>1. Put CM_ApplicationManagerGameObject in `\Packages\CoreMaker\Prefabs`, in your the scene that needs to use ApplicationManager.
>>>2. Make sure to reference `CM.ApplicationManagement` in your package Assembly Definition.
>>>3. Add the name of your package to ApplicationManagerSetting (CoreMaker/ApplicationManagerSetting).
>>>4. Create a `MonoBehaviour` script.
>>>5. Create a new method with no parameters to add it to start up events.
>>>6. Add the method you created to PrimaryApplicationStartUp(`PrimaryApplicationStartUp.AddStartUp("PakageName").AddListener(startUp);`) in `Awake()`.
>>>7. Make sure to use `ApplicationManager.SetApplicationPartState("PakageName",state);` to set the state of your package.
>>>
>>>Example
>>>
>>>```
>>>public class PackageStartUp : MonoBehaviour
>>>{
>>>    public void Awake()
>>>    {
>>>        PrimaryApplicationStartUp.AddStartUp("PakageName", loadOrederIndex).AddListener(_startUp);
>>>    }
>>>
>>>    private void _startUp()
>>>    {
>>>        ApplicationManager.SetApplicationPartState("PakageName", false);
>>>
>>>        //Every thing you need to set up
>>>
>>>        ApplicationManager.SetApplicationPartState("PakageName", true);
>>>    }
>>>}
>>>```
>
>>## Secondary Start Up
>>
>>Prioritize the start of individual classes. All SecondaryStartUps will be called when all PrimaryStartUps have been called.
>>
>>You need to specify the execution order in code.
>>
>>>### Standard implementation
>>>
>>>1. Put CM_ApplicationManagerGameObject in `\Packages\CoreMaker\Prefabs`, in your the scene that needs to use ApplicationManager.
>>>2. Make sure to reference `CM.ApplicationManagement` in your package Assembly Definition.
>>>3. Create a `MonoBehaviour` script.
>>>4. Create a startUp method in your class.
>>>5. Add the startUp method to SecondaryApplicationStartUp(`PrimaryApplicationStartUp.AddStartUp("PakageName", executionIndex).AddListener(startUp);`) in `Awake()`.

***

> # SceneLoader
> 
> Use to change Scenes.
> 
>> ## Standard implementation
>> 
>> 1. Create a scene Only for loading (Note: Order of this scene in the Build Setting must be 0) (Note: This scene should only be used for loading, so it's better not to use any packages in this scene).
>> 2. Add a SceneLoader Component to a GameObject in your SceneLoader scene (SceneLoader must be a component only in the scene loader scene).
>> 3. You can use the LoadProgress float (in `SceneLoader.LoadProgress`) to create something like a loading bar.
>> 4. Use `ChangeScene(SceneIndex);` to change scenes.

***

> # BucketSystem
>
>Handles the communications between multiple classes without having to reference them in every single class.
>
>For example, when a number of enemies are killed, you receive an achievement and an event happens. You can use BucketSystem to achieve this result without having to reference multiple classes in each other. 
>
>>## Standard implementation
>>
>>Put CM_ApplicationManagerGameObject in `\Packages\CoreMaker\Prefabs`, in your the scene that needs to use ApplicationManager.
>
>>## How to use
>>
>>>### listeners
>>>
>>> 1. you need a method with this (`void Method(BucketMessage)`) format.
>>> 2. Add this method to `BucketSystem.SubscribeToBucket("actorFilter","actFilter","actedFilter",actCountFilter,"eventName").listener(Method());`. By filing parameters you can specify with massages will trigger your method. if there is any filter you don't want to use, declare it null instead, You must fill EventsName.
>>>* Note: you can use `BucketSystem.UnSubscribeToBucket("eventName");` To remove your listener.
>>>* Note: Multiple listeners at once can receive a message.
>> 
>>>### Trowing to bucket
>>>
>>> You can use `BucketSystem.TrowToBucket(BucketMessage);` to send massages to BucketSystem. listeners with fillters match your massage will be triggered and will receive your massage.

***

># CLasses details
>
>>## `ApplicationManager`
>>Inherits from: `ScriptableObject`
>>
>>>### variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | Public int | `PublicSpeed` | An alternative to `Time.timeScale`. |
>>> | Public bool | `IsApplicationReady` | Shows if every package is ready. |
>>> | Public bool[] | `ApplicationPackageStates` | Shows if every packages ready. |
>>> | Public string[] | `ApplicationPackageNames` | Name of packages. |
>>
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | Public static void | `SetApplicationPackageState(string packageName, bool state)` | Set the states of packages. |
>
>>## `PrimaryApplicationStartUp`
>>Inherits from: `MonoBehaviour`
>>
>>>### variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | Public static List<string> | `StartUpNames` | Name of Pakages |
>>> | Public bool | `IsApplicationReady` | Shows if every package is ready. |
>>> | Public bool[] | `ApplicationPackageStates` | Shows if every packages ready. |
>>> | Public string[] | `ApplicationPackageNames` | Name of packages. |
>>
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | Public static void | `SetApplicationPackageState(string packageName, bool state)` | Set the states of packages. |