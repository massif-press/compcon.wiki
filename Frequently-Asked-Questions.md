# Table of Contents

* [General FAQs](#general-faqs)
  * [Do I need to pay to make a COMP/CON cloud account?](#do-i-need-to-pay-to-make-a-compcon-cloud-account)
  * [Is COMP/CON available on mobile devices?](#is-compcon-available-on-mobile-devices)
  * [I'm a COMP/CON power user. Is there a faster way to make a new pilot?](#im-a-compcon-power-user-is-there-a-faster-way-to-make-a-new-pilot)
* [Lancer Content Packs (LCPs)](#lancer-content-packs-lcps)
  * [Where do I get the NPC data?](#where-do-i-get-the-npc-data)
  * [How do I add content from Lancer expansions to COMP/CON?](#how-do-i-add-content-from-lancer-expansions-to-compcon)
* [Sharing Pilots](#sharing-pilots)
  * [Via Statblock](#via-statblock)
  * [Via Share Code (COMP/CON v2.3+, requires account)](#via-share-code-compcon-v23-requires-account)
  * [Via File Import](#via-file-import)
  * [Roll20 Import?](#roll20-import)
  * [Via Vault Code (Outdated, COMP/CON v2.2)](#via-vault-code-outdated-compcon-v22)
* [NPC Creation and Encounter Building](#npc-creation-and-encounter-building)
* [Expansion Content (Manna, Exotics, Eidolons, Bonds)](#expansion-content-manna-exotics-eidolons-bonds)
  * [Is the Long Rim Manna system available in COMP/CON?](#is-the-long-rim-manna-system-available-in-compcon)
  * [Are Eidolons available in COMP/CON?](#are-eidolons-available-in-compcon)
  * [Are KTB Bonds available in COMP/CON?](#are-ktb-bonds-available-in-compcon)
  * [How do I add an Exotic Item to my Pilot?](#how-do-i-add-an-exotic-item-to-my-pilot)
  * [What if I'm a GM who wants to control which Exotic items my players can see?](#what-if-im-a-gm-who-wants-to-control-which-exotic-items-my-players-can-see)
* [Homebrew Content](#homebrew-content)
  * [COMP/CON LCP Editor](#compcon-lcp-editor)
  * [Data Structure Documentation](#data-structure-documentation)
  * [I have another question about homebrew!](#i-have-another-question-about-homebrew)

# General FAQs

## Do I need to pay to make a COMP/CON cloud account?
Nope! As of June 1st, 2021 cloud accounts are free to create.

[Back to Table of Contents](#table-of-contents)

## Is COMP/CON available on mobile devices?
COMP/CON can be accessed through most mobile browsers. Although the mobile version has been a secondary focus to the desktop app, you should be able to use compcon.app in landscape mode on most modern tablets, as well as on phones (albeit with more limited features). Expect a more robust tablet mode -- as well as a phone mode -- in the future.

In addition, COMP/CON can be saved as a Progressive Web App to most mobile devices, as well as on desktops with browsers that support PWAs.

[Back to Table of Contents](#table-of-contents)

## I'm a COMP/CON power user. Is there a faster way to make a new pilot?
From COMP/CON's main page, navigate to "Options".  Under "Advanced Options, click "Enable quick pilot creation and level-up."  This will allow you to skip most of the required steps of creating a new pilot.  **This setting is recommended for experienced players only.** New players are recommended to either select a prebuilt template or follow the pilot creation wizard to become more acclimated with the rules.

![image](https://user-images.githubusercontent.com/44978587/163248602-be3c5b65-5eb6-4304-bace-729d19721788.png)

[Back to Table of Contents](#table-of-contents)

# Lancer Content Packs (LCPs)

## Where do I get the NPC data?
We're following the free/paid demarcation of the LANCER corebook, so NPC data is only available to owners of the paid version of the book. 

To get the data file that contains the NPC classes:
1. Purchase the [Lancer Core Rulebook](https://massif-press.itch.io/corebook-pdf) from the itch.io storefront.
    - If you already own the book and are logged in to the associated itch.io account, you should see a "Download" button at the top of the page that will take you to the downloads page for the book. 
    - If you bought Lancer (digital or physical!) and don't have access to this itch.io download, please contact massifpress@gmail.com or ask in the `#lancer-general` channel on the [Pilot NET Discord](https://discord.gg/rwcpzsU).
2. Download the `.lcp` file "LANCER NPC data for COMP/CON".
3. Navigate to compcon.app and **load the NPC data into the app through "Content Manager" -> "Install Content" in the main menu.**

![image](https://user-images.githubusercontent.com/44978587/163249009-0db1d810-d571-4286-a22e-33225bcd74d5.png)

[Back to Table of Contents](#table-of-contents)

## How do I add content from Lancer expansions to COMP/CON?
Official LANCER content can be found on [Massif Press's itch.io page](https://massif-press.itch.io/).  Player-facing LCP content for COMP/CON can be found in the **Download demo** section for any Massif Press publication; GM-facing content (i.e. NPCs) can be purchased alongside the PDF content.  Links to this content (and featured community content) can also be found under "Content Manager" -> "LCP Directory".

![image](https://user-images.githubusercontent.com/44978587/163249168-dac32319-86bd-4ada-b8ce-5e6e27f0ef72.png)

Currently, officially published LANCER content includes:
- [The Long Rim](https://massif-press.itch.io/the-long-rim)
- [No Room for a Wallflower: Act 1](https://massif-press.itch.io/no-room-for-a-wallflower-act-1)
- [The Karrakin Trade Baronies](https://massif-press.itch.io/field-guide-the-karrakin-trade-baronies)
- [Operation Solstice Rain](https://massif-press.itch.io/operation-solstice-rain)
- [Dustgrave](https://massif-press.itch.io/dustgrave)
- [Siren's Song: A Mountain's Remorse](https://massif-press.itch.io/sirens-song)
- [Operation Winter Scar](https://massif-press.itch.io/winter-scar)
- [Shadow of the Wolf](https://massif-press.itch.io/shadow-of-the-wolf)

Again, check the **Download demo** section for player-facing LCP files.

In the COMP/CON main menu, navigate to "Content Manager" -> "Install Content" to install all of these LCPs, similar to the NPC data.

[Back to Table of Contents](#table-of-contents)

# Sharing Pilots

## Via Statblock
1. Navigate to the Pilot Roster. Click on the "Gear" icon for the pilot of which you want a statblock.
2. Click on "Generate Statblock".
3. You can optionally include the pilot's mech, create a compact & mech-focused statblock, or add emojis from the [Pilot NET Discord](https://discord.gg/rwcpzsU).
4. When satisfied, select the contents of the statblock and copy them to your clipboard (ctrl+C or right click -> Copy).

GIF Example from NordicNinja on Pilot NET:

![compcon_buildsummary](https://user-images.githubusercontent.com/44978587/164083034-c96c4131-905b-41be-8a71-e2476af76dec.gif)

[Back to Table of Contents](#table-of-contents)

## Via Share Code (COMP/CON v2.3+, requires account)
If you and another user each have a COMP/CON account, you can share read-only copy of a pilot with that user that tracks your updates as you save them to the cloud.

### Generating a Pilot Share Code
1. Create and log into a COMP/CON account if you haven’t already. 
2. Enter Pilot Management for the Pilot you wish to share. 
3. In the navbar at the bottom of the screen, there should be a `{…}` icon to the right of the navbar’s divider. Click this icon. **NOTE: If you can’t see the icon, try whitelisting `compcon.app` in your Adblocker or similar browser extensions. The space should still be clickable even if the icon is invisible.**

![image](https://user-images.githubusercontent.com/44978587/166488903-2892d504-c731-4d90-91d7-94a685f503cd.png)

4. If this pilot does not yet have a code, click “generate code”. Wait for the code to be generated.

![image](https://user-images.githubusercontent.com/44978587/163881041-1d3abe6f-4631-44a4-80a7-02a62b59d287.png)

5. Once the 6-digit code is generated, copy it and send it to your desired recipients. This code will last for 90 days, after which the code will need to be extended or regenerated to continue use.

![image](https://user-images.githubusercontent.com/44978587/163881617-0db26056-29c9-4b19-82a2-4e9da539b217.png)

### Importing Via Share Code
1. Navigate to the Pilot Roster. 
2. At the bottom of the roster, click the **Import Pilot** button. 

![image](https://user-images.githubusercontent.com/44978587/164068620-e39ce2f8-8b21-46ca-b6f4-67613fee4ea4.png)

3. Select “Import From Code”, then enter the share code you received and click **Search**. 

![image](https://user-images.githubusercontent.com/44978587/163881653-36df434e-8bcf-4dcf-a6bf-466c3157f67b.png)

4. You will have an option to either import the Pilot as an editable copy tied to your account, or as **read-only** remote Pilot tied to the original owner’s account (which will track the owner’s changes to the Pilot). **NOTE: At this time, remote Pilots are only saved LOCALLY and are NOT stored on the cloud. If you use COMP/CON on a different browser or reset your local data, you will need to reimport the remote Pilots.**

![image](https://user-images.githubusercontent.com/44978587/163881730-de33a953-7b75-46ce-b227-3a199df391c8.png)

[Back to Table of Contents](#table-of-contents)

## Via File Import
COMP/CON supports exporting and importing data files for a given pilot.  This method of sharing does **NOT** require a COMP/CON account.

### Exporting a Pilot File
1. Navigate to the Pilot Roster. Click on the "Gear" icon for the pilot you wish to export.
2. Click on "Export Pilot."

![image](https://user-images.githubusercontent.com/44978587/164068176-d5006e33-42f7-408f-885c-9ff3df910961.png)

3. Click on "EXPORT PILOT DATA FILE" to save a `.json` file named after the pilot's callsign.

![image](https://user-images.githubusercontent.com/44978587/164068441-626ccdaf-cbbc-4440-a584-8cee83bc7b9d.png)

### Importing a Pilot File
1. Navigate to the Pilot Roster.  At the bottom of the roster, click "IMPORT PILOT".

![image](https://user-images.githubusercontent.com/44978587/164068620-e39ce2f8-8b21-46ca-b6f4-67613fee4ea4.png)

2. Select “Import From File”, then click the paperclip icon.

![image](https://user-images.githubusercontent.com/44978587/164069008-c671799b-fe1f-4b6f-bb2f-0579e7912746.png)

3. Select the file you wish to import.  **NOTE: Only valid pilot `.json` files will be accepted.**
4. Click the "IMPORT" button that displays after the upload.  

**NOTE: If you already have a pilot with the same unique ID as the pilot you are importing, you will be prompted to instead create a copy of that pilot.**

[Back to Table of Contents](#table-of-contents)

## Roll20 Import?
Roll20 does not support imports from COMP/CON at this time.  For more information, check the `#lancer-vtt` channel on the [Pilot NET Discord](https://discord.gg/rwcpzsU).

[Back to Table of Contents](#table-of-contents)

## FoundryVTT Support
Please refer to the [Lancer for FoundryVTT Wiki](https://github.com/Eranziel/foundryvtt-lancer/wiki) for any questions you may have about sharing pilots to FoundryVTT.

[Back to Table of Contents](#table-of-contents)

## Via Vault Code (Outdated, COMP/CON v2.2)
If you are still using the [old version of COMP/CON (v2.2.38)](https://compcon-old.netlify.app/#/), follow these steps:
1. Double check that both you and your GM are using the same LCP versions for any content your pilot uses. 
2. Have both yourself and your GM create and log into a COMP/CON account.
3. Navigate to the Pilot Roster in List view. Ensure your pilots are saved to the cloud by clicking the Cloud Save icon in the top navbar.
4. Click the “Options” gear for the pilot you want to share, and select “COMP/CON Vault Record”.
5. Copy the pilot code and share it with your GM.
6. Have your GM “Add New Pilot” and select “Vault Import”. Have them paste your Vault Code into the prompt and import.
7. Verify that the pilot on your GM’s side has a Checked Cloud icon, indicating that the pilot belongs to another user. 

With the Vault system, your GM pulls your pilot’s saved changes from the cloud whenever they sync their COMP/CON app. If there are discrepancies, make sure that you saved your changes to the vault before your GM syncs!

[Back to Table of Contents](#table-of-contents)

# NPC Creation and Encounter Building
For a video guide on how to use the COMP/CON Encounter Toolkit, please check out [this video](https://www.youtube.com/watch?v=yt2G5sZoEB4). 

[Back to Table of Contents](#table-of-contents)

# Expansion Content  (Manna, Exotics, Eidolons, Bonds)

## Is the Long Rim Manna system available in COMP/CON?
Not at this time, though it can be approximated by adding Pilot Reserves (under a pilot's Narrative Profile) and selecting from the Pilot Bonuses tab, while tracking manna in under pilot notes.

![image](https://user-images.githubusercontent.com/44978587/163247301-436a9ffc-b9c2-427d-a5e2-ff1d19e8fe83.png)

[Back to Table of Contents](#table-of-contents)

## Are Eidolons available in COMP/CON?
Not currently, though they are planned to be incorporated in a future NPC update.

[Back to Table of Contents](#table-of-contents)

## Are KTB Bonds available in COMP/CON?
They are! Please make sure to be on COMP/CON version 2.3 and above, then install the Karrakin Trade Baronies LCP. If Bonds are not showing up, try **uninstalling and reinstalling** the KTB LCP. 

**NOTE: Toggling the LCP off and on is simply hiding and showing the content. It is _NOT_ the same as uninstalling and reinstalling the LCP.**

If you are having trouble updating COMP/CON to version 2.3+, please refer to the relevant [[troubleshooting page|Troubleshooting-Issues#compcon-is-stuck-on-an-older-version-than-230-how-do-i-update-to-the-latest-version]] for instructions on how to update.

[Back to Table of Contents](#table-of-contents)

## How do I add an Exotic Item to my Pilot?
1. Install the LCP with the Exotic equipment you want (e.g. Lancer Wallflower Data for Wallflower Exotics).
2. On COMP/CON's main page, click on **OPTIONS**.  Within the Options menu, under **ADVANCED OPTIONS**, enable "Show Exotic items in the Compendium".

![image](https://user-images.githubusercontent.com/44978587/163247990-978d5bd5-bac7-48ab-9144-66edba4bb43d.png)

3. Open your pilot's sheet, and navigate to **TACTICAL PROFILE**.  Under the **SPECIAL EQUIPMENT** section, click on "ADD EXOTIC EQUIPMENT" and equip the desired Exotic just as any other piece of equipment.

![image](https://user-images.githubusercontent.com/44978587/163248189-fa7bab99-c026-4345-9072-52ee440cad8b.png)

[Back to Table of Contents](#table-of-contents)

## What if I'm a GM who wants to control which Exotic items my players can see?
Exotic items are currently managed on the players' side.  If the honor system isn't an option for your table, the only way to limit the available Exotic items would be to create and share a custom LCP that only includes the gear to which the players should have access.  A new custom LCP would be necessary every time the players unlock a new Exotic.

[Back to Table of Contents](#table-of-contents)

# Homebrew Content

## COMP/CON LCP Editor
There is currently an [experimental LCP editor](https://cc-lcp-editor.netlify.app/) that can kickstart LCP creation.  It is still feature-incomplete, but can create a baseline LCP that can be tweaked further by hand.  For more info about the editor, please check the [cc-lcp-editor repository](https://github.com/massif-press/cc-lcp-editor).

[Back to Table of Contents](#table-of-contents)

## Data Structure Documentation
The [lancer-data repository](https://github.com/massif-press/lancer-data/tree/master/lib) documents the structure of data used by COMP/CON.  It also houses the player-facing content from the Lancer Core Rulebook, for ample examples of the structure at work.

[Back to Table of Contents](#table-of-contents)

### Older COMP/CON Versions
If, for whatever reason, you wish to create an LCP for a version of COMP/CON older than December 24, 2020, you can follow the outdated LCP documentation [[here|Homebrew Content Packs (Outdated)]].

[Back to Table of Contents](#table-of-contents)

## I have another question about homebrew!
Please make sure that it's not answered by the wiki article linked above - if it isn't, ask in the `#compcon-homebrew` channel on the [Pilot NET Discord](https://discord.gg/rwcpzsU).

[Back to Table of Contents](#table-of-contents) 