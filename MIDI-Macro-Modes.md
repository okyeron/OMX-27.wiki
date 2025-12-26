### MIDI Macro Modes <a name="mimacromodes"></a>

Midi macro modes are specialized Midi controller modes designed to be used with specific hardware that can be controlled via Midi. 

If a midi macro is selected, you can double click the AUX key to enter the midi macro mode, and double click the AUX key to exit the macro mode.

Midi macro modes send control midi commands on the Midi Macro channel, which is `M-CH` in the parameters.

Macro modes are supported in the MI and DRUM modes. 


#### M8 Macro Mode

From MI Mode, be sure `M8` is selected from the `MCRO` parameter and then double click the AUX button to enter Macro Mode.

`M-CH` should be set to the same value as the Control Map Channel in the M8 MIDI settings screen. Default is set to channel 10.  

Double click the AUX button again to exit Macro Mode.

The M8 macro mode has two pages, which change what the Keys do.

* Mute Solo Page:

The bottom row of keys correspond to mutes (orange) and solos (red). The top "black keys" are as follows:  

```
Orange - release all mutes  
Lime - go to mixer screen  
Cyan - snapshot load/paste *   
Magenta - snapshot save/enter selection mode *  
Red - release all solos  
Yellow - waveform display  
Blue - play  
```
<img src="images/omx27_m8macro.png" alt="omx27_m8_macro_mode" width="1045" height="425" />

When M8 is selected from the `MCRO` parameter - potentiometers send on the `M-CH` MIDI channel in both regular keyboard mode and in the macro mode. However, notes played on keys send on the currently selected `CH` MIDI channel.

**Notes:**
* M8 must be on the Mixer view for snapshots.  
* Snapshot Load uses the M8 key combo [SHIFT]+[OPTION]. On any view with a grid (song, chain, phrase, table, etc.) this key enters selection mode.  
* Snapshot Save uses the M8 key combo [SHIFT]+[EDIT]. On any view with a grid this key pastes the copied contents from selection mode.  

* Control Page:

This page lets you navigate the M8 using the keys on the device instead of the keys on the M8.

Top Key 1 and Bottoms Keys 1-3: These correspond to the directional arrow keys. 

Top Key 4: Option Key
Top Key 5: Edit Key
Bottom Key 6: Shift Key
Bottom Key 7: Play Key

The right half of the Keyboard is a 1-octave midi keyboard that sends notes on the same midi channel as when not in macro mode. 

#### Norns Macro Mode

The Norns macro mode gives you the ability to control the Monome Norns using the OMX-27. In this mode, you can control the three buttons and three encoders using the OMX-27. This is useful if your norns is not located close by and you would like to control it.

Find the `MCRO` parameter in the menu and select `NRN` to enable the Norns Macro mode. 

Double click the AUX button to enter Macro Mode. Double click the AUX button again to exit Macro Mode.

##### Norns Setup
In order for this to work, you will need to setup the [qremote mod](#https://llllllll.co/t/qremote/57549) on your norns. 

Obtain the mod here: https://llllllll.co/t/qremote/57549

or install in Maiden
`;install https://github.com/Quixotic7/qremote`

Enable the mod in the mod menu of norns, connect your OMX-27 to the norns and restart. The easiest way to connect the OMX-27 is to simply use a USB port on the norns. 

The qremote mod will default to using midi channel 10. If you are using defaults, make sure your OMX-27 Macro Channel `M-Chan` is set to 10. 

Use the default configuration for encoders and buttons:

The default cc’s for the encoders are 58, 62, & 63

The default cc’s for the buttons are 85, 87, & 88

You can change these in the parameter menu. Or edit the script to change the defaults.


##### Norns Buttons
These act the same as if pressing the buttons on the Norns.
- **[Top 3] B1**
- **[Bot 4] B2**
- **[Bot 5] B3**

##### Norns Encoders
Use the OMX-27 Encoder to control one of the Norn's encoders. Since the OMX-27 only has one encoder, shortcut keys are used to determine which encoder will be controlled.
- **[Top 5] Enc 1**
- **[Bot 6] Enc 2**
- **[Bot 7] Enc 3**

##### Norns Navigation
The keys of the OMX-27 are used to emulate up/down left/right keys useful for menu navigation. These work by controlling encoder 1 or encoder 2, sending one tick either clockwise or counter-clockwise. 
- **[Top 1] Up**
- **[Bot 1] Left**
- **[Bot 2] Down**
- **[Bot 3] Right**


#### Deluge Macro Mode

The latest Deluge Community Firmware has added a new feature called Midi-Follow. 

https://github.com/SynthstromAudible/DelugeFirmware/blob/community/docs/features/midi_follow_mode.md

This mode provides default CC mappings to control many of the synth parameters with a midi controller and to be able to play the active instrument without needing to midi learn everything. 

This Macro Mode provides parameter banks to control every available parameter on the Deluge using the 5 pots of the OMX-27. The Deluge will also send back the values of the parameters to the OMX-27 which will update the values in each bank on the OMX-27. This will only work if you are connected via USB as the OMX-27 does not have TRS Midi-in. Values are updated when changing them from the gold knobs, or from edit view, when entering a clip view, or when changing a synth or kit.

##### Deluge Setup

Download and install the latest Deluge Nightly Firmware: https://github.com/SynthstromAudible/DelugeFirmware/releases . This Midi-Follow feature is not included in the 1.0.1 release. There is also a new beta build released which should have the feature, but it is not confirmed. 

To install the FW, place the `.bin` file on your sd card, ensuring there are no other `.bin` files. Carefully reinsert the SD Card in the Deluge, if it is misangled it can fall into the device. Turn on the Deluge while holding the shift key. 

Hold Shift + Click the main Select Knob, find Midi, click the Select Knob, find "MIDI-FOLLOW", click the select Knob, find "CHANNEL", click the select Knob, set each channel to something, I recommend channel 10. Also from the "MIDI-FOLLOW" level, select "FEEDBACK" and set the channel to 10 as well. 

For further help see https://github.com/SynthstromAudible/DelugeFirmware/blob/community/docs/features/midi_follow_mode.md 

##### OMX Setup

Find the `MCRO` parameter in the menu and select `DEL` to enable the Deluge Macro mode. Change Macro Channel `M-CH` to 10 or whatever you set your Deluge to.

Double click the AUX button to enter Macro Mode. Double click the AUX button again to exit Macro Mode.

##### KEYS & LEDS
The keyboard is split into two halves. 

The right octave of the keyboard works the same as the midi keyboard from MI Mode and will inherit it's settings. 

The left half of the keyboard is dedicated to selecting different banks of parameters. 

Some keys will have multiple banks assigned to them, to access the other banks, click the key a second time. 

- **[Top 1] Env 1**
- **[Top 2] Env 2**
- **[Top 3] LPF**
- **[Top 4] HPF**
- **[Top 5] EQ**
- **[Bot 1] Master**
- **[Bot 2] OSC 1**
- **[Bot 2] FM 1** : Click the key a second time
- **[Bot 3] OSC 2**
- **[Bot 3] FM 2** : Click the key a second time
- **[Bot 4] LFO Delay Reverb**
- **[Bot 4] ModFX** : Click the key a second time
- **[Bot 5] Distortion Noise**
- **[Bot 6] Arp Sidechain**
- **[Bot 7] Custom 1** : Bank of 5 parameters you can midi learn to whatever
- **[Bot 7] Custom 2** : Click the key a second time

##### KEYS & LEDS - AUX Button Held

###### Select a parameter
This will select a parameter. If you click the encoder to enter edit mode the encoder can be used to change the value without needing to pickup the pot. 
- **[Top 1] Param 1**
- **[Top 2] Param 2**
- **[Top 3] Param 3**
- **[Top 4] Param 4**
- **[Top 5] Param 5**


###### Change octave
This effects the keyboard on the right half.
- **[Bot 1] Octave Down**
- **[Bot 2] Octave Up**

###### Lock the AUX View
This locks the AUX view, allowing you to use the AUX shortcuts without holding down the AUX key. To unlock, use the AUX button again or press the lock AUX key. 
- **[Bot 4] Lock AUX**

###### Revert Values
This will revert the values of the current bank to their previous state. The previous state is saved whenever the bank is changed, or when the values are updated from incoming Midi from the Deluge. This is fun to play with with the effects, crank up the bitcrush, delay, or reverb temporally, then press this button to revert it back to what it previously was. 
- **[Bot 8] Revert Bank**


##### POT Pickups
Depending on which bank is selected, the OMX-27 will send out different CC's for each of the 5 potentiometers. When a change is detected on a pot, the screen will update to show the name of the current bank, parameter, and value that is being sent. 

In the MI and Drum modes, the pot values that are sent jump to the current position of the pot. In the Deluge Macro, you will need to pickup the value before it is sent. The small triangle on the screen represents the current raw value of the pot, the horizontal bar represents the value for that parameter. You will need to turn the knob left or right to pickup the value. 

The Deluge can also be setup to pickup, however this macro will work best if the Deluge is set to jump. 

##### Encoder
The encoder can be used to send out values without needing it to be picked up. To edit a parameter, click the encoder, then turn. There is not currently a visual representation to provide feedback for this. If you click the encoder again, you can scroll to change which parameter in the bank to control. You can also use the AUX shortcuts to quickly jump to parameters, or lightly wiggle a knob. 
