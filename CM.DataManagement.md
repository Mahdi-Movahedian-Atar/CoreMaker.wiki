
> DataManagements job is to save and load data.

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
>>## `GeneralApplicationData`
>>
>>
>>
>>
>
>> ## `DataManager`
>>Inherits from:  `GeneralApplicationData`
>>Stores the path of the saves.
>>>### Stores the path of the saves
>>> | Type | Name | Description |
>>> |------|------|-------------|
>>> |`public  static  string[]`|`PlayerProfiles`|List of save profiles|
>>> |`public  static  string`|`CurrentPlayerProfile`|Current profile in use|
>>> |`public  static  string[]`|`SaveSlots`|List of save slots|
>>> |`public  static  string`|`CurrentSaveSlot`|Current slot in use|
>>> |`public  static  string`|`DefaultPath`|Full path to persistent data path|
