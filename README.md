<p align="center">
  <img src="./flrust-logo.png" alt="FLRUST" width="495">
</p>

<p align="center"><strong>An open-source music workstation built around patterns.</strong></p>

FLRUST is a digital audio workstation in the planning stage. We plan to build it in Rust. The goal is to let producers open an existing FL Studio project, edit it with familiar controls, and hear the same mix.

**Status — planning.** This repository currently contains the project outline and logo. There is no application build or FLP importer yet.

## First milestone

- Build a drum pattern in the channel rack and edit notes in the piano roll.
- Arrange patterns in the playlist, route channels through the mixer, and export a WAV.
- Import a small `.flp` project with its samples and compare the timing and audio against a reference render.

## Compatibility

The plan is to document which project features, instruments, and effects work and flag unsupported settings on import. [LoopCraft](https://github.com/storytold/loopcraft) is under consideration as the starting point for the audio engine and editors.

FLRUST is an independent project with no affiliation with Image-Line. FL Studio is a trademark of Image-Line.
