This page will attempt to cover everything needed to get CSI users familiar with how to use the Auto-mapping, Learn Mode, and Remap Window features in CSI. The page will first cover some basics, assuming you already have support files for your surface, but goes into more detail so you can setup these features with any surface, even if support files don't exist.

# Auto-Mapping
When auto-mapping is enabled, and CSI comes across an FX it does not have an FX.zon for, simply activating that FX will cause CSI to auto-map that FX to your surface. FX parameters will be mapped out to the defined widgets (from the SurfaceFXLayout and FXLayouts zone) in order. This process is particularly useful with smaller FX and has the benefit of being immediate.

To enable auto-mapping, you need:

1. [SurfaceFXLayout Zone](https://github.com/GeoffAWaddington/CSI30Wiki/wiki/FX-Mapping:-Automapping,-Learn-Mode,-and-Remap-Window#surfacefxlayout-zone) file (more on this below)
2. [FXLayouts Zone](https://github.com/GeoffAWaddington/CSI30Wiki/wiki/FX-Mapping:-Automapping,-Learn-Mode,-and-Remap-Window#fxlayouts-zone) file
3. Either the [ToggleAutoFocusedFXMapping](https://github.com/GeoffAWaddington/CSI30Wiki/wiki/FX-Parameter-Mapping-Actions#toggleautofxmapping-toggleautofocusedfxmapping) or [ToggleAutoFXMapping](https://github.com/GeoffAWaddington/CSI30Wiki/wiki/FX-Parameter-Mapping-Actions#toggleautofxmapping-toggleautofocusedfxmapping) actions enabled (the former will auto-map focused FX, the latter will auto-map FX when manually activated from an FX Menu zone)


# How to Use Learn Mode
Learn Mode is an easy to use way to map FX and instruments and works like many MIDI learn systems in plugins. Basically, you move a control on the plugin, move a control on your surface, and now they're linked. The high-level process is:

1. Press the GoAssociatedZone LearnFXParams button on your surface
2. Focus the FX in Reaper
3. Move an FXParam in Reaper with your mouse
4. Touch a control on the surface - now they're linked
5. Repeat steps 3 and 4
6. When you run out of controls, latch your modifier and learn the modified set of controls
7. If you need to delete an assignment because you messed up or change your mind just touch the control on your surface, then press the EraseLastTouchedControl button
8. When done, press the SaveLearnedFXParams button

That's literally it! You should now be able to go in and activate and use your newly created fx.zon like any other.

# Remap Window (RemapAutoZone)
CSI 3.0.6 introduced the Remap window for manually editing auto-mapped and Learned FX mappings.

```
Zone "Buttons"
    Busses                      RemapAutoZone
```
With the FX active on your surface, trigger the RemapAutoZone action -- e.g. press Busses                      

A new window will appear.

You can directly edit the FX alias at the top.

The auto generated Zone lines appear in a list box.

Click to select an item.

Press the Edit button to go into more advanced options.

To reorder the item you can press the U and D buttons. You can also drag outside the list box to reorder -- you cannot drag inside the list box due to some list box limitations. If you are on a Mac, you can also use the keyboard left/right arrow keys.

Press Save to apply the changes.


# How to Setup/Create Zone Files for Auto-Mapping and Learn
Auto-mapping and Learn require some zone files setup to provide CSI instructions as to how your surface behaves and how you'd like the mappings to work by default. CSI Support Files for the included surfaces should include the appropriate zone files already, however, if you're setting up a different surface or want to edit the mappings/behavior, you should keep reading.

## SurfaceFXLayout Zone
A SurfaceFXLayout.zon file is the first requirement for auto-mapping and Learn mode. This zone type dictates the available widgets for FX mapping, the default widget for automapping (whether a fader or a rotary), which displays they will be assigned to, and more.

Let's begin with a typical SurfaceFXLayout for an MCU-style device with Rotary, Rotary Push, and Fader widgets along with 2 displays. If you want auto-mapping to put the FXParams on the Rotary encoders by default, your SurfaceFXLayout.zon would look like this (notice we're defining the default RingStyle as dot in the Rotary line): 
```
Zone SurfaceFXLayout
    Rotary FXParam RingStyle=Dot
    DisplayUpper FixedTextDisplay
    DisplayLower FXParamValueDisplay    
ZoneEnd

#WidgetTypes Rotary RotaryPush Fader
#RingStyles Dot Fill BoostCut Spread
#DisplayRows DisplayUpper DisplayLower
```

If you wanted to put the FX parameters on the fader by default, we'd make changes to the default mapping in the SurfaceFXLayout.zon as shown below (notice we also changed the order in the #WidgetTypes line): 
```
Zone SurfaceFXLayout
    Fader FXParam
    DisplayUpper FixedTextDisplay
    DisplayLower FXParamValueDisplay    
ZoneEnd

#WidgetTypes Fader RotaryPush Rotary
#RingStyles Dot Fill BoostCut Spread
#DisplayRows DisplayUpper DisplayLower
```

Let's say you didn't want to use RotaryPush as your buttons in FX zones, you wanted to use the Select buttons instead, that would look like this...
```
Zone SurfaceFXLayout
    Fader FXParam
    DisplayUpper FixedTextDisplay
    DisplayLower FXParamValueDisplay    
ZoneEnd

#WidgetTypes Fader Select Rotary
#RingStyles Dot Fill BoostCut Spread
#DisplayRows DisplayUpper DisplayLower
```

## FXLayouts Zone
The next requirement is an FXLayouts zone. This zone is leveraged for auto-mapping and also by the Learn Mode and Remap window.

This provides a second set of instructions to CSI about which modifier mappings to allow (if any), how many cell-rows the surface has (example: the Mackie C4 has 4 rows: A, B, C, D), and how many channels.

In the FXLayouts examples shown below, the first set of quotes in each line represents the modifiers you want to use in the zone files (first block has empty quotes to represent: unmodified). The second set of quotes in each line represents the rows (if any). The number represents the number of channels/cells (all the examples below use 8 channel surfaces as they are the most common, but in a FaderPort16, the number would be 16).

Here is what an FXLayouts zone for an MCU-style surface would look like. This file uses Shift, Option, Control, Alt, Shift+Option, Shift+Control, Shift+Alt modifier combinations. Other modifier combinations would not work unless added to this zone. You can add as many combination as you'd like.
```
Zone FXLayouts
     "" "" 8
     "Shift" "" 8
     "Option" "" 8
     "Control" "" 8
     "Alt" "" 8
     "Shift+Option" 8
     "Shift+Control" "" 8
     "Shift+Alt" "" 8
ZoneEnd
```

Here's what an FXLayouts zone would look like in a surface with 4 rows (A, B, C, D) like a Mackie C4, but in this case, we want to reverse map them so the D row (top left) gets mapped first. This example only uses Shift, Control, Alt modifiers with no combinations (but additional combinations could be added).
```
Zone FXLayouts
    "" "D" 8
    "" "C" 8
    "" "B" 8
    "" "A" 8
    
    "Shift" "D" 8
    "Shift" "C" 8
    "Shift" "B" 8
    "Shift" "A" 8
    
    "Option" "D" 8
    "Option" "C" 8
    "Option" "B" 8
    "Option" "A" 8
    
    "Control" "D" 8
    "Control" "C" 8
    "Control" "B" 8
    "Control" "A" 8
    
    "Alt" "D" 8
    "Alt" "C" 8
    "Alt" "B" 8
    "Alt" "A" 8
ZoneEnd
```

## LearnFXParams
For Learn Mode to work, you will need a LearnFXParams zone. This zone has 3 specific actions that only work within this zone type: CheckForExistingLearnZone, SaveLearnedFXparams, and EraseLastTouchedControl. Assign these to buttons on your surface. The LearnFXParams zone will span across multiple surfaces (example an MCU and an Extender) however, you will need to have the LearnFXParams zone with a Save action on all surfaces you intend to map.

CheckForExistingLearnZone will check to see if a Learned FX zone already exists for the plugin you are mapping and allow you to resume and/or edit that existing mapping. Editing the mapping in the Remap window will prevent it from working again in Learn Mode. As will manually editing the fx.zon file and reordering widgets. 

SaveLearnedFXParams will write the FX.zon file and take you back to the Home zone. 

EraseLastTouchedControl allows you to move a control, then delete the FXParam assigned to that control for editing. 
```
Zone LearnFXParams
    OnZoneActivation	CheckForExistingLearnZone

    ChanStrip           SaveLearnedFXParams
    Function            EraseLastTouchedControl
    
ZoneEnd
```

## Entering Learn Mode
Nowe we just need a button to activate the Learn mode.
```
Zone Buttons

        Track               GoAssociatedZone LearnFXParams
...
ZoneEnd
```

## Add LearnFXParams to Your Home.zon as an AssociatedZone
Don't forget to add LearnFXParams as an AssociatedZone in your home.zon. 
```
Zone Home
        IncludedZones
            Buttons
            SelectedTrackSend
            SelectedTrackReceive 
            SelectedTrackFXMenu          
        IncludedZonesEnd
        AssociatedZones
            LearnFXParams
        AssociatedZonesEnd
ZoneEnd
```