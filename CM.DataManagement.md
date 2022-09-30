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
>
>>## How to use
>> 1. Add data manager to ApplicationManagerSetting (CoreMaker/ApplicationManagerSetting) (It should load before any packages that uses it).
>> 2. Add