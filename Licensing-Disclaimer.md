# Licensing Disclaimer

The Phausto JUCE exporter generates plugin source code from DSPs designed in Pharo with Phausto. The exporter itself is licensed under `[EXPORTER LICENSE]`. **The plugins you generate are subject to the licenses of everything they contain**, and you are solely responsible for complying with them.

## Faust library functions

Each function in the Faust standard libraries carries its own license, chosen by its author. The license is declared in the library source and copied into the generated C++ as metadata, for example:

```cpp
m->declare("reverbs.lib/greyhole:license", "MIT");
```

Before distributing a plugin, check every `license` declaration in the generated code:

- **MIT, BSD, STK-4.3 and similar permissive licenses:** can be used in closed-source commercial plugins, usually with attribution.
- **LGPL with Faust exception** (most GRAME functions): generally usable in closed-source plugins.
- **GPL (GPL2+, GPL3, ...):** if you distribute the plugin, its entire source code must be released under a compatible GPL license. You may still sell it, but not as closed source.

License declarations can change between Faust versions (for example, `greyhole` moved from GPL2+ to MIT). Always check the libraries you actually compiled against, and keep them up to date.

## JUCE

Generated plugins are built with JUCE, which is dual-licensed: AGPLv3, or a commercial JUCE license. Closed-source distribution requires a JUCE license that allows it. See [[juce.com](https://juce.com/get-juce/)](https://juce.com/get-juce/) for current terms.

## Plugin formats and third-party SDKs

Plugin format SDKs (VST3, AU, AAX, ...) and any other third-party code you add have their own terms. Check them before release.

## No warranty, no legal advice

This software is provided "as is", without warranty of any kind. The authors and contributors are not liable for any license violation or damage arising from plugins generated with it. Nothing in this document is legal advice. If you plan to sell a plugin, verify its licensing with the relevant authors or a qualified lawyer.