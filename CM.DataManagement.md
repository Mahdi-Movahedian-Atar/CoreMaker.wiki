
> DataManagements job is to save and load data.

***

> Package dependencies: [CM.ApplicationManagement](https://github.com/Mahdi-Movahedian-Atar/CoreMaker/wiki/CM.ApplicationManagement)

***

># DataManagements map
>(May not be 100% accurate)
![UML2_4](https://user-images.githubusercontent.com/110589825/221369863-93a11f3e-98c5-4e82-8f3f-b2b0768d5108.jpeg)
***

># Overview
> 
>>## What does DataManagement do?
>> * Organizes and saves data.
>> * You can use different save slots and profiles.
>
>>## Where is the data stored?
>> * Setting data will be saved in 'Application.persistentDataPath/CurrentGeneralApplicationData.ApplicationName/'.
>> * Normal data will be stored in 'Application.persistentDataPath/CurrentGeneralApplicationData.ApplicationName/ProfileName/SlotName/'.

***

># Standard implementation
>># Normal Saves
>> 1.   Add `CM.DataManagement` to ApplicationManagerSetting (CoreMaker/ApplicationManagerSetting) (It should load before any packages that uses it).
>> 2.   Put CM_DataManagerGameObject in '\Packages\CoreMaker\Prefabs', in the scene that needs to use DataManager.
>> 3.   Create a new class that inharets from `DataManagerMainObject`, `IDataManagerMainObject` witch will be responsable for getting and setting data.(Make sure to override `OnSave()` and `OnLoad()`)
>> 4.   Make sure to specify the save name.
>>   - Note: `OnSave()` is called when `SaveData(Type type)` or `SaveAllData()` is triggered.
>>
>>   - Note: `OnLoad()` is called when `LoadData(Type type)` or `LoadAllData()` is triggered.
>>
>>   - Note: It is best to insert all your data in `_thisSaveObject` and use methods in `ReadApplicationData` and `WriteApplicationData` to save and load your data.
>>
>>  - Note: Use `SerializationSurrogates` in `CreateBinaryFormatter()` to read and write non Serializable classes.
>>
>> - Note: It is best to create an instance of all your wanted data in a separate variable so it can be used in a case of a failed load.
>>
>>example:
>>```
>>
>>public class Example : DataManagerMainObject, IDataManagerMainObject
>>    {
>>         private static bool _isSaved;
>>         private static SaveObject _thisSaveObject;
>> 
>>         public string SaveName => "SaveName";
>> 
>>         public bool IsSaved { get { return _isSaved; } }
>> 
>>         public SaveObject ThisSaveObject { get { return _thisSaveObject; } }
>> 
>>         public static 'your type' DefaultData;
>>         public static 'your type' CurrentData;
>> 
>>         public static InputTable SafeTable;
>>     
>>         protected override void OnSave()
>>         {
 >>            \\Save here
>>         }
>>
>>         protected override void OnLoad()
>>         {
>>             \\Load Here
>>         }
>>         
>>         public BinaryFormatter CreateBinaryFormatter()
>>         {
 >>            BinaryFormatter binaryFormatter = new BinaryFormatter();
>> 
>>             SurrogateSelector surrogateSelector = new SurrogateSelector();
>> 
>>             InputTableSerializationSurrogate serializationSurrogate = new 'your Serialization Surrogates class';
>> 
>>             surrogateSelector.AddSurrogate('Your Type', new StreamingContext(StreamingContextStates.All), serializationSurrogate );
>> 
 >>            binaryFormatter.SurrogateSelector = surrogateSelector;
>> 
>>             return binaryFormatter;
>>         }
>>     }
>>```
>
>># Setting Saves
>> 1.   Add `CM.DataManagement` to ApplicationManagerSetting (CoreMaker/ApplicationManagerSetting) (It should load before any packages that uses it).
>> 2.   Put CM_DataManagerGameObject in '\Packages\CoreMaker\Prefabs', in the scene that needs to use DataManager.
>> 3.   Create a new class that inharets from `DataSettingManagerMainObject`, `IDataManagerMainObject` witch will be responsable for getting and setting data.(Make sure to override `OnSave()` and `OnLoad()`)
>> 4.   Make sure to specify the save name.
>>   - Note: `OnSettingSave()` is called when `SaveSettingData(Type type)` or `SaveAllSettingData()` is triggered.
>>
>>   - Note: `OnSettingLoad()` is called when `LoadSettingData(Type type)` or `LoadAllSettingData()` is triggered.
>>
>>   - Note: `OnSettingReset()` is called when `ResetSettingData(Type type)` or `ResetAllSettingData()` is triggered.
>>
>>   - Note: It is best to insert all your data in `_thisSaveObject` and use methods in `ReadApplicationData` and `WriteApplicationData` to save and load your data.
>>  - Note: Use `SerializationSurrogates` in `CreateBinaryFormatter()` to read and write non Serializable classes.
>>
>> - Note: It is best to create an instance of all your wanted data in a separate variable so it can be used in a case of a failed load.
>>
>>example:
>>```
>>
>>public class Example : DataManagerSettingMainObject, IDataManagerMainObject
>>    {
>>         private static bool _isSaved;
>>         private static SaveObject _thisSaveObject;
>> 
>>         public string SaveName => "SaveName";
>> 
>>         public bool IsSaved { get { return _isSaved; } }
>> 
>>         public SaveObject ThisSaveObject { get { return _thisSaveObject; } }
>> 
>>         public static 'your type' DefaultData;
>>         public static 'your type' CurrentData;
>> 
>>         public static InputTable SafeTable;
>>         
>>         protected override void OnSettingSave()
>>         {
 >>            \\Save here
 >>         }
 >>
>>         protected override void OnSettingLoad()
>>         {
>>             \\Load Here
>>         }
>>
>>         protected override void OnSettingReset()
>>         {
>>             \\Reset Here
>>         }
>>
>>         public BinaryFormatter CreateBinaryFormatter()
>>         {
 >>            BinaryFormatter binaryFormatter = new BinaryFormatter();
>> 
>>             SurrogateSelector surrogateSelector = new SurrogateSelector();
>> 
>>             InputTableSerializationSurrogate serializationSurrogate = new 'your Serialization Surrogates class';
>> 
>>             surrogateSelector.AddSurrogate('Your Type', new StreamingContext(StreamingContextStates.All), serializationSurrogate );
>> 
 >>            binaryFormatter.SurrogateSelector = surrogateSelector;
>> 
>>             return binaryFormatter;
>>         }
>>     }
>>```

***

> # CLasses details
>> ## `GeneralApplicationData`
>>Inherits from:  `ScriptableObject`
>>
>>Store the general data of the application.
>>An instance of the class will be stored in `\Assets\Resources`.
>>>### Variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> |`private  static GeneralApplicationData`|`_currentGeneralApplicationData`|List of save profiles|
>>> |`public  static GeneralApplicationData`|`CurrentGeneralApplicationData`|Current profile in use|
>>> |`public  string`|`ApplicationName`|List of save slots|
>>> |`public  string`|`ApplicationVersion`|Current slot in use|
>
>> ## `DataManager`
>>Inherits from:  `GeneralApplicationData`
>>
>>Stores the path of the saves.
>>>### Variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> |`public  static  string[]`|`PlayerProfiles`|List of save profiles|
>>> |`public  static  string`|`CurrentPlayerProfile`|Current profile in use|
>>> |`public  static  string[]`|`SaveSlots`|List of save slots|
>>> |`public  static  string`|`CurrentSaveSlot`|Current slot in use|
>>> |`public  static  string`|`DefaultPath`|Full path to persistent data path|
>
>> ## `ReadGameData`
>>Inherits from:  `DataManager`
>>
>>All Methods that read saves.
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> |`public  static  bool`|`ReadDefaultPath()`|Finds and sets the persistent data path to `DataManager.DefaultPath`. Return false if it fails.|
>>> |`public  static  bool`|`ReadPlayerProfiles()`|Reads and sets all player profiles in `DataManager.DefaultPath` and set them to `DataManager.PlayerProfiles`. Return false if it fails.|
>>> |`public  static  bool`|`ChangePlayerProfile(string  name)`|Change the current player profile and sets it to `DataManager.CurrentPlayerProfile`. Return false if it fails.|
>>> |`public  static  bool`|`ReadSaveSlots()`|Reads and sets all save slots in the current player profile and set them to `DataManager.SaveSlots`. Return false if it fails.|
>>> |`public  static  bool`|`ChangeSaveSlot(string  name)`|Change the current save slot and sets it to `DataManager.CurrentSaveSlot`. |
>>> |`public  static  bool`|`LoadObject(ref  object  saveObject, string  saveName, BinaryFormatter  binaryFormatter)`|Load a serializable object for normal saves. Return false if it fails.|
>>> |`public  static  bool`|`LoadSettingObject(ref  object  saveObject, string  saveName, BinaryFormatter  binaryFormatter)`|Load a serializable object for setting saves. Return false if it fails.|
>
>> ## `WriteGameData`
>>Inherits from:  `DataManager`
>>
>>All Methods that write saves.
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> |`public  static  bool`|`CreateDefaultPath()`|Creates and sets the persistent data path to `DataManager.DefaultPath`. Return false if it fails.|
>>> |`public  static  bool`|`CreatePlayerProfile(string  name)`|Creates a new player profile. Return false if it fails.|
>>> |`public  static  bool`|`RemovePlayerProfile(string  name)`|Removes a player profile. Return false if it fails.|
>>> |`public  static  bool`|`CreateSaveSlot(string  name)`|Creates a new save slot. Return false if it fails.|
>>> |`public  static  bool`|`RemoveSaveSlot(string  name)`|Removes a save slot. Return false if it fails.|
>>> |`public  static  bool`|`SaveObject(object  saveObject, string  saveName, BinaryFormatter  binaryFormatter)`|Save a serializable object for normal saves. Return false if it fails.|
>>> |`public  static  bool`|`SaveSettingObject(object  saveObject, string  saveName, BinaryFormatter  binaryFormatter)`|Save a serializable object for setting saves. Return false if it fails.|
>
>>## `DataManagerEventHandler`
>> Invokes an event of a specific child of `DataManagerSaveObject` or `DataManagerSettingSaveObject`, or an event of all Children of `DataManagerSaveObject` or `DataManagerSettingSaveObject`.
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> |`public  static  void`|`SaveData(Type  type)`|Invoke a Save event in a specific child  of `DataManagerMainObject` based on its type.|
>>> |`public  static  void`|`SaveData(string  type)`|Invoke a Save event in a specific child  of `DataManagerMainObject` based on the name of its type.|
>>> |`public  static  void`|`SaveAllData()`|Invoke all Save events in all children of `DataManagerMainObject`.|
>>> |`public  static  void`|`LoadData(Type  type)`|Invoke a Load event in a specific child  of `DataManagerMainObject` based on its type.|
>>> |`public  static  void`|`LoadData(string  type)`|Invoke a Load event in a specific child  of `DataManagerMainObject` based on the name of its type.|
>>> |`public  static  void`|`LoadAllData()`|Invoke all Load events in all children of `DataManagerMainObject`.|
>>> |`public  static  void`|`SaveSettingData(Type  type)`|Invoke a Setting Save event in a specific child  of `DataManagerSettingMainObject` based on its type.|
>>> |`public  static  void`|`SaveSettingData(string  type)`|Invoke a Setting Save event in a specific child  of `DataManagerSettingMainObject` based on the name of its type.|
>>> |`public  static  void`|`SaveAllSettingData()`|Invoke all Setting Save events in all children of `DataManagerSettingMainObject`.|
>>> |`public  static  void`|`LoadSettingData(Type  type)`|Invoke a Setting Load event in a specific child  of `DataManagerSettingMainObject` based on its type.|
>>> |`public  static  void`|`LoadSettingData(string  type)`|Invoke a Setting Load event in a specific child  of `DataManagerSettingMainObject` based on the name of its type.|
>>> |`public  static  void`|`LoadAllSettingData()`|Invoke all Setting Load events in all children of `DataManagerSettingMainObject`.|
>>> |`public  static  void`|`ResetSettingData(Type  type)`|Invoke a Setting Reset event in a specific child  of `DataManagerSettingMainObject` based on its type.|
>>> |`public  static  void`|`ResetSettingData(string  type)`|Invoke a Setting Reset event in a specific child  of `DataManagerSettingMainObject` based on the name of its type.|
>>> |`public  static  void`|`ResetAllSettingData()`|Invoke all Setting Reset events in all children of `DataManagerSettingMainObject`.|
>
>>## `IDataManagerMainObject`
>>Interface to be added to all children of `DataManagerMainObject` and `DataManagerSettingMainObject`.
>>>### Variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> |`string`|`SaveName`|The name which the data will be saved as.|
>>> |`bool`|`IsSaved`|Used to avoid re-saving data which has already been saved.|
>>> |`SaveObject`|`ThisSaveObject`|Used to put all the data which is needed to be saved.|
>>
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> |`BinaryFormatter`|`CreateBinaryFormatter()`|Used to create a `BinaryFormatter` in case you want to use a serialization segregate.|
>
>>## `SaveObject`
>>Attributes `System.Serializable`
>>
>>Used to put all the data which is needed to be saved.
>>>### Variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> |`private  object[]`|`_saveObjects`|All the objects that have been added to the class.|
>>
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> |`public  void`|`AddArray(object[] objects)`|Add an array of objects to the class.|
>>> |`public  object[]`|`GetArray()`|Retunes the array stored in this class.|
>
>> ## `DataManagerMainObject`
>> Inherits from: `MonoBehaviour`
>>
>> To be inherited by classes which you want to save your package with. Used for normal saves.
>>>### Variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> |`private  static UnityEvent<string>`|`_saveEvent`|The event that is used to invoke `OnSave()` Methods.|
>>> |`public  static UnityEvent<string>`|`SaveEvent`|Returns `_saveEvent`.|
>>> |`private  static UnityEvent<string>`|`_loadEvent`|The event that is used to invoke `OnLoad()` Methods.|
>>> |`public  static UnityEvent<string>`|`LoadEvent`|Returns `_loadEvent`.|
>>
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> |`protected  virtual  void`|`OnSave()`|Will be called when `_saveEvent` is called.|
>>> |`protected  virtual  void`|`OnLoad()`|Will be called when `_loadEvent` is called.|
>
>> ## `DataManagerSettingMainObject`
>> Inherits from: `MonoBehaviour`
>>
>> To be inherited by classes which you want to save your package with. Used for setting saves.
>>>### Variables
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> |`private  static UnityEvent<string>`|`_saveSettingEvent`|The event that is used to invoke `OnSettingSave()` Methods.|
>>> |`public  static UnityEvent<string>`|`SaveSettingEvent`|Returns `_saveSettingEvent`.|
>>> |`private  static UnityEvent<string>`|`_loadSettingEvent`|The event that is used to invoke `OnSettingLoad()` Methods.|
>>> |`public  static UnityEvent<string>`|`LoadSettingEvent`|Returns `_loadSettingEvent`.|
>>> |`private  static UnityEvent<string>`|`_resetSettingEvent`|The event that is used to invoke `OnSettingReset()` Methods.|
>>> |`public  static UnityEvent<string>`|`ResetSettingEvent`|Returns `_resetSettingEvent`.|
>>
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> |`protected  virtual  void`|`OnSettingSave()`|Will be called when `_saveSettingEvent` is called.|
>>> |`protected  virtual  void`|`OnSettingLoad()`|Will be called when `_loadSettingEvent` is called.|
>>> |`protected  virtual  void`|`OnSettingReset()`|Will be called when `_resetSettingEvent` is called.|
>
>> ## `DataManagerStartUp`
>> Inherits from: `MonoBehaviour`
>>
>> `CM.ApplicationManagement` Implementation.
>>>### Methods
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> |`private  void`|`_startUp()`|will be called by `PrimaryApplicationStartUp`.|