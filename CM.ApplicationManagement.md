ApplicationManagements job is to provide basic structure for interactions between packages.

***

# What does ApplicationManagements do?
* Setup Packages in a particular order.
* Communicate with other packages or packages without directly referencing them.
* Scene transition.

***

# ApplicationManagements Map
(May not be 100% accurate)
![UML2_3](https://user-images.githubusercontent.com/110589825/187030577-31e260d5-75d8-43b9-86b8-3226dbb55172.png)

***

# Overview

## How to use

1. Add CM_ApplicationManagerGameObject in `/Packages/CoreMaker/Prefabs` to the scene that your using.
2. Make Sure to correctly setup ApplicationManagerSetting in (CoreMaker/ApplicationManagerSetting).
> * You should put the names of non editor packages in ApplicationManagerSetting.

***

# Start Up

Used to prioritize the start of packages and individual classes.

## Primary StartUp

Prioritize the start of packages. For example, if your package needs to use CM.DataManager, you need it to setup before your package so your package can use it.

## How to use

1. Put 

## Standard implementation

1. Make sure to reference `CM.ApplicationManagement` in your package Assembly Definition.
2. Add the name of your package to ApplicationManagerSetting (CoreMaker/ApplicationManagerSetting). Order of package does not matter, we put load order in later.
3. Create a `MonoBehaviour` script.
4. Create a new method with no parameters to add it to start up events.
5. Add the method you created to PrimaryApplicationStartUp(`PrimaryApplicationStartUp.AddStartUp("PakageName", loadOrederIndex).AddListener(startUp);`) or SecondaryApplicationStartUp(`SecondaryApplicationStartUp.AddStartUp("PakageName", loadOrederIndex).AddListener(startUp);`) in `Awake()`.
6. Make sure to use `ApplicationManager.SetApplicationPartState("PakageName",state);` to set the state of your package.

Example

```
public class PackageStartUp : MonoBehaviour
{
    public void Awake()
    {
        PrimaryApplicationStartUp.AddStartUp("PakageName", loadOrederIndex).AddListener(_startUp);
    }

    private void _startUp()
    {
        ApplicationManager.SetApplicationPartState("PakageName", false);

        //Every thing you need to set up

        ApplicationManager.SetApplicationPartState("PakageName", true);
    }
}
```