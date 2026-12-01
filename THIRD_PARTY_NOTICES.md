# Third-party notices

Concordance desktop packages use the standard Godot Engine and a native Rust GDExtension. Release archives include the engine and Rust dependency notices in their `Third Party` folder.

## Lucide navigation icons

https://github.com/lucide-icons/lucide — revision 7faf87628a1ad6175975bc595344337ce14a7db4.
ISC/MIT license reproduced in Assets/Icons/Lucide/LICENSE. Navigation, resource and strategic fleet SVGs; currentColor replaced with white for Godot modulation.

## Main menu parallax art

Assets/Menu/layers: Space 4X "Atmospheric Minimalism" parallax pack, original flat-vector artwork produced for this project;
no third-party artwork or text is embedded. The current `Assets/Menu/shipyard-eclipse.webp` backdrop is original ImageGen artwork commissioned for Concordance.

## System screen sprites

Assets/System: semi-realistic celestial bodies, stations, gates, anomalies and individual asteroids are original ImageGen artwork produced for Concordance.
The unused supplemental icons and asteroid contact sheet are original artwork from the previous sprite set.
Assets/Atlas: "Atmospheric Atlas Parallax v0.3" background layers, same provenance.
Assets/Atlas/Map: "Atlas Map Background v0.4 (EVE-inspired Atmospheric Minimalism)" — seven seamless 2048 px layers and the layer manifest; original artwork produced for this project
(composition-only inspiration, no third-party pixels). The live galaxy map uses the project's procedural `galaxy_backdrop.gdshader`.

Additional Lucide icons (factory, zap, truck, telescope, shield, circle-check, loader-circle, circle, lock, mail, radio, users, bell, scale, triangle-alert, globe,
satellite-dish, fuel, circle-dashed, hourglass, check) were exported from the lucide npm package v1.8.0 (ISC), same licence and white-stroke treatment as above.

## Interface fonts

Exo 2 — Copyright 2013 The Exo 2 Project Authors (https://github.com/googlefonts/Exo-2.0). Onest — Copyright 2021 The Onest Project Authors (https://github.com/simpals/onest). Both distributed under SIL Open Font License 1.1; complete licenses are packaged alongside the unmodified variable fonts in `Assets/Fonts/{Exo2,Onest}/OFL.txt`. No creator credit is required in the main game UI. Font provenance, checksums and roles: `docs/UI_VISUAL_SYSTEM.md` in the source repository.

## Release packages

- [Godot Engine license](licenses/Godot-LICENSE.txt) and [engine copyright notices](licenses/Godot-COPYRIGHT.txt).
- [Lucide](licenses/Lucide.txt), [Exo 2](licenses/Exo2-OFL.txt), and [Onest](licenses/Onest-OFL.txt).
- Rust standard library, crate dependency licenses, and applicable toolchain notices are available inside every archive and in the [separate notices download](https://github.com/Aamoree99/concordance-releases/releases/download/v0.2.0/Concordance-0.2.0-Third-Party-Notices.zip).
