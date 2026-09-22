<html><head></head><body><h1>Plugin types: Effect vs Instrument</h1>
<h2>Why a class hierarchy (Strategy pattern)</h2>
<p>The plugin type started as a plain string (<code>'Effect'</code>, <code>'MonoSynth'</code>), checked with <code>ifFalse:</code> branches scattered across the exporter. The synth work adds more branching points (buses, MIDI handling, APVTS exclusions, CMake flags, .jucer flags), and PolySynth will add yet another variant with voice allocation and <code>mydsp_poly</code>.</p>
<p>A <code>PhPluginType</code> hierarchy (Strategy) puts each type's facts and C++ fragments in one class, so adding PolySynth means adding one subclass and zero edits elsewhere. The entry point <code>export2JuceWithName:type:</code> converts the string to an object once with <code>PhPluginType fromString:</code>, then every downstream method receives the object and dispatches polymorphically.</p>
<p>For just two types this would be overkill. The justification is that PolySynth is already on the roadmap and its <code>processBlock</code> shape genuinely diverges (voice allocation, different Faust architecture file). The hierarchy pays for itself at three variants.</p>
<h2>Effect vs MonoSynth: what differs</h2>

Aspect | Effect | MonoSynth
-- | -- | --
Audio input | stereo in + stereo out | stereo out only (no input bus)
MIDI | acceptsMidi() false | acceptsMidi() true
APVTS parameters | all leaf controls | excludes freq, gate, gain (MIDI drives them)
processBlock | pushParameters() then compute | pushParameters() then handleMidi(midiMessages) then compute
MIDI handler | none | handleMidi: last-note-priority mono, per-block (not sample-accurate)
Processor members | fDSP, fUI, raw[] | same + int currentNote, handleMidi declaration
CMake IS_SYNTH | FALSE | TRUE
CMake NEEDS_MIDI_INPUT | FALSE | TRUE
VST3 category | Fx | Instrument
AU main type | kAudioUnitType_Effect | kAudioUnitType_MusicDevice
.jucer pluginVSTCategory | kPlugCategEffect | kPlugCategSynth
Faust header include | FaustEffect.h | FaustMonoSynth.h


<h2>What stays the same</h2>
<p>The editor (PluginEditor.h/cpp) is identical for both types. A parameter is a parameter regardless of plugin type. The <code>PhaustoParams.h</code> descriptor table drives both the layout and the editor loop, so the editor automatically shows only the APVTS-visible controls.</p></body></html>