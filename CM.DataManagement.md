
> DataManagements job is to save and load data.

***

># DataManagements map
> 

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

># Standard implementation
>># Normal Saves
>> 1.   Add CM.DataManagement to ApplicationManagerSetting (CoreMaker/ApplicationManagerSetting) (It should load before any packages that uses it).
>> 2.   Put CM_DataManagerGameObject in '\Packages\CoreMaker\Prefabs', in the scene that needs to use DataManager.
>> 3.   Create a new class that inharets from 'DataManagerMainObject, IDataManagerMainObject' witch will be responsable for getting and setting data.(Make sure to override 'OnSave()' and 'OnLoad()')
>> 4.   