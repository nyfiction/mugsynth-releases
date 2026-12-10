# Mug Synth

![The Mug Synth window](screenshot.png)

Mug Synth is a polyphonic, analog-style synthesizer: an Audio Unit plug-in for the Mac. Every note plays through two complete sound chains, one for the left side and one for the
right, so pads, brass and strings can breathe and drift across the stereo field while basses stay
solid in the centre. It has three stackable oscillators, a Moog-style ladder and a brighter CS-style
filter, a modulation matrix, expressive velocity, aftertouch (including MPE) and ribbon control,
a hall reverb, and dozens of ready-to-play presets.

## Requirements

- macOS 12 or later
- A Mac with Apple Silicon (M1 or later)
- A music app that loads Audio Unit instrument plug-ins

## Download

**[Download the latest version](https://github.com/nyfiction/mugsynth-releases/releases/latest)** and open the zip. It contains
the installer, a READ ME FIRST, a Getting Started guide and the licences of the libraries it uses.

## Installing the first time ("Open Anyway")

The installer isn't signed with a paid Apple developer certificate, so macOS stops it the first time:

1. Double-click the installer (.pkg). macOS says it "can't be opened" or that Apple "could not verify" it.
   Click **Done** (not "Move to Trash").
2. Open **System Settings > Privacy & Security** and scroll down to the **Security** section. Next to a
   note about the installer, click **Open Anyway**.
3. Confirm with your password or Touch ID, then click **Open Anyway** again.
4. Follow the installer. It asks for your Mac's password because it installs for all users.
5. If your music app was open, quit it completely (Cmd-Q) and open it again.

Then load **Mug Synth** as an Audio Unit instrument; it is listed under **NY > Mug Synth**.

## Credits

Mug Synth was created by **Nir Yaniv** (NY). It is built with **MakeASound**, the audio plug-in library by
**Eyal Amir**, and his libraries eacp (the window and its graphics), Miro, EADataStructures, ESIMD and
ResEmbed (MIT licence); Apple's AudioUnitSDK (Apache License 2.0); and NY's own EffectsCore (filters and
stereo effects) and PerKeyPressure (per-key aftertouch) libraries. Their licence texts are in the zip's
Licenses.txt.
