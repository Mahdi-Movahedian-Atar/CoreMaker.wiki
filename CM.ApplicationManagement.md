ApplicationManagements job is to provide basic structure for interactions between packages.

# What does ApplicationManagements do?
* Setup Packages in a particular order.
* Communicate with other packages or packages without directly referencing them.
* Scene transition.

# ApplicationManagements Map
(May not be 100% accurate)
![ApplicationManagements ](https://user-images.githubusercontent.com/110589825/183605823-932ddd7b-7111-40eb-be1f-579d1ff79fb2.jpg)

# How to use
Make sure to reference `CM.ApplicationManagement` in your package Assembly Definition.

## Start Up
1. Add the name of your package to ApplicationManagerSetting (CoreMaker/ApplicationManagerSetting). Order of package does not matter, we put load order in later.
2. Create a `MonoBehaviour` script.
3. Create a new method with no parameters to add it to start up events.
4. Add the method you created to PrimaryApplicationStartUp(`PrimaryApplicationStartUp.AddStartUp("PakageName", loadOrederIndex).AddListener(startUp);`) or SecondaryApplicationStartUp(`SecondaryApplicationStartUp.AddStartUp("PakageName", loadOrederIndex).AddListener(startUp);`) in `Awake()`.
5. Make sure to use `ApplicationManager.SetApplicationPartState("PakageName",state);` to set the state of your package.

Example
`public class PackageStartUp : MonoBehaviour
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
}`

`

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
