#### How to add a Sound.

To add a Sound to the Soundboard you need to follow 4 Steps.

***

> **1.** Get the Sound.

At first, you need to get the Sound you want to add. The Sound must be a valid wave file (*.wav). As a convention the naming should follow this Pattern: WORD_WORD so the words should be all uppercase and separated with underscores, the Words should describe the sound, duh.

> **2.** Add the Sound to the Resources

When you have the sound, you will need to add it to the Resources in the Project this can easily be done via the integrated Visual Studio Resource Manager. To open the Resource Manager open the "Project" dropdown and select the "[ProjectName] Properties" option. A window should open with multiple side tabs. Select the "Resources" tab and at the top select the "Audio" item. Now you can drag and drop the Sound into the Menu.

> **3.** Generating JSON MetaData.

In order for the Project to properly detect the Sound. You need to add some Metadata to the new Sound. In the Resources Menu, select the "Strings" option. There will be a "SoundDefinition" entry in the Menu. This option contains a Json object which contains an array of "SoundDefinitions". This metadata will be matched with the sound to provide some extra functionality in the app. Here is sample "Sound" object.


```
        {
            "sound": {
                "name": "AW_YEAH_PAPI"
            },
            "info": {
                "VideoLink": "https://www.youtube.com/embed/4npgppVhcQ4",
                "Description": "A Kid gets horny in the Middle of the Match"
            }
        },
```

The "name" property should exactly match the name of the Sound you added in step 1.

The "VideoLink" property should be the URL to the Video where the Sound originated from. The Videolink should be a youtube "embed" URL this means you need to follow this convention: https://www.youtube.com/embed/[video-id]

The "Description" property is just a string with some Comment or just a description of the Sound.

Add the new "Sound JSON" object in the list. The JSON MUST be valid.

> **4.** Recompile.

Hit "Start" ;)