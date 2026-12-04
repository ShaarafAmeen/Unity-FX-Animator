# FX Animator

A single-script Unity component for adding UI animations (intro, loop and outro) to uGUI objects, directly from the Inspector. No code required.

![Preview](docs/preview.gif)

## Features

- **Intro / Loop / Outro** tabs. The outro is automatic (the intro played backwards) or fully custom.
- **19 intro/outro presets + Custom:** Pop, ElasticPop, BounceIn, ZoomIn, Fade, SlideLeft, SlideRight, SlideTop, SlideBottom, DropBounce, Rise, Fall, RisePop, TiltIn, SpinPop, FlipX, FlipY, Swing, Squash.
- **10 loop effects:** Pulse, Heartbeat, Float, Sway, Wiggle, Jelly, Bounce, Spin, Tada, Flash.
- **11 easing curves** (Linear, Sine, Quad, Cubic, Quart, Quint, Expo, Circ, Back, Elastic, Bounce) with In / Out / InOut.
- **Timing control:** delay modes (Single, Range, One By One), stagger, and order (Forward, Reverse, From Center, Random).
- **Editor preview** with a timeline slider, play/pause and restore. Drag and drop UI objects to create animation groups.
- **Fade** can be combined with any animation. A `CanvasGroup` is added automatically when needed.
- **Unscaled time** support, so animations keep playing in pause menus.
- **UnityEvents:** `onIntroComplete` and `onOutroComplete`.
- **One shared update loop** for all FX Animator components instead of one `Update()` per component.

## Requirements

- Unity 2019.3 or newer
- Unity UI (uGUI)

## Installation

**Option A: Unity package**
1. Download `FX_ANIMATOR.unitypackage` from the [Releases](../../releases) page.
2. In Unity: `Assets > Import Package > Custom Package...` and select the file.

**Option B: Copy the script**
1. Copy `Assets/FX_Animator/FxAnimator.cs` into your project's `Assets` folder.

Keep the file name `FxAnimator.cs`.

## Quick Start

1. Select the **parent panel** of the UI objects you want to animate.
2. `Add Component > UIFx > Fx Animator`.
3. In the **INTRO** tab, drag UI objects into the big box. This creates a new animation group.
4. Pick an **Animation** from the dropdown. Duration, easing and fade are set for you.
5. Use the **LOOP** tab for endless effects, and the **OUTRO** tab to make your own outro.
6. Press the play button in the Inspector to preview without entering Play mode.

## Scripting API

```csharp
using UIFx;

FxAnimator fx = GetComponent<FxAnimator>();

fx.PlayIntro();   // play the intro animation
fx.PlayLoop();    // start the loop effects
fx.StopLoop();    // stop the loop effects smoothly
fx.PlayOutro();   // play the outro (or the intro backwards)

fx.onOutroComplete.AddListener(() => Debug.Log("Outro finished"));
```

Other methods: `Stop()`, `Show()`, `Hide()`, `CacheRest()`, and the property `IsPlaying`.

## Component Settings

| Setting | Description |
| --- | --- |
| Play On Enable | Plays the intro when the object is enabled. |
| Loop After Intro | Starts the loop effects when the intro finishes. |
| Deactivate After Outro | Calls `SetActive(false)` when the outro finishes. |
| Time Mode | `Scaled` or `Unscaled` (unscaled keeps playing when `Time.timeScale` is 0). |

## Adding Your Own Preset

1. Add a name to the `FxPreset` enum.
2. Add a `case` for it in `FxPresets.Apply`.
3. Optionally set its defaults in `DefaultEase`, `DefaultDuration` and `DefaultFade`.

## Known Limitations

- Starting positions are cached when the component is enabled. If the animated objects are controlled by a Layout Group or a Content Size Fitter, the positions may be wrong or overwritten. Test your setup, and call `CacheRest()` after the layout has been built if needed.
- Requires `RectTransform` objects (UI only).

## License

Released under the [MIT License](LICENSE).

## Author

**Shaaraf Ameen**, Junior Unity Game Developer, Lahore, Pakistan
GitHub: [@ShaarafAmeen](https://github.com/ShaarafAmeen)
