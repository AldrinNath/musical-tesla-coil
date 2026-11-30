# Musical Tesla Coil

A Tesla coil that **plays music**. An interrupter switches the coil on and off in time with an audio signal from my laptop's headphone jack. Each burst of sparks makes a click, and thousands of clicks a second become the notes you hear.

<p align="center">
  <a href="media/tesla_coil_music.mp4">
    <img src="media/tesla_coil_music.gif" alt="Tesla coil sparking in time with music" width="45%">
  </a>
  <br>
  <em>Final tests with real music. <a href="media/tesla_coil_music.mp4">Watch with sound ▶</a> · <a href="https://www.instagram.com/mosfet2415/reel/DXuMZCXE2sh/">Instagram</a></em>
</p>

## How it plays music

A Tesla coil on its own fires continuously and just buzzes. To make it sing, the drive is gated by an **interrupter**:

- The interrupter turns the coil's drive **on and off at audio frequencies**. Each "on" window produces a short burst of sparks.
- The sparks heat and expand the air suddenly, so **every burst is a pressure pulse**. The pulse rate becomes the pitch.
- With **duty-cycle modulation**, the audio signal from the laptop sets the on-time of each pulse, so the coil follows the music rather than a fixed tone.

## Build log

This is part 3 of the build: adding the interrupter with duty-cycle modulation and testing with actual music.

## ⚠️ Safety

Tesla coils produce **very high voltages at radio frequency**. The sparks can burn, ignite things, and damage nearby electronics. Keep a safe distance, never touch the coil or its output while it's powered, and isolate the audio source from the coil's ground.
