## Via Statblock
1. Navigate to the Pilot Roster. Click on the "Gear" icon for the pilot of which you want a statblock.
2. Click on "Generate Statblock".
3. You can optionally include the pilot's mech, create a compact & mech-focused statblock, or add emojis from the Pilot NET Discord.
4. When satisfied, select the contents of the statblock and copy them to your clipboard (ctrl+C or right click -> Copy).

GIF Example from NordicNinja on Pilot NET:

![compcon_buildsummary](https://user-images.githubusercontent.com/44978587/164083034-c96c4131-905b-41be-8a71-e2476af76dec.gif)


## Via Share Code (COMP/CON v2.3+, requires account)
If you and another user each have a COMP/CON account, you can share read-only copy of a pilot with that user that tracks your updates as you save them to the cloud.

### Generating a Pilot Share Code
1. Create and log into a COMP/CON account if you haven’t already. 
2. Enter Pilot Management for the Pilot you wish to share. 
3. In the navbar at the bottom of the screen, there should be an curved arrow icon to the right of the navbar’s divider. Click the arrow icon. **NOTE: If you can’t see the icon, try whitelisting `compcon.app` in your Adblocker or similar browser extensions. The space should still be clickable even if the icon is invisible.**

![image](https://user-images.githubusercontent.com/44978587/163881008-f1e6f157-9a6d-408c-ad5f-493d49702497.png)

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

## Roll20 Import?
The importer on Roll20's side is not available yet.  For more information, check the \#lancer-vtt channel on the Pilot NET Discord.

## FoundryVTT Support
Please refer to the [Lancer for FoundryVTT Wiki](https://github.com/Eranziel/foundryvtt-lancer/wiki) for any questions you may have about sharing pilots to FoundryVTT. 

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

