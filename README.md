# Mug Synth

![The Mug Synth window](screenshot.png)

Mug Synth is a polyphonic, analog-style synthesizer for Logic Pro, GarageBand and other Audio Unit
hosts. Every note plays through two complete sound chains, one for the left side and one for the
right, so pads, brass and strings can breathe and drift across the stereo field while basses stay
solid in the centre. It has three stackable oscillators, a Moog-style ladder and a brighter CS-style
filter, a modulation matrix, expressive velocity, aftertouch (including MPE) and ribbon control,
a hall reverb, and dozens of ready-to-play presets.

## Requirements

- macOS 12 or later
- A Mac with Apple Silicon (M1 or later)
- An Audio Unit host such as Logic Pro or GarageBand

## Download

**[Download the latest version](https://github.com/nyfiction/mugsynth-releases/releases/latest)** and open the zip. It contains
the installer, a READ ME FIRST and a Getting Started guide.

## Installing the first time ("Open Anyway")

The installer isn't signed with a paid Apple developer certificate, so macOS stops it the first time:

1. Double-click the installer (.pkg). macOS says it "can't be opened" or that Apple "could not verify" it.
   Click **Done** (not "Move to Trash").
2. Open **System Settings > Privacy & Security** and scroll down to the **Security** section. Next to a
   note about the installer, click **Open Anyway**.
3. Confirm with your password or Touch ID, then click **Open Anyway** again.
4. Follow the installer. It asks for your Mac's password because it installs for all users.
5. Quit Logic or GarageBand completely (Cmd-Q) if it was open, and open it again.

Then create a Software Instrument track and choose **AU Instruments > NY > Mug Synth**.
