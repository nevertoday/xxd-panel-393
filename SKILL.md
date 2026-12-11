---
name: xxd-panel-393
description: "XXD Panel 393｜Depth-Layer Lock Screen: keeps the original photograph in the upper half, then cuts out its main subject and spreads it horizontally across a high-key white lower half. Soft studio-like light and a gentle contact shadow set the subject in front of oversized, pale neutral hour-and-minute numerals, which sit centrally behind it; a small clock dial and month calendar form a narrow strip at left, with a weekday and date caption above and clear space at the foot. Colours stay soft and low in saturation, drawn from the photo, and the layout feels quiet and unhurried. Outputs PNG top-bottom comparisons, design-only images, or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-393 or asks for an overlapping giant-time lock-screen poster from a photo."
---

# XXD Panel 393

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The upper half keeps the photograph in its true photographic look; the lower half becomes a high-key pure white seamless layout. Distil the photo's core subject, cut it out and reposition it stretched horizontally, using soft studio-like light and a gentle contact shadow. Set the subject's weight on the lower third, in front of the lower part of giant hour-and-minute numerals centred above it and largest in the group, so the subject and numerals interlock in depth. Keep the colours soft and low in saturation, drawn from the photograph, and the numerals light, neutral and low in contrast. A narrow strip at left holds a small clock dial and month calendar grid as counterweight; centre one small weekday-and-date caption above the numerals, with the time inferred from the photo's light. Text may be in any language, with Chinese in simplified characters. Keep the design and image across most of the lower half with narrow margins and a clean empty band at the foot; add no decoration to empty areas. The result should read as a quiet, languid lock-screen interface. Reject extra decorative marks, added text in the photograph, a coloured or textured background, dark high-contrast numerals, sentiment text, or any layout that loses the subject-in-front-of-numerals depth.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-393/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-393-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
