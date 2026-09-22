<html><head></head><body><h1>APVTS generation in Phausto</h1>
<p>How the JUCE exporter turns a Phausto DSP into host-visible plugin parameters, and why it works this way.</p>
<h2>Why APVTS</h2>
<p>The first exporter generated one C++ setter per parameter from <code>allParameters</code>. That approach had three problems:</p>
<ul>
<li>It needed FFI calls on a live, initialized DSP.</li>
<li><code>getStateInformation</code> and <code>setStateInformation</code> were empty, so the host could not save or recall the plugin.</li>
<li>The host could not see the parameters, so there was no automation and no editor binding.</li>
</ul>
<p>JUCE's <code>AudioProcessorValueTreeState</code> (APVTS) solves all of this in one object:</p>

Need | What APVTS provides
-- | --
Host automation | Every layout entry is a RangedAudioParameter the host can see
Save and recall | copyState() / replaceState() serialize every value as XML
Audio-thread reads | getRawParameterValue(id) returns a std::atomic<float>*
UI binding | SliderAttachment / ButtonAttachment keep the widget and the parameter in sync


<p><strong>Pattern: table-driven mapping.</strong> Pharo picks the widget for each parameter (<code>DSP &gt;&gt; apvtsWidgetStyles</code>, a dictionary from Faust control to <code>{ style. textBox }</code>) and writes it into the descriptor row. The editor builds each slider with <code>new juce::Slider (d.style, d.textBox)</code>, so no widget logic lives in C++, and a new mapping is one new dictionary entry.</p>
<p>Each row carries:</p>
<pre><code class="language-cpp">struct Descriptor {
    const char* id;         // Faust shortname  → APVTS parameter id
    const char* faustPath;  // Faust address    → MapUI::setParamValue
    const char* label;      // Faust label      → host and editor display name
    float min, max, def, step;
    bool isToggle;
    juce::Slider::SliderStyle style;            // widget chosen in Pharo
    juce::Slider::TextEntryBoxPosition textBox;
};
</code></pre>
<p>Faust omits <code>min</code>, <code>max</code>, <code>init</code> and <code>step</code> on buttons and checkboxes. <code>cppFloatAt:in:default:</code> fills them with <code>0</code>, <code>1</code>, <code>0</code> and <code>0.01</code>. <code>cppFloat:</code> turns integers into valid float literals (<code>4</code> → <code>4.0f</code>).</p>
<p>Rows generated for the reference synth (<code>SquareOsc</code> → <code>AREnv</code> × <code>gain</code>, exported as MonoSynth):</p>
<pre><code class="language-cpp">static const Descriptor table[] = {
        { "AREnvAttack", "/MyApp/AREnvAttack", "AREnvAttack", 0.0f, 4.0f, 0.01f, 0.001f, false, juce::Slider::LinearHorizontal, juce::Slider::TextBoxRight },
        { "AREnvRelease", "/MyApp/AREnvRelease", "AREnvRelease", 0.001f, 2.0f, 0.1f, 0.001f, false, juce::Slider::LinearHorizontal, juce::Slider::TextBoxRight },
        { "SquareOsc2uLevel", "/MyApp/SquareOsc2uLevel", "SquareOsc2uLevel", 0.0f, 1.0f, 0.5f, 0.001f, false, juce::Slider::LinearHorizontal, juce::Slider::TextBoxRight },
};
</code></pre>
<h2>Runtime behaviour (generated C++)</h2>
<p><strong>Construction.</strong> <code>apvts (*this, nullptr, "PARAMETERS", createParameterLayout())</code> builds the parameters from the table. The processor then caches one atomic pointer per row:</p>
<pre><code class="language-cpp">for (int i = 0; i &lt; PhaustoParams::count; ++i)
{
    raw[i] = apvts.getRawParameterValue (PhaustoParams::table[i].id);
    jassert (raw[i] != nullptr);   // only fires on a malformed id
}
</code></pre>
<p><strong>Every block.</strong> <code>processBlock</code> calls <code>pushParameters()</code> before <code>compute</code>:</p>
<pre><code class="language-cpp">for (int i = 0; i &lt; PhaustoParams::count; ++i)
    fUI-&gt;setParamValue (PhaustoParams::table[i].faustPath, raw[i]-&gt;load());
</code></pre>
<p><code>MapUI</code> maps each Faust path to the zone inside <code>mydsp</code>, so this copies the host's values into the DSP.</p>
<p><strong>State.</strong> <code>getStateInformation</code> serializes <code>apvts.copyState()</code> to XML and binary. <code>setStateInformation</code> restores it with <code>replaceState</code>.</p>
<p><strong>Parameter versioning.</strong> Ids are declared as <code>juce::ParameterID { id, 1 }</code>. JUCE 7 and later need the version hint for AU hosts.</p>
<p><strong>Editor.</strong> The constructor walks the same table and creates a widget plus attachment for each row, with the slider style and text box taken from the row, so the editor always shows exactly the APVTS parameters. The editor is identical for Effect and MonoSynth.</p>
<h2>Testing</h2>
<ul>
<li>Every generation step has a <code>...From: aJsonString</code> form, so tests feed real Faust JSON without FFI or an initialized DSP.</li>
<li><strong>Command-Query Separation:</strong> <code>as...</code> methods return strings and <code>create...</code> methods only write them (<code>writeAsPosixText:to:</code> converts CR to LF). Tests exercise the same code that produces the files on disk.</li>
<li><code>PhJuceExporterTest</code> uses the JSON of the reference synth: 6 controls for Effect and 3 for MonoSynth, with <code>freq</code>, <code>gate</code> and <code>gain</code> absent from the table.</li>
</ul>
<h2>Known limits</h2>
<ol>
<li><strong>Ids are Faust shortnames.</strong> Renaming a control in Pharo changes its id, and the host loses its saved value and automation. Faust builds shortnames from the shortest unique path suffix, so adding a control with a clashing label can rename an existing one. There is no stable-id mechanism yet.</li>
<li><strong>Ranges are linear.</strong> Faust metadata such as <code>[scale:log]</code> and <code>[unit:Hz]</code> is ignored, so a 20 Hz to 20 kHz knob is linear. The fix is to read <code>meta</code> into a skewed <code>NormalisableRange</code>.</li>
<li><strong>Buttons latch.</strong> A Faust <code>button</code> is momentary, but APVTS has no momentary parameter type. JUCE has no direct equivalent, so the export maps it to a latching <code>AudioParameterBool</code>.</li>
<li><strong>Per-block updates.</strong> Values are pushed once per block, with no sample accuracy and no smoothing. Fast automation can zipper unless the Faust code smooths the value (<code>si.smoo</code>).</li>
<li><strong>Allocation on the audio thread.</strong> <code>MapUI::setParamValue</code> takes a <code>const std::string&amp;</code>, so each call builds a string and does a map lookup. Paths longer than the small-string buffer (15 chars in libstdc++, 22 in libc++) allocate. The fix is to cache the zone pointers once in the constructor (<code>MapUI::getParamZone</code>) and write <code>*zone[i] = raw[i]-&gt;load()</code>. <code>handleMidi</code> has the same issue.</li>
<li><strong>Empty table.</strong> If filtering removes every control (for example a synth that only has <code>freq</code>, <code>gate</code> and <code>gain</code>), <code>table[] = {}</code> and <code>raw[0]</code> are zero-length arrays. MSVC rejects them.</li>
<li><strong>Labels are asserted, not escaped</strong> (see Validation).</li>
<li><strong>Vertical faders get a row layout.</strong> The editor lays out one 64 px row per control, so a <code>vslider</code> becomes a very short vertical fader. They need a column layout.</li>
<li><strong>Menus and radio buttons are not mapped.</strong> Faust <code>[style:menu{...}]</code> and <code>[style:radio{...}]</code> would map naturally to a JUCE <code>ComboBox</code> and radio buttons; today they fall back to the plain widget for their type.</li>
</ol></body></html># APVTS generation in Phausto

How the JUCE exporter turns a Phausto DSP into host-visible plugin parameters, and why it works this way.

## Why APVTS

The first exporter generated one C++ setter per parameter from `allParameters`. That approach had three problems:

- It needed FFI calls on a live, initialized DSP.
- `getStateInformation` and `setStateInformation` were empty, so the host could not save or recall the plugin.
- The host could not see the parameters, so there was no automation and no editor binding.

JUCE's `AudioProcessorValueTreeState` (APVTS) solves all of this in one object:

| Need | What APVTS provides |
|---|---|
| Host automation | Every layout entry is a `RangedAudioParameter` the host can see |
| Save and recall | `copyState()` / `replaceState()` serialize every value as XML |
| Audio-thread reads | `getRawParameterValue(id)` returns a `std::atomic<float>*` |
| UI binding | `SliderAttachment` / `ButtonAttachment` keep the widget and the parameter in sync |

## The idea: one table, three consumers

The exporter generates a single header, `PhaustoParams.h`, with a static descriptor table. Everything else iterates that table.

```
Faust UI JSON ──► PhaustoParams::table ──┬──► createLayout()    (APVTS parameters)
                                         ├──► pushParameters()  (APVTS → Faust zones)
                                         └──► editor loop       (widgets + attachments)
```

**Pattern: table-driven code generation.** The processor and editor templates are static C++ except for the class name. All per-parameter detail lives in one generated array. The layout, the push loop and the editor read the same rows, so they cannot disagree about ids, ranges or labels. Adding a control in Pharo changes one file.

## Pipeline in Pharo

| Step | Method | Does |
|---|---|---|
| 1 | `getJSON` | Returns the Faust UI description (FFI) |
| 2 | `apvtsControlsFrom:` | Parses the JSON and flattens the group tree. A leaf is any node with an `address`; groups disappear. |
| 3 | `apvtsParameterControlsFrom:for:` | Filters, sorts and validates the leaves |
| 4 | `apvtsDescriptorRowFor:` | Emits one C++ `Descriptor` row per control |
| 5 | `asPhaustoParamsHeaderFrom:for:` | Wraps the rows in the full header |
| 6 | `createPhaustoParamsHeaderNamed:for:` | Writes `Source/PhaustoParams.h` |

Steps 2 to 5 take the JSON as a string argument, so they run without FFI (see Testing).

### Filtering

| Rejected | Why |
|---|---|
| `hbargraph`, `vbargraph` | Outputs (meters). A host cannot write them. |
| `soundfile` | Not a control |
| Controls the plugin type excludes | MonoSynth drops `freq`, `gate`, `gain`: MIDI drives them, and `pushParameters()` would overwrite them every block. See [[plugin-types.md](https://claude.ai/chat/plugin-types.md)](plugin-types.md). |

The plugin type decides the exclusions through `PhPluginType >> excludesControl:`. Effect excludes nothing.

### Validation

- **Sorted by address.** The generated header is byte-stable across runs, so diffs show only real changes.
- **Duplicate shortnames signal an error.** APVTS keeps the first parameter with a given id, and every later lookup of that id would silently return the wrong one.
- **Labels containing `"` or `\` signal an error.** Labels land inside a C++ string literal. Phausto-generated labels are safe by construction, so the exporter asserts instead of escaping. If the assertion ever fires, that gives a real case to design escaping against.

## Mapping Faust controls to JUCE

| Faust control | JUCE parameter | Editor widget |
|---|---|---|
| `hslider` | `AudioParameterFloat` with `NormalisableRange (min, max, step)`, default `init` | `Slider::LinearHorizontal`, text box right |
| `vslider` | same | `Slider::LinearVertical`, text box below |
| `nentry` | same | `Slider::IncDecButtons`, text box left |
| any slider with `[style:knob]` | same | `Slider::RotaryHorizontalVerticalDrag`, text box below |
| `button`, `checkbox` | `AudioParameterBool`, default `init > 0.5` | `ToggleButton` + `ButtonAttachment` |

**Pattern: table-driven mapping.** Pharo picks the widget for each parameter (`DSP >> apvtsWidgetStyles`, a dictionary from Faust control to `{ style. textBox }`) and writes it into the descriptor row. The editor builds each slider with `new juce::Slider (d.style, d.textBox)`, so no widget logic lives in C++, and a new mapping is one new dictionary entry.

Each row carries:

```cpp
struct Descriptor {
    const char* id;         // Faust shortname  → APVTS parameter id
    const char* faustPath;  // Faust address    → MapUI::setParamValue
    const char* label;      // Faust label      → host and editor display name
    float min, max, def, step;
    bool isToggle;
    juce::Slider::SliderStyle style;            // widget chosen in Pharo
    juce::Slider::TextEntryBoxPosition textBox;
};
```

Faust omits `min`, `max`, `init` and `step` on buttons and checkboxes. `cppFloatAt:in:default:` fills them with `0`, `1`, `0` and `0.01`. `cppFloat:` turns integers into valid float literals (`4` → `4.0f`).

Rows generated for the reference synth (`SquareOsc` → `AREnv` × `gain`, exported as MonoSynth):

```cpp
static const Descriptor table[] = {
        { "AREnvAttack", "/MyApp/AREnvAttack", "AREnvAttack", 0.0f, 4.0f, 0.01f, 0.001f, false, juce::Slider::LinearHorizontal, juce::Slider::TextBoxRight },
        { "AREnvRelease", "/MyApp/AREnvRelease", "AREnvRelease", 0.001f, 2.0f, 0.1f, 0.001f, false, juce::Slider::LinearHorizontal, juce::Slider::TextBoxRight },
        { "SquareOsc2uLevel", "/MyApp/SquareOsc2uLevel", "SquareOsc2uLevel", 0.0f, 1.0f, 0.5f, 0.001f, false, juce::Slider::LinearHorizontal, juce::Slider::TextBoxRight },
};
```

## Runtime behaviour (generated C++)

**Construction.** `apvts (*this, nullptr, "PARAMETERS", createParameterLayout())` builds the parameters from the table. The processor then caches one atomic pointer per row:

```cpp
for (int i = 0; i < PhaustoParams::count; ++i)
{
    raw[i] = apvts.getRawParameterValue (PhaustoParams::table[i].id);
    jassert (raw[i] != nullptr);   // only fires on a malformed id
}
```

**Every block.** `processBlock` calls `pushParameters()` before `compute`:

```cpp
for (int i = 0; i < PhaustoParams::count; ++i)
    fUI->setParamValue (PhaustoParams::table[i].faustPath, raw[i]->load());
```

`MapUI` maps each Faust path to the zone inside `mydsp`, so this copies the host's values into the DSP.

**State.** `getStateInformation` serializes `apvts.copyState()` to XML and binary. `setStateInformation` restores it with `replaceState`.

**Parameter versioning.** Ids are declared as `juce::ParameterID { id, 1 }`. JUCE 7 and later need the version hint for AU hosts.

**Editor.** The constructor walks the same table and creates a widget plus attachment for each row, with the slider style and text box taken from the row, so the editor always shows exactly the APVTS parameters. The editor is identical for Effect and MonoSynth.

## Testing

- Every generation step has a `...From: aJsonString` form, so tests feed real Faust JSON without FFI or an initialized DSP.
- **Command-Query Separation:** `as...` methods return strings and `create...` methods only write them (`writeAsPosixText:to:` converts CR to LF). Tests exercise the same code that produces the files on disk.
- `PhJuceExporterTest` uses the JSON of the reference synth: 6 controls for Effect and 3 for MonoSynth, with `freq`, `gate` and `gain` absent from the table.

## Known limits

1. **Ids are Faust shortnames.** Renaming a control in Pharo changes its id, and the host loses its saved value and automation. Faust builds shortnames from the shortest unique path suffix, so adding a control with a clashing label can rename an existing one. There is no stable-id mechanism yet.
2. **Ranges are linear.** Faust metadata such as `[scale:log]` and `[unit:Hz]` is ignored, so a 20 Hz to 20 kHz knob is linear. The fix is to read `meta` into a skewed `NormalisableRange`.
3. **Buttons latch.** A Faust `button` is momentary, but APVTS has no momentary parameter type. JUCE has no direct equivalent, so the export maps it to a latching `AudioParameterBool`.
4. **Per-block updates.** Values are pushed once per block, with no sample accuracy and no smoothing. Fast automation can zipper unless the Faust code smooths the value (`si.smoo`).
5. **Allocation on the audio thread.** `MapUI::setParamValue` takes a `const std::string&`, so each call builds a string and does a map lookup. Paths longer than the small-string buffer (15 chars in libstdc++, 22 in libc++) allocate. The fix is to cache the zone pointers once in the constructor (`MapUI::getParamZone`) and write `*zone[i] = raw[i]->load()`. `handleMidi` has the same issue.
6. **Empty table.** If filtering removes every control (for example a synth that only has `freq`, `gate` and `gain`), `table[] = {}` and `raw[0]` are zero-length arrays. MSVC rejects them.
7. **Labels are asserted, not escaped** (see Validation).
8. **Vertical faders get a row layout.** The editor lays out one 64 px row per control, so a `vslider` becomes a very short vertical fader. They need a column layout.
9. **Menus and radio buttons are not mapped.** Faust `[style:menu{...}]` and `[style:radio{...}]` would map naturally to a JUCE `ComboBox` and radio buttons; today they fall back to the plain widget for their type.