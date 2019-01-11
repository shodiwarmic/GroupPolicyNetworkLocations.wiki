# Getting Started

Follow the steps below to get started using GroupPolicyNetworkLocations

## Download EXE
The only file you need is the GroupPolicyNetworkLocations.exe.  Download the latest from the [GitHub Repository Releases](https://github.com/jperryNPS/GroupPolicyNetworkLocations/releases).

## Create GPO Template
Before the program can make changes to your group policy objects, you have to create one policy using _Group Policy Management_ with the settings required.

* Open _Group Policy Management_ from a computer logged into your domain with administrative rights to make group policy changes.
* Right-click on _Group Policy Objects_ and select _New_:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_01.png)

* Give your new GPO a name.  A single GPO can handle multiple mappings for several departments, locations, buildings, etc. by using Item Level Targeting.   You can either use that functionality or create separate ones for each grouping, depending on how you typically organize your GPOs.  Name your new policy accordingly:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_02.png)

* Edit the new GPO you just created:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_03.png)

* You have to manually create three items in the new GPO under _User Configuration - Preferences - Windows Settings_.  The three items you need to create are _Folders_, _Ini Files_, and _Shortcuts_:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_04.png)

* Right-click on _Ini Files_ and select _New - Ini File_:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_05.png)

* Everything we're putting in here can be deleted later, so we're just using placeholders temporarily.  Fill out the _File Path_, _Section Name_, _Property Name_, and _Property Value_ and hit _OK_:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_06.png)

* It should look like this now:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_07.png)

* Now do the same thing for _Folders_ by right-clicking _Folders_ and selecting _New - Folder_:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_08.png)

* Again, just placeholder info.  All you need to fill out is _Path_ and select _OK_:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_09.png)

* It should look like this now:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_10.png)

* Finally, create a placeholder for _Shortcuts_ by right-clicking on _Shortcuts_ and selecting _New - Shortcut_:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_11.png)

* Fill out _Name_ and _Target Path_ and select _OK_:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_12.png)

* It should look like this now:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_13.png)

* Exit from editing your new group policy now.  The GPO has enough information now to read it in and make changes using GroupPolicyNetworkLocations.

## Create Network Location using GroupPolicyNetworkLocation

* Launch _GroupPolicyNetworkLocations.exe_, you will be prompted to select a policy.  It should be the one you just created, click _OK_:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_14.png)

* You should see the test network location we created manually.  You can delete it now:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_15.png)

* To create a new network location, click _Add Share_, give it a _Share Name_ and _Target Path_ in the pop-up window and click _OK_.  To really take full advantage of this functionality, consider using a DFS Namespace and Share.  This gives you the flexibility to move shares around, replicate to different servers, etc.  This example shows a DFS share, but you can also use any UNC path really:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_16.png)

* You should now see the new _Network Location_ you created, displaying the name it will show up as and the target UNC path.  This is all you need to do if you will just be applying this GPO to the users who need it using the built-in Scoping options and location of the OU where it is linked in Active Directory.  If you want to use Item Level Targeting to allow one GPO to handle multiple mappings depending on the user's security group, see the following steps.

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_17.png)

* Item Level Targeting allows you to have one GPO that does network location mapping for multiple shares, groups, etc.  To target a network location to a particular user group in Active Direction, click the _Add Group_ button, enter the group name in Active Directory, click _Check Names_ and then _OK_.  In this case, the network location will only appear for users who are members of the _IT-Shares_ group in Active Directory:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_18.png)

* It should now look like this:

![](https://github.com/jperryNPS/GroupPolicyNetworkLocations/blob/master/Docs/Getting%20Started/Images/NLGPO_19.png)

* Go to _File _and _Save to Group Policy_ to write the changes out.

## Testing
You can now test your changes by forcing a gpupdate or logging off and back on.  You may need to wait a few minutes, depending on your AD synchronization settings.  When it takes effect, you should now see a folder called whatever you used for your Share Name listed under This PC or My Computer (depending on your OS version).  You'll also see the same folder listed under Network Locations.
