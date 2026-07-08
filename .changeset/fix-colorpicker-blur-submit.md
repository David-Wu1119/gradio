---
"@gradio/colorpicker": patch
"gradio": patch
---

fix:Fix `ColorPicker` firing `.blur` early when interacting with the picker, which prevented `.submit` from firing
