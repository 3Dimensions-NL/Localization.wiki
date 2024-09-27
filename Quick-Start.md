# 1 Import the package
Use the Unity package manager to import the package from GitHub with te following url:
**https://github.com/3Dimensions-NL/Localization.git**

![PackageUrl](https://github.com/user-attachments/assets/a4888626-eb31-4865-9de1-afb6e7caae95)

> **Note:**
>
> *If Unity gives the error that it cannot find a Git executable, install one from here: https://git-scm.com/downloads and close (yes also from the taskbar) the Unity editor and Unity Hub.
> Restart Unity and everything should be fine.*

# 2 Import the samples
The samples contain important starter files for your localization and some examples of how you can use the package.
Go to the samples tab in the Unity Package Manager to import the samples.

![Samples](https://github.com/user-attachments/assets/63a98565-806e-4077-8c4b-84d7f2bd0243)

You can find the folder here: **Assets/Samples/3Dimensions Localization/(version number)/Sample assets**

# 3 Creating localization languages
In the samples folder under **Localizations** you will find to premade 'Language Objects'.

![Languages](https://github.com/user-attachments/assets/ceef4721-c4be-4233-9a85-963d1f55b83f)

These are scriptable objects that define the available languages in your project.
Every Language Object needs a corresponding Flag and a list of locales (f.e. en-US for United States English, but also en-UK for United Kingdom)

You can make new ones simply by duplicating one of these and renaming them and filling the needed data.

![LanguageObject](https://github.com/user-attachments/assets/6fa187cf-e626-4463-881b-e3e2733e75f7)

* Flags can be downloaded from **[Wikipedia](https://en.wikipedia.org/wiki/List_of_national_flags_of_sovereign_states)**
* SAP created a list of locales and can be found **[here](https://help.sap.com/docs/SAP_BUSINESSOBJECTS_BUSINESS_INTELLIGENCE_PLATFORM/09382741061c40a989fae01e61d54202/46758c5e6e041014910aba7db0e91070.html)**

# 4 Creating Translation Assets
Translations can be three things (for now):
* A string
* A sprite (image)
* A audio clip

In a Unity Project window, navigate to a folder where you want to store your translations.

Rightclick somewhere in the project window and navigate to **Create > 3Dimensions > Localization**

Select the translation asset type you want to create (string, sprite or audio clip) and name it to something logical.

![Creation menu](https://github.com/user-attachments/assets/69e042f4-2bf6-4a38-a2b5-78d10f6f2391)

Now select your newly created Translation Asset and add some translation info.

![Translation](https://github.com/user-attachments/assets/e4c487b0-b534-42ca-a9f0-51fa39272bf5)

# 5 Adding a Translation Asset to a object
On the GameObject you want to translate, Click the "Add Component" button in the inspector and add the **TranslationComponent**.

This is a generic component that can translate other Unity components.
Compatible components are:
* UnityEngine.UI.Image object (sprite)
* TextMeshPro text object (string)
* TextMeshPro Input Field (string)
* Legacy Text object (string)
* UnityEngine.AudioClipt (audio clip)

> We are planning to add more, but these are the most used ones for now. Let us know which components you want to see supported.

Alright, drag n drop your Translation Asset created in step 4 into the **Translation Asset slot** on the component.

To preview the translation, click the **Apply Translation button** or the **Switch Translation button**
This way you can check if the used text is not to large for certain UI elements for example.

![TranslationComponent](https://github.com/user-attachments/assets/c2837032-e387-48da-bd36-92fe7feb3aea)

# 6 Add the LocalizationManager prefab
The Localization Manager is used to setup all the Translation Components.

![LocalizationManager](https://github.com/user-attachments/assets/a46ed079-cb11-4fe2-afc8-c1f033fd3555)

When an application is first started it will try to set the language based on the locale of the device it is running on. 
It also handles the changing to other languages and stores the player selected default language in player prefs of the device.

You can find the prefab in the samples folder under Prefabs.
**Add the prefab to the first scene that is loaded** to work directly from the start. The prefab will be persistent through the applications lifetime.

# 7 Add the Language Select Button
Why localizing a project and not give the players the option to change to a different language?!
Add the Prefab **LanguageSelectButton** in your settings page (or wherever you want).
You can off course style it the way you want.

![LanguageSelectButton](https://github.com/user-attachments/assets/6cd6676c-abe5-4d42-8733-697d06a7d0ed)

# The Localization Editor window
We also added an editor window if you want to change multiple translations at once.
The window is found in the top menu under: **3Dimensions > Localization > Localization Editor**

![LocalizationEditor](https://github.com/user-attachments/assets/41063744-febf-46f8-880f-1b49769ce9b0)

When you open it for the first time, you will get the question to specify a folder for your translations.
After that, all new translation (created by the editor window) will be stored in this folder.
You can change te folder at any time you want, but remember that the editor window will only load translations present in that folder.

Another neat feature is that you can export or import csv files to create or update translations in bulk.
The csv needs to be (off course) in the right format. The easiest way is to create a few string translations assets and export the file to see the csv structure.

Unfortunately this does not work for sprites or audio clips... duh!

# That are the basics!
Alright, you can now create a localized unity project!