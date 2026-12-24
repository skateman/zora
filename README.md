# Zora

Hungarian microWakeWord models for the spoken wake word **“Zora”**. The extra
words in the model names are labels for the device menu, not words you say.

| Model | What it is | Download both files |
| --- | --- | --- |
| Zora (original) | The original `dist/zora` model, unchanged. | [JSON](https://raw.githubusercontent.com/skateman/zora/models-v1/dist/zora.json) · [TFLite](https://raw.githubusercontent.com/skateman/zora/models-v1/dist/zora.tflite) |
| Zora reference 28k | Retrained from scratch; the checkpoint selected at 28,000 training steps. | [JSON](https://raw.githubusercontent.com/skateman/zora/models-v1/dist/zora_reference_28k.json) · [TFLite](https://raw.githubusercontent.com/skateman/zora/models-v1/dist/zora_reference_28k.tflite) |
| Zora reference native 28k | The same checkpoint with 66 final-classifier weight bytes edited. | [JSON](https://raw.githubusercontent.com/skateman/zora/models-v1/dist/zora_reference_native_28k.json) · [TFLite](https://raw.githubusercontent.com/skateman/zora/models-v1/dist/zora_reference_native_28k.tflite) |

Both 28k variants were tested on a Blackview Tab 30 at the original **0.97**
cutoff. The native edit detected 16/30 synthetic target playbacks versus
14/30 for the reference, with no wakes on 13 ordinary sound-alikes for either.
That small comparison does not establish which will work better for your voice.

## Kiosk Satellite

[Download the two 28k models together (ZIP)](https://github.com/skateman/zora/releases/download/models-v1/zora-28k-models.zip)
and unzip it, or download an individual pair from the table.

1. Select **microWakeWord** as the wake word engine. Open **Settings > Voice Satellite > Wake Word > Custom Models > Add models** (or **Add** in the remote admin).
2. Select the matching `.json` and `.tflite` **together**. You can also select all four extracted files in one import. Keep their filenames unchanged: Kiosk uses the filename as the ID, so re-importing updates the existing entry.
3. Pick a model in **Wake word 1**. Use **Wake word 2** for the other variant or leave it for a fallback such as Alexa.

For Home Assistant-managed models, put the chosen pair in `config/custom_wake_words/`
and restart Home Assistant. Compatible ESPHome satellites can then select it.

## ESPHome firmware

Add the manifest URL to the `models` list in your device's existing `micro_wake_word`
configuration. ESPHome fetches the matching `.tflite` from the same directory.
These URLs are pinned to the `models-v1` release:

```yaml
micro_wake_word:
  models:
    - model: https://raw.githubusercontent.com/skateman/zora/models-v1/dist/zora_reference_28k.json
    # Optional: also include the native edit.
    - model: https://raw.githubusercontent.com/skateman/zora/models-v1/dist/zora_reference_native_28k.json
```

ESPHome enables only the first model by default on first boot. See the
[ESPHome microWakeWord reference](https://esphome.io/components/micro_wake_word/)
and [Kiosk Satellite install guide](https://kiosksatellite.com/docs/custom-wake-words/)
for device-specific options.
