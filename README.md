# Sounds (`sounds`)

Choose how the goggles' button clicks sound and how loud the buzzer is: More → tinkerglass →
Mods → Sounds. Settings: **Melody / Mute**, **Buzzer volume** and **Apply to all sounds**.

| Choice | Move | Select | Back |
|---|---|---|---|
| Original | stock | stock | stock |
| Soft click | short, quiet click | rounder click | a little lower |
| Chime | single soft note | two notes, rising | two notes, falling |
| Bubble | short glide up | glide up | glide down |
| Wood | quick knock | marimba-like knock that dies away | the same, lower |
| Tick | very quiet high tick | tick | lower tick |
| Off | silent | silent | silent |

Default: Wood at 50 % volume (the slider: 100 % = as designed, Original at 100 % is exactly stock). Each set also has its own "connected" chime. Warnings (low battery, overheating, weak signal,
…), recording and every other sound keep their stock pattern in every choice. A new choice
applies at once and plays once as a preview; no restart.

**Apply to all sounds** (on by default): the volume applies to every note DJI's buzzer player
plays, and Off silences every buzzer sound on Goggles 3 and N3, not only the buttons, so Off
makes the goggles silent, low-battery warnings included. On Goggles N3 the direct warning and
pairing entry points keep their stock volume unless Off silences them. Turn it off to keep every
other sound at the stock volume and never silent.

How it works: the mod interposes `buzzer_play` (libapp_util.so) in `dji_glasses` and plays its
note lists ([patterns.h](patterns.h)) through DJI's own `BuzzerManager::playBack`, so the
buzzer is driven exactly as the stock UI drives it. For Apply to all sounds it also wraps
`gs_buzzer_playback`, the function every note of DJI's player ends in (including
`gs_buzzer_play_note`), and scales the duty of DJI's notes there (or sleeps through them for
Off). On Goggles N3 it wraps the warning and pairing entry points (`gs_buzzer_warning`,
`gs_buzzer_BatWarning`, `gs_buzzer_pairing`, `gs_buzzer_pairing_done`) too, because they drive
the PWM without `gs_buzzer_playback`; with Off and Apply to all sounds on they are muted,
otherwise they forward at their stock volume.
Details and the options considered:
[docs/architecture.md](https://github.com/tinkerglass-org/tinkerglass/blob/main/docs/architecture.md#sounds).

Experimental until it has been checked on the goggles ([docs/safety.md](https://github.com/tinkerglass-org/tinkerglass/blob/main/docs/safety.md)).

On Goggles N3 firmware `01.00.0900`, custom Move and Back sounds worked in a bench test.
The manifest lists the two N3 versions supported by tinkerglass, `01.00.0900` and
`01.00.1500`; `01.00.1500` has passed only the static check, including the warning and direct
buzzer paths ([docs/n3-compatibility.md](docs/n3-compatibility.md)). Warning tones and the
direct buzzer interposers have not been live-tested with a warning event on N3.
