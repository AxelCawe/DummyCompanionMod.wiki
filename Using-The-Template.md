This guide will show you on how to create your own companion mods using the ready-made template. This tutorial is made for beginner modders in mind. For the advanced modders, you will realize that some information is omitted.

# Preparations
1. First download the template from nexusmods.
2. Extract the zip file to your preferable directory. It is NOT recommended to extract to Bannerlord's Module folder if this is your first time modding!!!
3. It is recommended to use a text editor that supports xml. Otherwise, Window's Notepad works fine too.
    * Recommended XML Editors
        1. Notepad++
        2. Visual Studio (Also used for general modding in Bannerlord)

# Setting up the mod
## SubModule
Firstly open SubModule.xml in the template folder.

![image](https://user-images.githubusercontent.com/119555523/209420273-f0256439-2842-40b0-b2e8-d3c8d0e591f1.png)

We will need to change some values of the XML files to your preferences. Your mod should not be named "Dummy Companion Mod" after all hehe.
Change the following accordingly:
* `<Name value="Dummy Companion Mod" />` to `<Name value="YOUR MOD NAME" />`

* `<Id value="DummyCompanionMod" />` to ` <Id value="YOUR_MOD_ID" />`
    * [Note: Your mod ID must always be unique and different from other mods! And please AVOID using spacing, replace space with "_" if you need to.]

After changing the above values, let's take a look at the XmlNode in the SubModule.xml

![image](https://user-images.githubusercontent.com/119555523/209420872-153cd607-f0ae-4de2-91c2-f1395eef30b6.png)

To explain the below line of xml node:
```
<XmlName id="NPCCharacters" path="spcompanion" />
```
* id="NPCCharacters"  => This will represent what the xml is for. In this case, it adds NPCCharacters which consists of NPCCharacter nodes which is our companion template.
* path="spcompanion"  => This is the file path directory. `ModuleData/spcompanion.xml`
Likewise for 
```
<XmlName id="SPCultures" path="edit_spcultures"/>
```
* id="SPCultures"  => Although the file is not a XML file, it is an XSLT file that targets SPCultures from the game's own XML files.
* path="edit_spcultures"  =>  This is the file path directory. `ModuleData/edit_spcultures.xslt`

And for 
```
<XmlName id="GameText" path="cc_wanderer_strings"/>
```
* id="GameText"  => This will represent what the xml is for. In this case, it adds GameText which adds strings/text of what our companions will say during encounter.
* path="wanderer_strings"  =>  This is the file path directory. `ModuleData/wanderer_strings.xml`

For the above values, we will not be touching them in this tutorial. However do note that if you had changed the file name of spcompanions.xml, edit_spcultures.xml or , you will need to adjust the "path"!

# Creation of Companions
## SPCompanion.xml
Now here comes the main part - designing our companions!

Firstly, open up spcompanion.xml in ModuleData folder.

![image](https://user-images.githubusercontent.com/119555523/209420969-15f0cfdf-531d-4087-a4de-6ce9374c835c.png)

You will see an already-made dummy companion template for you. You will just need to change a few values!

![image](https://user-images.githubusercontent.com/119555523/209421178-3352bb87-080a-40cf-b55e-25fd1ddc5651.png)

First, we will be looking at the NPCCharacter node parameters first:

![image](https://user-images.githubusercontent.com/119555523/209421182-42059c37-2715-489f-9726-508e927a9ec1.png)

Change the following accordingly:
* `id="dummycompanionmod_thedummy"` to `id="a_very_unique_companion_id"`
    * [Notes: Please change "a_very_unique_companion_id" to an id that is going to be relevant to your companion. What I will suggest for the id naming convention is: "modname_companionname" like the above image.]
* `name="{HERO.FIRSTNAME} the Dummy"` to `name="Any Name`
    * [Notes: {HERO.FIRSTNAME} will be replaced in-game with the character's name. For eg. "Slayer {HERO.FIRSTNAME}" may become "Slayer Derthert".
* `age="32"` to `age="Companion Default Age"`
    * [Notes: Not really important, but good to have. Sets your companion age. If the companion should be 18 years old, it should be `age="18"`]
* `voice="ironic"` to any of the following:
    * `voice="curt"`
    * `voice="earnest"`
    * `voice="ironic"`
    * `voice="softspoken"`
    * [Notes: This sets the character's voice type]
* `culture="Culture.vlandia"` to any of the following:
    * `culture="Culture.vlandia`
    * `culture="Culture.aserai`
    * `culture="Culture.sturgia`
    * `culture="Culture.khuzait`
    * `culture="Culture.empire`
    * `culture="Culture.battania`
    * [Notes: This sets the character's culture]
* `default_group="Ranged"` not required to change as it will be overriden, but good to change to identify the templates in the future.
    * `default_group="Infantry"`
    * `default_group="Ranged"`
    * `default_group="Cavalry"`
* `is_template="true"` should NOT be changed as this tells the game that this character is a template. We will need this template to spawn wanderers/companions.
* `is_hero="false"` should NOT be changed as this tells the game that this character is not a unique character. This is a template for other wanderers to spawn after all.
* `occupation="wanderer"` should NOT be changed as this tells the game that the character that spawns from this template is a wanderer/companion

Next, we will be looking at the body properties of the character and how they should look like. 

![image](https://user-images.githubusercontent.com/119555523/209430741-a4a1588f-cdab-4670-97fb-eb5905e20791.png)
You can change how the character looks by using one of the game's templates or by creating your own body properties.

If you want to use one of the game's body property templates, please read "Using game's templates to set body properties"
If you want to design how your character should look like, please read "Using your own body properties"

### Using game's templates to set body properties
Open up your game directory and use the following file directory to go this xml file:
```
\Modules\SandBoxCore\ModuleData\sandboxcore_bodyproperties.xml
```
![image](https://user-images.githubusercontent.com/119555523/209430858-c1efe007-f787-43db-b8c9-93e9fe0edafe.png)

In the opened file, you will a list of body property templates that you can use. I will be using this template from the above xml file:
```
<BodyProperty id="fighter_vlandia">
```
so my companion's template xml should look like this 

![image](https://user-images.githubusercontent.com/119555523/209430970-f6050ab7-7541-4a77-8171-ee65dd68651b.png)

Once done, you may skip "Using your own body properties" and continue from "Setting Skills"

### Using your own body properties
First, replace
```
<face>
  <face_key_template value="BodyProperty.fighter_vlandia" />
</face>
```
with
```
<face>
  <BodyProperties version="4"
    age="20.57"
    weight="0.3164"
    build="0.2485"
    key="00052008000000010070030000001603003300110010200000000001010000000144501304010000000000000000000000000000000000000000000010880000" />
  <BodyPropertiesMax version="4"
    age="21.94"
    weight="0.9923"
    build="0.7052"
    key="0010F80FC000370FFFFFEFEFFEEFFF7EEEFFFFFFFEF7EFFEFFFFFFFFFEFFFFFF07CBF0780CFFFFEF000000000000000000000000000000000000000061809105" />
</face>
```
To explain what we are doing, we are basically creating custom body properties without the use of a template. If you had noticed, we have a BodyProperties node and BodyPropertiesMax node. They are basically minimum and maximum values respectively that the body can randomize so that you will not have "clones" if both wanderers use the same template.

Your companion xml should have look like this:

![image](https://user-images.githubusercontent.com/119555523/209431446-67ec6d9c-41b8-4847-a4e2-1c1f03c6180c.png)

    
