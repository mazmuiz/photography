# Camera Smoothness & Medium Sharpness Update

This update keeps the existing FGCAM camera architecture and features.

## Adjustments
- Continuous autofocus is explicitly requested outside PRO mode:
  - continuous-video AF for VIDEO/CINEMATIC
  - continuous-picture AF for photo modes
- Automatic exposure and auto white balance are explicitly requested outside PRO mode.
- PRO mode remains manual and unchanged.
- First-run photo processing defaults are tuned for a balanced look:
  - sharpening amount: 0.40
  - camera sharpness: 0.40
  - smoothing intensity: 0.25 (25%)
  - noise reduction: LOW
  - clarity: 0.10
- This produces moderate edge detail while reducing over-smoothing and harsh halos.

## Important
Existing user-saved DataStore settings are intentionally preserved. The new defaults apply to fresh installs or settings that have not previously been saved. Camera2 requests are device-dependent and may be ignored by hardware that does not support them.
