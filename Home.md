# Valkyrie Descent Mission Template
This is a mission template for creating [Descent: Journeys in the Dark (Second Edition)](https://descent2e.fandom.com) missions in the [valkyrie](https://github.com/NPBruce/valkyrie/wiki) mission creation tool.

If you want to create a campaign with multiple missions please check the [Valkyrie Descent Campaign Template](https://github.com/Quantumrunner/ValkyrieDescentCampaignTemplate) instead.

## Basic Valkyrie Information

For basic information how to create content for Valkyrie please check the [Valkyrie Wiki](https://github.com/NPBruce/valkyrie/wiki) or [this](https://www.youtube.com/watch?v=9X4OnSGBMlU&list=PLgmcMsrBEt8lA67zaVoUvi4wym-7vZYH_) video series.

# How to use the template
1. To use the template you need to download it and copy the `DescentMissionTemplate`-folder to `C:\Users{YourUsername}\AppData\Roaming\Valkyrie\D2E\Editor`.
2. Afterwards you need to select the available languages for your scenario by editing the following lines in `quest.ini` just add or remove the languages you plan to enable for you scenario:

```
[QuestText]
Localization.English.txt
Localization.German.txt
Localization.Spanish.txt
```

and set the default language accordingly:
e.g. 
`defaultlanguage=German` for German default language or 
`defaultlanguage=spanish` for Spanish default language or 


3. Afterwards rename the folder to a name of your choice. **This is important for publishing the template later.**
4. Then all template files will appear in the template Valkyrie "Quest Editor"-menu (see image below).

![](./Images/QuestEditor.png)



## Road to legend mission setup

At the page [[Mission Setup|Mission Setup]] you can find descriptions how a the setup of a _"Road to legend"_-like Descent mission normaly works.

## Template Events
At the page [[Events|Events]] you can find descriptions for all events of the template.
