Welcome to the FiveEMS wiki!

The stretcher menu is designed to toggle off/on vehicle extras, as well as open and close doors, to do this match up components listed below. also compatible with multiple stretchers. Stretcher is designed to attach vehicle bonnet to vehicle bonnet, so with this concept you can add a bonnet dummy to any vehicle to make it transport capable with this script.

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

# install
Rename the file folders to ``FiveEMS`` it must be called this or it wont work!!! your new html ui menu 

**Frequently Asked Questions**
1. Is there a tutorial ? yes #fiveems-videos 

2. My F7 or E menu doesn't come up...? The resource folder must be named FiveEMS to work, you cant name it anything else.!!!!

3. Still how do i use it? open Menu with F7 and /or walk up to compatible vehicle, delete object, props, with fold bed option.

script will put closet ped or player on stretcher for rp, updated 1.5 FiveEMS Premium you can load and unload players into helicopters

4. why are there two versions? I had intended on throwing out the legacy version, but i decided to offer it free and provide an updated Premium Menu with better functionality. 

5. Can i test i before i buy it? Yes you can, all vehicles and scripts are on my FivePD Server for testing. 
