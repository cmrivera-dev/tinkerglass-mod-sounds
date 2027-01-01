# Goggles N3 compatibility check

Static checks of `libapp_util.so` from the two Goggles N3 firmware versions the
Sounds manifest supports, `01.00.0900` and `01.00.1500`. Only `01.00.0900` was
bench-tested for custom Move and Back sounds; `01.00.1500` has passed only the
static check. The library alone does not establish the running firmware version.

- Android NDK `llvm-readelf` identified a 64-bit AArch64 shared object. The
  symbols used by Sounds are defined in the dynamic symbol table: `buzzer_play`,
  `gs_buzzer_playback`, `BuzzerManager::getInstance()`, and
  `BuzzerManager::playBack(int, int, int)`.
- The libraries have an `R_AARCH64_JUMP_SLOT` relocation for
  `gs_buzzer_playback`. `llvm-objdump` confirmed that
  `SoundWithBuzzerPolicy::playBack` calls that function through the PLT. This is
  the call path the volume hook expects. `gs_buzzer_play_note` also calls
  `gs_buzzer_playback` through the PLT, so the existing hook covers it.
- On `01.00.1500`, the direct warning and pairing entry points
  `gs_buzzer_warning`, `gs_buzzer_BatWarning`, `gs_buzzer_pairing` and
  `gs_buzzer_pairing_done` call an internal PWM helper directly, bypassing
  `gs_buzzer_playback@plt`. Sounds wraps these four symbols: with melody Off and
  Apply to all sounds on they return without playing; otherwise they forward to
  the stock function at their stock volume. `gs_buzzer_enable_bat` sets
  battery-warning policy rather than playing a sound and is not wrapped.

These checks support the port's symbol names and call paths. The dynamic symbol
table does not establish the C function signatures or which library wins symbol
resolution when the goggles run. Custom Move and Back sounds worked in a bench
test on Goggles N3 firmware `01.00.0900`. The `01.00.1500` check and the warning
and direct buzzer paths have not been live-tested with a warning event; their
audibility and muting still need hardware verification. The static checks were
done on the library file, not by running a mod on the goggles.
