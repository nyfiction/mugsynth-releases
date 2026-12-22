# Mug Synth

![The Mug Synth window](screenshot.png)

Mug Synth is a polyphonic, analog-style synthesizer: an Audio Unit plug-in for the Mac and a VST3 plug-in for Windows. Every note plays through two complete sound chains, one for the left side and one for the
right, so pads, brass and strings can breathe and drift across the stereo field while basses stay
solid in the centre. It has three stackable oscillators, a warm ladder filter and a brighter 12 dB
filter, a modulation matrix, expressive velocity, aftertouch (including MPE) and ribbon control,
a hall reverb, and dozens of ready-to-play presets.

## Download

**[Download the latest version](https://github.com/nyfiction/mugsynth-releases/releases/latest)** and pick the zip for your system under
"Assets". Each zip holds the installer, a READ ME FIRST, a Getting Started guide and the licences of the libraries
it uses.

## macOS (Audio Unit)

**Requirements**: macOS 12 or later, on a Mac with Apple Silicon (M1 or later), and a music app that loads Audio Unit
instrument plug-ins. Download `MugSynth-<version>-macOS-AppleSilicon.zip`.

**Installing the first time ("Open Anyway")**:

The installer isn't signed with a paid Apple developer certificate, so macOS stops it the first time:

1. Double-click the installer (.pkg). macOS says it "can't be opened" or that Apple "could not verify" it.
   Click **Done** (not "Move to Trash").
2. Open **System Settings > Privacy & Security** and scroll down to the **Security** section. Next to a
   note about the installer, click **Open Anyway**.
3. Confirm with your password or Touch ID, then click **Open Anyway** again.
4. Follow the installer. It asks for your Mac's password because it installs for all users.
5. If your music app was open, quit it completely (Cmd-Q) and open it again.

Then load **Mug Synth** as an Audio Unit instrument; it is listed under **NY > Mug Synth**.

## Windows (VST3)

**Requirements**: Windows 10 or 11, 64-bit (Intel / AMD, or Arm), and a music app that loads VST3 instrument
plug-ins. Download `MugSynth-<version>-Windows.zip`; one installer covers both kinds of PC.

The installer isn't signed with a paid certificate, so Windows SmartScreen may stop it the first time: click
**More info**, then **Run anyway**. It installs **Mug Synth.vst3** into C:\Program Files\Common Files\VST3. If your
music app was open, close it and open it again (or rescan its plug-ins), then load **Mug Synth** as an instrument; it
is listed under **NY**.

## Source code

Mug Synth is open source (MIT licence): its code is in https://github.com/nyfiction/NY, with the libraries it
shares with the other NY audio apps.

## Credits

Mug Synth was created by **Nir Yaniv**. It is built with **MakeASound**, the audio plug-in library by
**Eyal Amir**, and his libraries eacp (the window and its graphics), Miro, EADataStructures, ESIMD and
ResEmbed (MIT licence); Apple's AudioUnitSDK (Apache License 2.0); Steinberg's VST 3 SDK (MIT licence); and NY's
own EffectsCore (filters and stereo effects) and PerKeyPressure (per-key aftertouch) libraries. Their licence texts
are in each zip's Licenses.txt. VST is a trademark of Steinberg Media Technologies GmbH.

## Licence and trademarks

Mug Synth is free and open source, under the MIT licence: see [LICENSE](LICENSE). The libraries inside keep their own
licences: see [THIRD-PARTY-LICENCES.txt](THIRD-PARTY-LICENCES.txt).

All product and company names (macOS, Windows, Logic Pro, VST and others) are trademarks of their owners. They are named
only to say what the software works with; NY isn't affiliated with those companies or endorsed by them.
