>ApplicationManagements job is to provide basic structure for interactions between packages.

***

># ApplicationManagements Map
>(May not be 100% accurate)
![UML2_3](https://user-images.githubusercontent.com/110589825/189491291-c131141c-e2b8-43b4-a56e-a0245d8a33e4.jpeg)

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
>>Manages the state of packages.
>>
>>>### variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | `public static ApplicationManager` | `CurrentApplicationManager` | Singleton pattern. |
>>> | `private static ApplicationManager` | `_currentApplicationManager` | Singleton pattern. |
>>> | `public int` | `PublicSpeed` | An alternative to `Time.timeScale`. |
>>> | `public bool` | `IsApplicationReady` | Shows if every package is ready. |
>>> | `public bool[]` | `ApplicationPackageStates` | Shows if every packages ready. |
>>> | `public string[]` | `ApplicationPackageNames` | Name of packages. |
>>
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | `public static void` | `SetApplicationPackageState(string packageName, bool state)` | Set the states of packages. |
>
>>## `PrimaryApplicationStartUp`
>>Inherits from: `MonoBehaviour`
>>
>>Prioritize the start of packages.
>>
>>It must be placed inside each scene that uses it.
>>
>>>### variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | `public static List<string>` | `StartUpNames` | Name of Pakages, will be the same as `ApplicationManager.ApplicationPackageNames`.|
>>> | `public static List<UnityEvent>` | `StartUpEvents` | Event for StartUp Methods. |
>>> | `private static bool` | `_isInternalize` | Is class set up. |
>>
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | `public static UnityEvent` | `AddStartUp(string packageName)` | Return events associated with certain packages. |
>>> | `private static void` | `_internalize()` | Internalizes the class. |
>
>>## `SecondaryApplicationStartUp`
>>Inherits from: `MonoBehaviour`
>>
>>Prioritize the start of individual classes.
>>
>>It must be placed inside each scene that uses it.
>>
>>>### variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | `public static List<string>` | `StartUpNames` | Name of Pakages, will be the same as `ApplicationManager.ApplicationPackageNames`.|
>>> | `public static List<UnityEvent>` | `StartUpEvents` | Event for StartUp Methods. |
>>> | `public static List<UnityEvent>` | `StartUpEvents` | Event for StartUp Methods. |
>>> | `public static List<int>` | `StartUpOrder` | Order of StartUp events. |
>>
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | `public static UnityEvent` | `AddStartUp(startUpName string, startUpOrder int)` | Creates and returns events associated with certain classes. |
>>> | `public static void` | `StartUp()` | invoke startup events based on given order. |
>
>>## `SceneLoader`
>>Inherits from: `MonoBehaviour`
>>
>>Use to change Scenes.
>>
>>Only add a SceneLoader Component to a GameObject in your SceneLoader scene index of SceneLoader scene with must be 0.
>>
>>>### variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | `private static int` | `_sceneIndex` | Index of the scene that is in the process of transitioning into.|
>>> | `public static int` | `SceneIndex` | Returns `_sceneIndex`. |
>>> | `private static float` | `_loadProgress` | Shows load progress between 0 and 1. |
>>> | `public static float` | `LoadProgress` | Returns `_loadProgress`. |
>>
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | `public static void` | `ChangeScene(int index)` | Change scenes based on scene index. |
>>> | `private static IEnumerator` | `_loadScene()` | Loads scenes. |
>
>>## `BucketSystem`
>>Inherits from: `MonoBehaviour`
>>
>>Handles the communications between multiple classes without having to reference them in every single class.
>>
>>It must be placed inside each scene that uses it.
>>
>>>### variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | `private static List<BucketMassage>` | `_bucketMassages` | List of messages that were thrown into a bucket in each frame. |
>>> | `private static List<string>` | `_bucketMassageNames` | Assigned name of all methods that subscribed to BucketSystem. |
>>> | `private static List<UnityEvent<BucketMassage>>` | `_bucketMassageEvents` | Events of all methods that subscribed to BucketSystem. |
>>> | `private static List<string>` | `_actorFilter` | Given actor filters. |
>>> | `private static List<string>` | `_actFilter` | Given act filters. |
>>> | `private static List<string>` | `_actedFilter` | Given acted filters. |
>>> | `private static List<int>` | `_actCountFilter` | Given act count filters. |
>>
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | `public static void` | `TrowToBucket(BucketMassage bucketMassage)` | Trow messages to the bucket to be received by appropriate listeners. |
>>> | `public static UnityEvent<BucketMassage>` | `SubscribeToBucket(string actorFilter, string actFilter, string actedFilter, int actCountFilter , string eventName)` | Used to subscribe to bucket. You can specify filters or use a null to not use a specific filter.|
>>> | `public static void` | `UnSubscribeToBucket(string eventName)` | Used to ussubscribe to bucket. |
>
>>## `BucketMessage`
>>
>>Use to give and receive massages using BucketSystem..
>>
>>>### variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> | `public string` | `Actor` | Reserved for the actor. |
>>> | `public string` | `Act` | Reserved for the act. |
>>> | `public string` | `Acted` | Reserved for the acted. |
>>> | `public int` | `ActCount` | Number of acts. |
>>> | `public object` | `Message ` | Message that needed to be sent. |

