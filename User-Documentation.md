
# Startup

Hold **Track** on start-up to mount the content filesystem as a USB drive. System lights turn green. If lights turn blue, disconnection was detected and OP-Z will boot to playable mode.

Hold **Screen** on start-up to mount the update filesystem as a USB drive. .zfw files (provided by TE) dropped in the root directory will be flashed to firmware on disconnection. In this mode, hold **Track** to cause number lights to flash out current firmware version. 

Hold **Project** on start-up to disable writing of data to projects for current session. Track light will be red when project is held during session. Note that presets can be still be written/overwritten.

When plugged into USB, rightmost track light glows green to indicate charging. Hold **Screen** to display charge level via track LEDs.

# Track selection

Most parts of the interface are determined by the selected Track. Tracks are listed below in left to right order:

<table>
<tr><th>Track</th><th>Group</th><th>Sequencable?</th><th>Type</th></tr>
<tr><td>Kick</td><td>Drum</td><td>Yes</td><td>Sound</td></tr>
<tr><td>Snare</td><td>Drum</td><td>Yes</td><td>Sound</td></tr>
<tr><td>Percussion</td><td>Drum</td><td>Yes</td><td>Sound</td></tr>
<tr><td>Sample</td><td>Drum</td><td>Yes</td><td>Sound</td></tr>
<tr><td>Bass</td><td>Synth</td><td>Yes</td><td>Sound</td></tr>
<tr><td>Lead</td><td>Synth</td><td>Yes</td><td>Sound</td></tr>
<tr><td>Arp</td><td>Synth</td><td>Yes</td><td>Sound</td></tr>
<tr><td>Chord</td><td>Synth</td><td>Yes</td><td>Sound</td></tr>
<tr><td>FX1</td><td></td><td>Yes</td><td>Control</td></tr>
<tr><td>FX2</td><td></td><td>Yes</td><td>Control</td></tr>
<tr><td>Tape</td><td></td><td>???</td><td>Control</td></tr>
<tr><td>Master</td><td></td><td>Yes</td><td>Control</td></tr>
<tr><td>Performance</td><td></td><td>Yes</td><td>Control</td></tr>
<tr><td>Module</td><td></td><td>???</td><td>Control</td></tr>
<tr><td>DMX</td><td></td><td>Yes</td><td>Control</td></tr>
<tr><td>Video</td><td></td><td>Yes</td><td>Control</td></tr>
</table>

To change track, hold **Track** and press Track/Step keys. White LED shows currently selected track. If sequencer is playing, LEDs pulse green with sequencer events on track. Green pulses on Master and Module tracks mirror all events; green pulses on FX tracks mirror pulses on tracks with non-zero sends to that effect.

# Playing

If any drum group track is selected, piano keys play different drum samples.

If any synth group track is selected, piano keys play notes across two octaves F-F. Press + and - buttons to select base octave; when pressed, flashing number light shows selected octave number 2-7.

**Note:** Some factory presets have LFO running in free mode. Keys may appear silent if volume is driven to zero by LFO. Hold down a key and wait to be sure.

## Editing/Selecting voices

While **Track** button is held, lit number keys show available "plugs" (synth engines / sample sets) on selected track. Flashing key shows current selection. Press number keys to select. Plugs are configured using configurator mode in app or content editor, and specified in the hidden file *plugs.json*.

While **Track** button is held, lit component keys show available presets on selected track and plug. Flashing key shows last loaded preset. Press component keys to load preset. Press and hold a component key until track/step lights fill to save current setting to preset.

Press **Track** and **Record** together to randomize settings on current track and plug. Note: this includes LFO, so be wary of silent notes caused by free mode LFO. Record and fourth track light sometimes flash yellow after this, the reason is not clear!

Turn encoder dials to modify voice. The lights below the dials normally show, by colour, which parameter set is currently being altered. To change set, tap shift; dial light color will change and number lights briefly show number of current mode amongst those available for selected plug.

Light behaviour when a parameter is changed vary with parameter types:
* Continuous (c): Brightness of light shows setting level. (Immediately after pressing shift, all lights are briefly set to maximum brightness then fade to show levels.) If dial is turned beyond maximum, light flashes at maximum brightness.
* Discrete (d): When dial is turned, colour of dial light and number lights show setting value. Colours map to numbers as follows: Green=1, Pink=2, Yellow=3, Red=4, Blue=5, White=6. When dial is not being turned, parameter value is not shown; colour is set to indicate which parameter set is active, as above. 
* Continuous signed (cs): Brightness of light shows setting level. Lower settings are negative, higher ones are positive. When dial is turned, colour of dial light turns green when setting is 0 (note: green mode has no cs parameters). When dial is not turned, 0 shows as medium brightness of colour for active parameter set. If dial is turned beyond maximum, light flashes at maximum brightness.
* Continuous pulse (cp): As c but value is represented by speed of light pulse, not light brightness.
 
Turning a dial while holding **Shift** will change the parameter temporarily. The previous value before the change will be saved. Next time that dial is turned (with or without Shift), it will start from the saved value, not the value set while holding Shift. (Note that notes cannot be played while holding Shift.)

<table>
<tr><th>Set LED colour</th><th>Green dial</th><th>Blue dial</th><th>Yellow dial</th><th>Red dial</th></tr>
<tr><td>White (sound)</td><td>Plug parameter 1 (c)</td><td>Plug parameter 2</td><td>Filter (cs)</td><td>Resonance (c)</td></tr>
<tr><td>Green (envelope)</td><td>Attack (c)</td><td>Decay (c)</td><td>Sustain (c)</td><td>Release (c)</td></tr>
<tr><td>Purple (LFO)</td><td>LFO Depth (c)</td><td>LFO Speed (cp)</td><td>LFO Target (d) 1-6: Parameter 1, Parameter 2, Filter, Resonance, Pan, Volume</td><td>LFO Shape (cs): 0=square; higher abs value = closer to saw. Positive values = trig mode (LFO resets on key played); Negative values = free mode (LFO runs constantly). Two "zero" values exist; "higher" zero is square wave in trig mode, "lower" zero is square wave in free mode; both show as green.</td></tr>
<tr><td>Yellow/orange (levels)</td><td>FX1 send (c)</td><td>FX2 send (c)</td><td>Pan (cs)</td><td>Level (c)</td></tr>
<tr><td>Blue (arp), arp track only</td><td>Speed 1-8: behaves discrete when turned and as cp when not turned.</td><td>Pattern. 1: In order pressed, 2: Up, 3: Down, 4: Up/Down, 5: Down/up, 6: Random</td><td>Style: 1 as set, 2 LHLLHLLH, 3 LHLLHLLH, 4 LLHLLHLL, 5 LMH, 6 LLrest. May be configured by .txt files in hidden Arpeggiators directory.</td><td>Range (c)</td></tr>
</table>

Holding **Track** adjusts two extra parameters of voice: Blue dial = play mode (1=poly, 2=mono, 3=legato (mono but notes do not retrig until none are held). Bass and arp tracks cannot be played poly), Red dial = portamendo time.

## Send effects

Select **FX1** or **FX2** track to configure send effects. Piano keys do nothing on these tracks.

Press and hold **Shift** to view FX send level of each other track to this effect, indicated by brightness of orange/yellow track/step lights. While holding shift, press track/step button to set FX send level of that track to 100 (if it is now 0) or 0 (if it is anything else). To set send level to any interim value, select the track and adjust the send level in the yellow/orange parameter mode as above.

While **Track** is held, lit number keys show available effectors for selected track. Selected effector is flashing. Press number keys to select effector. Effectors are configured using app or content mode, stored as **.engine** files.

While **Track** is held, lit component keys show available presets for selected track and effector. Last selected preset is flashing. Press component keys to select preset. Press and hold component key to save current settings to preset (step/track lights will fill from left to right; releasing before line is full will abort save)

While FX track selected turn dials to select effect parameters. Green = effect parameter 1 (c), Blue = effect parameter 2 (c), Yellow = filter (cs), Red = Resonance (c).

Default effector settings: FX1 - 1: Delay, 2: Rymd, 3: Dist, 4: Crush. FX2 - 1: Rymd, 2: Dist, 3: Crush.

# Sequencing

Press Play to start sequencer playback, Stop to stop. Stop again to silence continuing notes.

While a drum or synth group track is selected, red track/step lights indicate sequenced notes in current pattern.

Hold **Track** and *briefly* press **Stop** to silence ongoing notes on current track. **DANGER!** **HOLDING** stop until red lights fill will **delete** current pattern (see below!)

## Recording

Hold **Record** and press piano keys to record step by step. Yellow light indicates position of record cursor. Press track/step buttons while holding record to move cursor. Parameter changes can’t be recorded in step by step recording.

Hold **Record** while sequencer playing to record in real time. Both notes and parameters are recorded. Yellow light indicates position of record cursor which moves continuously. Pressing track/step buttons while holding record in this mode does not move cursor. In real time recording, hold **Minus** as well as Record (track/step lights will briefly flash green) to delete held note from steps instead of playing. In real time recording, press **Play** while holding Record to lock Record mode; will always record without needing to hold Record button, until Stop is pressed. Indicated by yellow cursor light + red record light. Parameters cannot be recorded in this state and deletion cannot be performed.

Press **Record+Play** together when sequencer not playing to arm record mode (record light flashes). Next press of a note, or of play button, starts real time recording with record locked.

When not recording, press unlit **track/step** buttons to load last played note on piano keys into that step. Loads only last played note, not last played chord, even on poly tracks. Parameter values are not loaded.

When not recording, press and hold unlit **track/step buttons** and press piano keys to load notes into that step. Turn dials to load parameter setting into that step. Can load multiple notes up to polyphony limit. Multiple notes do not have to be played at once.

## Editing

Hold **Track** and press + or - to roll all notes on the track right or left by one visible, editable step (not counting rests inserted by the step multiplier). Rolling off the beginning or end of the track wraps around to the other side.

Hold **Track** and press **Stop** until track/step lights fill red to delete all notes on current track.

## Track parameters

Hold **Shift** and **Track** and press a track/step button to set the final step on the track. Lit track/step lights indicate extent of pattern: track will loop after this. Other tracks are not required to loop at the same time. Notes existing in the pattern beyond the set end position are not deleted, but will not play until extent is changed back again.

Hold **Shift** and **Track** and press a number button to set the time multiplier for steps on the track. This effectively inserts rests after each step until the target number of beats is reached. For example, if the multiplier is 2, every step will have 1 rest played afterwards.

