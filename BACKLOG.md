# Backlog: next adventures

Ideas for what to build next. So far the projects use the e-paper, the buttons, the RTC and BLE. These ideas also use the **microphone and speaker (ES8311)**, the **temperature and humidity sensor (SHTC3)** and **Wi-Fi**, and connect the board to my other projects.

When I start one, it gets a `projects/NN-name/` folder and a journal entry, and its box is ticked here.

## 1. Blow-Up! on InkBoy

*Effort: an evening. Uses: InkBoy, Xbox controller.*

- [ ] Load [Blow-Up!](https://github.com/slevin48/blowup-gb) (`blowup.gbc` from its [v0.1.0 release](https://github.com/slevin48/blowup-gb/releases/tag/v0.1.0)) into InkBoy, from the SD card or internal flash.
- [ ] Check that InkBoy runs it. It's built for Game Boy Color, but it also runs on the original Game Boy (20 physics steps/s).
- [ ] Play the fluid dare on e-paper with the Xbox controller.
- [ ] Record a clip for both READMEs.

Fast-moving tracer particles at 30 fps will be a good stress test for ghosting on the panel.

## 2. Philogotchi v2

*Effort: a weekend. Uses: e-paper, SHTC3, RTC, deep sleep, Wi-Fi.*

Turn the Philolog firmware (`philogotchi-v1`) into an actual virtual pet.

- [ ] A pixel-art philosopher that lives on the screen next to the daily quote.
- [ ] Its mood follows the room: temperature and humidity from the SHTC3.
- [ ] It grows with my reading progress toward the 100-hour goal in the philolog log.
- [ ] Still sleeps in low power and wakes for the 08:00 quote.

Rebuilding needs the private [philolog](https://github.com/slevin48/philolog) repo to generate `nuggets.h`.

## 3. Ask Socrates ⭐ next up

*Effort: a weekend or two. Uses: microphone, speaker, Wi-Fi, e-paper.*

The first project to use the audio hardware.

- [ ] Hold a button and ask a question out loud. The board records it through the ES8311 (I2S: MCLK 14, BCLK 15, WS 38, DIN 16).
- [ ] Send it over Wi-Fi for speech-to-text, then to Claude with a Socratic persona.
- [ ] Show the answer on the e-paper, paged with the buttons as in Philolog.
- [ ] Read the answer through the speaker (DOUT 45, amp enable on GPIO 46).

Start with a push-to-talk recording to the SD card, then add the network calls one step at a time.

## 4. Philomon companion screen

*Effort: a weekend. Uses: Wi-Fi, e-paper.*

[philomon](https://github.com/slevin48/philomon) already streams live game state from Pokémon FireRed in the browser: party, HP, location, badges, money.

- [ ] Forward that state from the web page to the board over Wi-Fi (a small WebSocket or HTTP endpoint).
- [ ] Show the current team on the e-paper next to the laptop while playing.
- [ ] Use partial refresh for HP changes, and a full refresh on map changes.
