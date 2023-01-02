This guide will show you on how to create your own companion mods using the ready-made template. This tutorial is made for beginner modders in mind. For the advanced modders, you will realize that some information is omitted. This guide will NOT include on how to add localizations, which means the mod created will not be translation-friendly. Please refer to other guides or seek help if you really need to add localization.

# Preparations
1. First download the template from nexusmods.
2. Extract the folder inside the zip file to your preferable directory. It is NOT recommended to extract to Bannerlord's Module folder if this is your first time modding!!! 
3. It is recommended to use a text editor that supports xml. Otherwise, Window's Notepad works fine too.
    * Recommended XML Editors
        1. Notepad++
        2. Visual Studio (Also used for general modding in Bannerlord)

# Setting up the mod
## SubModule
Firstly open SubModule.xml in the template folder.

![image](https://user-images.githubusercontent.com/119555523/209441744-22f1987e-e459-47a8-918d-ebe8a6df2527.png)

We will need to change some values of the XML files to your preferences. Your mod should not be named "Dummy Companion Mod" after all hehe.
Change the following accordingly:
* `<Name value="Dummy Companion Mod" />` to `<Name value="YOUR MOD NAME" />`

* `<Id value="DummyCompanionMod" />` to ` <Id value="YOUR_MOD_ID" />`
    * [Note: Your mod ID must always be unique and different from other mods! And please AVOID using spacing, replace space with "_" if you need to.]

* `<Version value="v1.0.0" />` to `<Version value="vX.X.X" />` where X is a number.
    * [Note: You do not need to change the value for now. But you should update the version number whenever you make changes so that your users can keep track.]

After changing the above values, let's take a look at the XmlNodes in SubModule.xml

![image](https://user-images.githubusercontent.com/119555523/209441770-82ac729a-b51a-44b5-99f6-5560f6a032dc.png)

To explain the different lines of the XmlName nodes:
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

For the above values, we will not be touching them in this tutorial. However do note that if you had changed the file name of spcompanions.xml, edit_spcultures.xml or wanderer_strings.xml, you will need to adjust the "path"!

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
    * [Notes: Please change "a_very_unique_companion_id" to an id that is going to be relevant to your companion. What I will suggest for the id naming convention is "modname_companionname" like the above image.]
* `name="{HERO.FIRSTNAME} the Dummy"` to `name="Any Name`
    * [Notes: {HERO.FIRSTNAME} will be replaced in-game with the character's name. For eg. "Slayer {HERO.FIRSTNAME}" may become "Slayer Derthert".
* `age="32"`
    * [Sets your companion age. If the companion should be minimally 18 years old, it should be `age="18"`]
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
* `default_group="Ranged"` is not required to change as it will be overriden, but it is still good to change so as to identify the templates in the future.
    * `default_group="Infantry"`
    * `default_group="Ranged"`
    * `default_group="Cavalry"`
* `is_template="true"` should NOT be changed as this tells the game that this character is a template. We will need this template to spawn wanderers/companions.
* `is_hero="false"` should NOT be changed as this tells the game that this character is not a unique character. This is a template for other wanderers to spawn after all.
* `occupation="wanderer"` should NOT be changed as this tells the game that the character that spawns from this template is a wanderer/companion

## Setting Body Properties

Next, we will be looking at the body properties of the character and how they should look like. 

![image](https://user-images.githubusercontent.com/119555523/209430741-a4a1588f-cdab-4670-97fb-eb5905e20791.png)

You can change how the character looks by using one of the game's templates or by creating your own body properties.

If you want to use one of the game's body property templates, please read "Using game's templates to set body properties".
If you want to design how your character should look like, please read "Using your own body properties".

### Using game's templates to set body properties
Open up your game directory and use the following file directory to go this xml file:
```
{GAME_FOLDER}\Modules\SandBoxCore\ModuleData\sandboxcore_bodyproperties.xml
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
[Skip if you are using game's templates for body properties]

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

Values that you should take note of:
* `age="20.57"`
    * Age must be above or equal to 18 to prevent issues in the game.
    * The age value in BodyProperties is the minimum age whereas the age value in BodyPropertiesMax is the maximum age.
    * Does not affect the age of the wanderers!
* `weight="0.3164"`
    * Weight must be a float (number with decimal point) between 0 and 1.
    * Weight determines how fat a character is.
    * The weight value in BodyProperties is the minimum weight whereas the weight value in BodyPropertiesMax is the maximum weight.
* `build="0.7052"`
    * Build must be float (number with a decimal point) between 0 and 1.
    * Build determines how muscular a character is.
    * The build value in BodyProperties is the minimum build whereas the build value BodyPropertiesMax is the maximum build.
* `key="XXX"` is basically the face template.

With the above knowledge, open up the game and click on Sandbox/New Campaign until you are at the character creation menu.

![image](https://user-images.githubusercontent.com/119555523/209434130-c009ae7a-b257-43d0-9370-5b7ddd846556.png)
Finish designing your character and then press Ctrl + C on your keyboard to copy the body properties. Open a new notepad/text editor and paste. You will see something similar to this:
```
<BodyProperties version="4" age="87.49" weight="0.3978" build="0.5"  key="00137C0D8000165286D649896B75A37594CD68379F6167292A27C87C8A284DC70977669A0789678400000000000000000000000000000000000000003EFC2100"  />
```

You can edit the values in "age", "weight", "build" and copy the "key" over to both the original BodyProperties and BodyPropertiesMax in your companion XML. It should look something like this:

![image](https://user-images.githubusercontent.com/119555523/209442043-e9298345-b7b2-43c0-8151-64a842d8bc27.png)

^ Do note that the values for your age, weight, build and key does not need to be the same as the picture. The key in BodyProperties and BodyPropertiesMax should be different from each other! (Create 2 different faces in the character editor)

And that's it!

## Setting Skills
You can set the skills of companions/wanderers that are spawned from your template.

![image](https://user-images.githubusercontent.com/119555523/209434781-2b222843-3370-49ae-b2df-319bf404da64.png)

Simply change the numbers to whatever you want. Ensure that you do not give a negative number! Values must be above or equal to 0.

For example, if I want the companion/wanderer to have 300 bow skill. It should look something like this:
```
<skill id="Bow" value="300"/>
```

## Setting Traits
You can set the traits of companions/wanderers that are spawned from your template.

![image](https://user-images.githubusercontent.com/119555523/209434853-8df095e7-4e45-40a1-bc76-1c500932e82b.png)

You can change the value="X" of the following, where "X" is the value:
* `<Trait id="Calculating" value="X"/>`
    * If value is...
        * "-2" - Hotheaded
        * "-1" - Impulsive
        * "0" - Neutral
        * "1" - Calculating
        * "2" - Cerebral
* `<Trait id="Generosity" value="X"/>`
    * If value is...
        * "-2" - Sadistic
        * "-1" - Cruel
        * "0" - Neutral
        * "1" - Merciful
        * "2" - Compassionate
* `<Trait id="Honor" value="X"/>`
    * If value is...
        * "-2" - Deceitful
        * "-1" - Devious
        * "0" - Neutral
        * "1" - Honest
        * "2" - Honorable
* `<Trait id="Valor" value="X"/>`
    * If value is...
        * "-2" - Very cautious
        * "-1" - Cautious
        * "0" - Neutral
        * "1" - Daring
        * "2" - Munificent
* `<Trait id="Mercy" value="X"/>`
    * If value is...
        * "-2" - Tightfisted
        * "-1" - Closefisted
        * "0" - Neutral
        * "1" - Generous
        * "2" - Compassionate


Please do not assign a value that is not provided above, otherwise the game may have issues understanding your template.
If done correctly, it should look something like this:

![image](https://user-images.githubusercontent.com/119555523/209435107-774626a0-ff10-4eca-8738-2a1d7587c62d.png)

## Setting Equipment
You will notice that whenever you encounter a wanderer in taverns, they already have a combat equipment set and a civilian equipment set. This is what "Setting Equipment" will teach you on. There are 3 options for you, use existing equipment templates, create a custom equipment roster, or both. Read "Setting Equipment using templates" for equipment templates, and "Setting Equipment using custom equipment rosters" for custom equipment rosters. Once you are done with setting the equipment, you can move on to "Adding Template Into The Game's List".

### Setting Equipment using templates
In spcompanions.xml, we are using equipment templates that are from the base game:

![image](https://user-images.githubusercontent.com/119555523/209435304-e74d0437-e66b-4889-b28f-ecc17ccba1b4.png)

You will notice that we have 3 equipment sets, and 1 of them is a civilian equipment set (`civilian="true"`). The other 2 equipment sets are used as combat equipment sets. 

Wondering why there are more than 1 combat equipment sets? The answer is so that the companions/wanderers that spawns using this template can randomly choose 1 of the provided combat equipment sets to spawn with. This feature exists so that all companions/wanderers that uses this template will not have the exact same equipment sets. This feature also applies to civilian equipment sets.

You can find the list of the game's equipment sets in the following file:
```
{GAME_FOLDER}\Modules\SandBoxCore\ModuleData\sandboxcore_equipment_sets.xml
```

![image](https://user-images.githubusercontent.com/119555523/209436210-194dc3da-ff87-4ebd-9ed3-8be6b0f2fd6f.png)


Important thing to take note: The EquipmentSet in your spcompanions.xml is DIFFERENT from the EquipmentSet in sandboxcore_equipment_sets.xml. The EquipmentSet in your spcompanions.xml represents an EquipmentRoster template, whereas the EquipmentSet in sandboxcore_equipment_sets.xml represents a group of equipment that the companion/wanderer can spawn with. Thanks TW for making it confusing...

Second thing to take note: Each EquipmentRoster may have more than 1 EquipmentSet. Each EquipmentRoster will contain `<EquipmentSet>` (group of equipment that companion/wanderer can spawn with) and 1 of them will be randomly chosen if there are more than 1 `<EquipmentSet>` in an EquipmentRoster. The logic of which `<EquipmentSet>` is used is as follows:
```
0. Choose 1 Random Equipment Set(Equipment Template)
1. Choose 1 Random <EquipmentRoster> from the Equipment Set(Equipment Template)
2. Choose 1 Random combat <EquipmentSet>(Group Of Equipment) in the chosen <EquipmentRoster>
3. Choose 1 Random civilian <EquipmentSet>(Group Of Equipment) in the chosen <EquipmentRoster>
4. Companion/Wanderer will use that combat <EquipmentSet>(Group Of Equipment) and civilian <EquipmentSet>(Group Of Equipment)
```

After choosing the equipment template(s), just copy and paste the id. For example, if I want this equipment roster template:
```
<EquipmentRoster id="npc_companion_equipment_template_vlandia"
```
, I will just add the following into spcompanions.xml:
```
<EquipmentSet id="npc_companion_equipment_template_vlandia" />
```
And if the equipment set should be used as a civilian equipment set, add `civilian="true"` such that it looks like this:
```
<EquipmentSet id="npc_companion_equipment_template_vlandia" civilian="true" />
```

Once you are done, your xml should look like this:
![image](https://user-images.githubusercontent.com/119555523/209436429-9cce0e18-41dc-47b1-8902-b79d8f691b00.png)

### Setting Equipment using custom equipment rosters

Before we continue, take note of the following few things:
1. The starting equipment of the companion/wanderer will directly affect the price for the player to hire him/her.
2. Every companion/wanderer can have multiple equipment rosters so that companions/wanderers spawned from the same template can have different variants of equipment.
3. An EquipmentRoster is basically a group of equipment that a character can spawn with.

In the `<Equipment>` node, we will directly be removing the `<EquipmentSet>` nodes and add EquipmentRosters instead:

![image](https://user-images.githubusercontent.com/119555523/209436718-961a6f00-1160-494f-91dd-3e41feb16f69.png)

The above image is a sample EquipmentRoster with 3 EquipmentSets(group of equipment), 2 of them are civilian sets while 1 of them is a combat set. This means that every wanderer/companion spawned using this template will have 2 variants of civilian sets while they all will have same combat set. It's good to have multiple EquipmentSets for both civilian and combat so that the chances of companions/wanderers having the same equipment will be minimized.

As it is a hassle to look and visualize for the different equipment that we want and get its ID, we will be using [Troop Designer Continued](https://www.nexusmods.com/mountandblade2bannerlord/mods/4901) to generate EquipmentRosters for ourselves. Please download the mod "Troop Designer Continued". If you do not want to use the mod, unfortunately you will have to search through the game files yourself, which I will not recommend for beginner modders.

After downloading and enabling "Troop Designer Continued", it is recommended that you disable all other mods in the launcher (except mods that add equipment if you want to use the mod's equipment for your companion/wanderer template)
Once you have loaded the game with "Troop Designer Continued" downloaded and enabled, you should see a Troop Designer button in the main menu!

![image](https://user-images.githubusercontent.com/119555523/209437272-f3868b1f-f838-45ee-bd6b-a2886d302cbf.png)
Click on it and you should see this: 

![image](https://user-images.githubusercontent.com/119555523/209437456-a1a0b3c8-20db-4f0a-8750-00bcc5ed565e.png)

At the top, you should see this. Click on the Battle Outfit button to set combat equipment sets first.

![image](https://user-images.githubusercontent.com/119555523/209437652-7b310b26-a4e7-4e61-90b0-da57dd2060d0.png)

Just simply drag & drop the equipment you want as an equipment set, then click on "Add Equipment Set". **[IMPORTANT]** If you are using equipment from mods, please keep track of which mods the equipment comes from!

![image](https://user-images.githubusercontent.com/119555523/209437515-8a8c1c98-a412-4bdb-a553-690603cfc242.png)

After pressing the button, you can add another another equipment set by dragging & dropping the equipment again before clicking the "Add Equipment Set" button again. Do this as many times as you want (the number of equipment sets you want).

Afterwards, let's start working on the civilian equipment sets. Click on the civilian button.

![image](https://user-images.githubusercontent.com/119555523/209437681-e2d2fceb-d76d-4d9b-a78a-7edcd8a0d332.png)

Do the same thing as what you did for combat equipment sets. Add as many civilian equipment sets until you are satisfied.

Once you are done adding all the equipment sets, click on the "Output Character" button below

![image](https://user-images.githubusercontent.com/119555523/209437730-94a6fff9-19e9-44ab-8817-14e3581e4fa1.png)

You can IGNORE EVERYTHING and just press "Output" button.

![image](https://user-images.githubusercontent.com/119555523/209437747-151db7e7-37c4-46fd-9e8d-0db6db6d9fc8.png)

Once you are done, we will retrieve the XML file the mod generated. Go to the "Troop Designer Continued" mod folder in your game folder. The mod folder should be in:
```
{GAME_FOLDER}\Modules
```
Open up the mod folder and open up the "ModuleData" folder. You should see a "output_characters.xml" file.

![image](https://user-images.githubusercontent.com/119555523/209437825-0dc7db34-98a8-4a8a-bd2d-230f302b59f2.png)

Open the file and copy the `<Equipments>` node.

![image](https://user-images.githubusercontent.com/119555523/209437855-6d3de121-26ec-4e7b-ab42-51ceade3facd.png)

Paste what you copied to replace the `<Equipments>` node in spcompanions.xml.

![image](https://user-images.githubusercontent.com/119555523/209437902-19bb09ff-3e5e-4fb2-b326-6ec4ccbd90e5.png)

## What if I want to add more companions/wanderers?

Simply copy your existing `<NPCCharacter>` node,

![image](https://user-images.githubusercontent.com/119555523/209438014-af15b6c7-dd4a-41d2-82a1-c2faba253808.png)

and paste it under the `<NPCCharacters>` node.

![image](https://user-images.githubusercontent.com/119555523/209438096-70308718-b41c-4114-9d67-e0d99b2d48d6.png)

Afterwards, modify the 2nd `<NPCCharacter>` node from there.

# Adding Template Into The Game's List

Now that you have created a companion/wanderer template, it's time to add it into a list so that the game knows whether it should use this template to spawn a companion/wanderer.

Open up `edit_spcultures.xslt` in the template folder.

![image](https://user-images.githubusercontent.com/119555523/209438165-2bbfc55a-305a-42a4-963e-9112fa9f688c.png)

You should see this:

![image](https://user-images.githubusercontent.com/119555523/209438178-eceda49e-a654-42ec-8e2f-03a674c1e4d5.png)

But what you should be focusing on is this:

![image](https://user-images.githubusercontent.com/119555523/209438211-8599f8bf-8970-48f5-a41f-432263108f29.png)

Image with description for reference:
![image](https://user-images.githubusercontent.com/119555523/209438259-69c38b9d-2638-48ca-80a2-4217a1a922ee.png)
The "NPCCharacter.dummycompanionmod_thedummy" is the id of the template we are adding. The naming convention will be:
```
NPCCharacter.your_companion_template_id
```

You can find your companion/wanderer template id in your spcompanion.xml which you edited earlier:

![image](https://user-images.githubusercontent.com/119555523/209438382-6e4ad3eb-7893-4825-bd18-139790a7f1d0.png)

## What if I have more than 1 companion/wanderer templates that belongs to the SAME culture?
Just add a new line here and change the id of your other companion/wanderer

![image](https://user-images.githubusercontent.com/119555523/209438447-cab36719-2305-456f-b4e9-4aa9e50b4427.png)

## What if I have more than 1 companion/wanderer templates that belongs to a DIFFERENT culture?
Just copy and paste from the existing vlandia node and paste it:

![image](https://user-images.githubusercontent.com/119555523/209438507-5549145a-9fc2-47d3-8e9b-ac49b73d8401.png)

In `<xsl:template match="Culture[@id='empire']/notable_and_wanderer_templates">`, depending on your needs, you can replace `'empire'` with:
* 'aserai'
* 'vlandia'
* 'sturgia'
* 'khuzait'
* 'empire'
* 'battania'

Afterwards, remember to replace "your_second_companion_id" in `<template name="NPCCharacter.your_second_companion_id" />` with your companion id.

# Add Dialogs For Your Companion
Open up `wanderer_strings.xml` in your templates folder.

![image](https://user-images.githubusercontent.com/119555523/209439128-9490e8c7-38f2-4bbf-b8d4-fbb25d42b161.png)

You should see this:

![image](https://user-images.githubusercontent.com/119555523/209439851-46497efa-3822-40fb-b290-7850b0615881.png)
Take note that for every companion, you will need 8 different `<string>` nodes.

First, change every text of "dummycompanionmod_thedummy" to the id of your companion.
To explain the nodes of different id:
* prebackstory - The first dialog when you ask the wanderer to share his background.
* backstory_a - The continued dialog after prebackstory
* backstory_b - The continued dialog after backstory_a
* backstory_c - The continued dialog after backstory_b
* response_1 - The first option the player can reply after backstory_c
* response_2 - The second option the player can reply after backstory_c
* generic_backstory - If you had encountered a wanderer of a template, and then met a new wanderer of the same template, instead of sharing his prebackstory, he will share the generic_backstory instead.

With the above knowledge in mind, adjust the `text=""` to whatever the dialog should be!

# Finishing up the mod
You are almost done with your mod. If you had added equipment/templates from other mods, please add their mod ids as a dependency in your SubModule.xml.

![image](https://user-images.githubusercontent.com/119555523/209441664-403d0716-b075-4edc-8ae7-c5387232940d.png)

Now all you need to is copy & paste the mod folder into bannerlord's modules folder.

Ensure that your file directories are formatted correctly. Directly under your mod folder should be a SubModule.xml and a ModuleData folder:

![image](https://user-images.githubusercontent.com/119555523/209441366-9e6c388e-f97f-4b20-bfe5-bf9bdf2e3a93.png)

# Testing the mod

You will need a mod that spawns companions to easily test whether your companions are in game. I will suggest my mod [More Companions For My Taverns](https://www.nexusmods.com/mountandblade2bannerlord/mods/4862) or [Inns For My Villages](https://www.nexusmods.com/mountandblade2bannerlord/mods/4888).
Both mods spawn wanderers in taverns or inns respectively. 

Open up the mod options and press the button for Refresh Wanderers. Your game will freeze for a short while while the game spawns companions for you.

![image](https://user-images.githubusercontent.com/119555523/209440832-fb08b1de-2d34-4332-ba06-3b2cc5e81f40.png)
Once done, close the mod options and open up the N-cyclopedia by pressing the N key. Try to search for companions by their generic names. For example, this template companions' name will be "{HERO.FIRSTNAME} the Dummy". I will search using "Dummy".

Note that you may need to save and reload the game for them to appear on the encyclopedia!

![image](https://user-images.githubusercontent.com/119555523/209441271-9f9cab9d-2962-45cf-bdbc-db98db293bff.png)
You can then get their locations and find them in the taverns. 