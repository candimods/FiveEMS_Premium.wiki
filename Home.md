Welcome to the FiveEMS wiki!

menu is designed to toggle off/on vehicle extras, as well as open and close doors, to do this match up components listed below. also compatible with multiple stretchers. Stretcher is designed to attach vehicle bonnet to vehicle bonnet, so with this concept you can add a bonnet dummy to any vehicle to make it transport capable with this script.

positioning of the stretcher in the ambulance can be adjust by moving the bonnet dummy up or down or left or right, or subsequently editing the config.lua placement. 

when you open the compartment doors, the side and load lights turn on.
unable to tie this to opening of the back doors due to autofix issues when activating vehicle extras

# Ambulance Vehicle Components:
YOU MUST SET UP EXTRAS BELOW, OR
THEY WILL CONFLICT WITH SCRIPT 
OPTIONS. HOWEVER IF YOU WANT SOMETHING TO OPEN TIE IT TO EXTRA_9. EXAMPLE would be more doors or parts you want to display. 

* Extra_1: -- null --
* Extra_2:  -- null --
* Extra_9 - compartment doors open
* Extra ten - compartment doors closed
* Extra_11 - loading lights
* Extra_12  - scene lights 

set up rear door for boot on left and cargodoor on the right


Your vehicle doesn't have to have the Stryker power load system to work with this script, no worries, just add dummy bonnet to the rear compartment where you want the stretcher to attach to. 
this scripts attaches the stretcher to the vehicle bonnet. so you can still load and unload patients from any ambulance. If you find that the stretcher is too high or too low easiest way to adjust this is by moving the bonnet dummy down or upon the Y axis.

vehicle Modders should set up vehicle Collison's in zmod as normal ensure all cols work and glass breaks. 

# Adding more Stretchers and Props
you can add more stretchers now in the config.lua and in the items you can list and add props and new stretchers as they come out to your server.

# Adding More Animations

**References:** 

1. [https://docs.fivem.net/docs/game-references/controls/](https://docs.fivem.net/docs/game-references/controls/)
2. [https://wiki.gtanet.work/index.php?title=Animations](https://wiki.gtanet.work/index.php?title=Animations)


when adding new animations, you wiil need to set that position of the player on the stretcher some animations positions vary, this will only work on a flat object, so all the stretchers are flat, and you can adjust the X, Y, Z coords in the tagline of the animation. 

# Coming Soon Updates...
Revive commands for A.I. and Players in 5M MP

# Prop Spawning 
Hoping to add prop spawning and emote to this thing, until then I have been using dpemotes 
https://forum.cfx.re/t/dpemotes-1-7-390-emotes-walkingstyles-keybinding-dances-expressions-and-shared-emotes/843105/111

for this [https://www.gta5-mods.com/misc/medical-prop-lucas-cpr-device](https://www.gta5-mods.com/misc/medical-prop-lucas-cpr-device)
and medical props [https://www.gta5-mods.com/misc/ems-medical-props](https://www.gta5-mods.com/misc/ems-medical-props)

on ESX Servers just edit the items.sql to add more props to your inventory management system. 

# deletetent
1. This was requested by patron subscribers. 
type /deletetent in the chat to delete the tent. 

# F7 menu :new:
**HTML based Menu for Non ESX Servers Only**
1. spawn all compatible stretchers
2. spawn props 
3. or spawn vehicles 
edit the UI location and 
keys in the config.lua

To edit menu location client/main.lua
line 356 & 387 and colors in css

`align = 'top-left',`

`That can be changed to : `
`left / top-left / top / top-right / right / bottom-right / bottom / bottom-left / center`
`And if nothing pleases you, you can change the css manually`

<b>Adding more props in the config.lua</b>

You can add any prop or vehicle you want to the F7 menu, like this 
  `{hash = `prop_gazebo_02`,  label = 'Blue Tent', type = 'prop', item = 'stretcher7', remove = 1}`

<b>Edits key bindings</b>
edit Controls keys in the config.lua

# Menu whitelist
In version 1.6b you can now whitelist menu options via config.lua. 

```lua
Config.WhiteList = {
[‘ip:127.0.0.1’] = false,
[‘licence:123’] = false,
[‘xbl:123’] = false,
[‘live:123’] = false,
[‘discord:123’] = false,
[‘steam:staff1’] = true,
[‘steam:staff2’] = true,
[‘steam:steamhex’] = true,
}
```
to get these ids you can use txadmin

**Frequently Asked Questions**
1. Is there a tutorial ? yes #fiveems-videos 

2. My F7 or E menu doesn't come up...? The resource folder must be named FiveEMS to work, you cant name it anything else.!!!!

3. Still how do i use it? open Menu with F7 and /or walk up to compatible vehicle, delete object, props, with fold bed option.

script will put closet ped or player on stretcher for rp, updated 1.5 FiveEMS Premium you can load and unload players into helicopters

4. why are there two versions? I had intended on throwing out the legacy version, but i decided to offer it free and provide an updated Premium Menu with better functionality. 

5. Can i test i before i buy it? Yes you can, all vehicles and scripts are on my FivePD Server for testing. 

# Stretcher Menu
Allows you to toggle on/off extras on the stretcher it is setup for the main stretcher, with the following menu options 
To return items to your inventory select FOLD BED in the menu, this will return any close objects to your inventory
` Walking up to a compaitble stretchers displays the following UI options`

1. Longboard
2. Scoop Stretcher 
3. EKG Monitor 
4. IV Pole
5. Lucas3
6. Scoop
7. Lay flat
8. Lay still
9. sit on left side
10. sit on right side
11. CPR convulsions  animation
12. Get out of bed
13. Fold Bed 

# Vehicle UI
` Walking up to a compaitble vehicles displays the following HUD options`

1. toggle compartment doors open/close and scene lights
2. extend poweload
3. stow stretcher
4. opwn/close rear doors 

transport players to the hospital for authenthic roleplay.  

edit the controls in the config.lua

Old version requires warmenu, this version does not

# ESX inventory management 
compaibility was added by contributing dev
more stretchers and prop spawining ability added, Only works in ESX

For ESX Server you must remove the UI folder edit the FxManifest.lua to reflect this, 
as adding items.sql to your database will allow players to pull these new EMS items 
from there inventory and return it. 

This mod is othercompatible with all other server bases and is a standalone script otherwise not
dependent on using the inventory management system. 

ESX Features Preview
https://youtu.be/lNZhb-iV0ak

# Included Stretchers:
`abiility to have more than one compatible stretcher`

1. Stryker M1 Stretcher 
2. Stryker M1 Coroner Stretcher :new:
3. Ferno Stretcher - buggy
4. Ferno Coroner Stretcher - buggy 
5. Coronavirus Stretcher 
6. Rugged MX Pro Stretcher - buggy 
7. Basket Stretcher :new:

# Props Spawning
1. Hazmat Tent Set up -  prop_ld_binbag_01
WIP looks like this https://www.youtube.com/watch?v=gHTuxDsa438
2. Blue small tent for smaller operations
3. For Medical Props use Dp emotees download here 
https://forum.cfx.re/t/dpemotes-1-7-390-emotes-walkingstyles-keybinding-dances-expressions-and-shared-emotes/843105/111

https://forum.cfx.re/t/dpemotes-1-7-390-emotes-walkingstyles-keybinding-dances-expressions-and-shared-emotes/843105/111
# Delete Tent  Chat Commands
/delbluetent
/delhaztent

# Interaction with Game A.I. Peds
1. You dan place AI peds on the stretchers, by stepping back and making sure the AI ped is closer to the strether than you are, open the E interaction menu, and select lay back, the AI ped will attach to the stretcher.
2. Only AI peds who are Alive will attach correctly, deead peds attach weird as showed in the Video, unbale to fix this, you should prob heal the ped or freeze an A.I ped for it to work as intended. 

# Interaction with other Players (FiveM MP)
1. Other players can place themselves on the stretcher!!
2. EMS cannot place a Player on the stretcher, only the other Player can put themselves on the stretcher.

# Using DpEmotes 
to spawn EKG Monitor, Medical bags

Press U to pass out Animation 
`/e backpack - puts on lucas backpack
/e breif3 - EKG Monitor in right hand
/e suitcase - Medical bag in right hand

only have one animation per player at a time. player can carry the stretcher with the medical bags on back.`

# Compatible vehicles:
Check out the wiki page for more information on how to make your mod compatible
https://github.com/candimods/stretchermod/wiki

1. 2020 Rambulance
2. 2020 Ford F450 Ambulance
3. EMS John Deer Gator & Trailer *
4. E450 Ambulance
5. https://www.lcpdfr.com/downloads/gta5mods/vehiclemodels/26170-2015-2016-ford-f450-superduty-single-cab-ambulance-als-11/
-  more compaibility to be added later

Helo Pictured in Screenshots is made by medic909 get it here ==>> https://discord.gg/FqXmby86Fy

# EMS Gator and CoTrailer
1. Please use a comparable script to attach the gator to the trailer, or it will fly offf when you drive away
Here is an example https://forum.cfx.re/t/release-c-vehicle-attachment-and-tow-resource/1808658

# Custom EUP Clothing
FiveEMS EUP Clothing by Novo get it here https://discord.gg/cGGnRpw


# Install 
Get latest releass in relasses tab, development under main branch
1. Drag and Drop <p color='red'>FiveEMS</p> folder fo your resources folder, rename or make sure the folder is named <p color='red'>FiveEMS</p>
<B>FOLDER MUST BE NAMED FiveEMS or it wont work!!!</B>
2. edit the config.lua and  (v1.6 & later) add perms. Add The License Key you were sent via email. Only One License per individual, similar to keymaster. Servers in need of more than one keys please make a support ticket.

`**Install for ESX Servers** remove UI folder and the entries in fxmanifest.lua, load the items.sql and the items can now be pulled from players item inventory and returned.`

3. add start` FiveEMS `to your server.cfg
Please remove any previous versions of this script
4. Press ```F7``` to open menu, edit controls in config.lua 
5. walk up to any compatible vehicle or stretcher to get a menu display option.
 enjoy! 

follow for updates!!!
for support and compatible ambulances and stretchers please visit https://discord.io/candimods


# CandiMods Terms and Conditions 
OPEN FOR COLLABOARTION WITH OTHER VEHICLE AND SCRIPT DEVS, ONLY A GOOD TEAM CAN GET THIS MOD FINISHED.
SUBMIT A PULL REQUEST OR ISSUE TO GET COLLAB.

Candi Mods Terms and Conditions For Public Mods >> you may use my models in fivem or SP, 
you are NOT allowed to rip, re upload, redistribute, or repackage this modification. you
are not allowed to upload this file and claim it as your own on any site, server, local, 
drives, cloud drives, or otherwise.  you are NOT allowed to UNLOCK the vehicles files. texture 
devs may link to public downloads only. Exceptions apply to script developers who use 
EMS Medical Props mods as part of there Script. Note you may not receive updates. 
its good to just link to the original download. Please credit the authors of this mod 
where appropriate on your website, blog, or download. 

FiveEMS Terms and Conditions    Do not share the drive links they are unique to you  , you may use the FiveEMS Premium and Legacy versions in 5M, on your server or  you are a trusted member of a server ad wish to share or donte the file, you are responsible for the files. You may not resale, they may not resale, you may collaborate in this discord only. You may use on your stream and take screenshot and video showcases, link to my server here, you are not allowed to upload this file and claim it as your own on any site, server, local, drives, cloud drives, or otherwise.
Every owner must have @FiveEMS Premium User tag for Premium Version or @FiveEMS User tag for Legacy Version  to utilize this mod, its your license, removal of the tag or leaving the server suspends your access to this pack.  if you need help  post in the channels below for assistance.   DO NOT LEAK OR SHARE YOUR FILES WITH ANYONE CONTACT AN ADMIN IF YOU NEED HELP OF HAVE ANY QUESTIONS For help #support or #🚒-safd-general.  Users of the legacy free edition must abide by the same rules.  [ex. you can only get support or help from someone with the same tags as you. ]

Other Developers may link to the original github, they may no repackage, post or claim this mod as their own, credit the authors and link to the mod.

The is a wiki page on github which explains how to make your ambulance compatible with this mod.

You are not allowed to upload this file and claim it as your own on any site, server, local, drives, cloud drives, or otherwise.  you are NOT allowed to UNLOCK this file. texture devs may link to public downloads only