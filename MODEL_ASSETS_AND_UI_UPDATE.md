# Model assets supplied for FGCAM

The following TensorFlow Lite model files supplied with the project update are bundled in
`app/src/main/assets/models/`:

- `abpn_x2_quant.tflite`
- `small_1_256.tflite`

They are packaged as app assets and are not downloaded at runtime. The current app
contains the TensorFlow Lite dependency, but this update does not claim that these
models are already invoked by the camera pipeline. Before enabling inference, verify
each model's input tensor shape, data type, normalization, output tensor shape, and
intended task, then connect it to a bounded background processing path with device-tier
and memory checks. This avoids applying an incompatible model to live camera frames.

## UI changes in this update

- Camera mode selector uses a translucent liquid-glass shell and a bright rimmed active
  navigation tab with press-scale feedback.
- Settings/tool sheet uses a layered glass surface and gradient rim.
- Floating PRO, LUT, and RESET quick tools use the same tactile glass button treatment.
- Existing camera controls and callbacks are retained.
