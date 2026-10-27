# Responsive Recipes

Practical patterns for making text wrap inside fixed-width containers and for
building layouts that adapt to both landscape and portrait/mobile canvas
sizes. These recipes compose the primitives described in
[Animation Philosophy](./animation-philosophy.md) rather than introducing new
anims. See [Canvas](./canvas.md) for the underlying coordinate system and how
canvas size is set.

## Table of Contents

- [Text Wrapping in a Fixed-Width Container](#text-wrapping-in-a-fixed-width-container)
- [Percentage-of-Canvas Sizing](#percentage-of-canvas-sizing)
- [Relative Font Sizing](#relative-font-sizing)
- [Orientation-Responsive Re-Layout](#orientation-responsive-re-layout)

## Text Wrapping in a Fixed-Width Container

### Parameters Used

- [Text](./objects.md#text--txt): `maxWidth / mw / maxw` (int) - pixel width to wrap text to, measured with the actual font (default: 0, disabled)
- [Container](./objects.md#container--cont--empty--_): `lockSize / lock` (boolean), `width` (int), `padding / pad` (int)
- [arrange](./util-anims.md#arrange): `fit / stretch` (boolean) - shrinks/wraps children to the container's available width before positioning them

> **Note:** A container's `padding` is an *inward content inset*, used only
> when `lockSize=true` and `fit=true`. This is distinct from `arrange`'s
> `gap` property, which also accepts a `padding` alias meaning "space between
> arranged siblings" - the two are unrelated despite the shared word.
> `Empty(padding=...)` and `arrange(padding=...)` do different things.

### Example: Text Wrapping in a Fixed-Width Container

```script
Empty(width=300 lockSize=true padding=20
  arrange(dir=v gap=10 fit=true)
  Text(text='This is a long paragraph that will wrap to fit the container width' align=left)
  Text(text='A second block of text' align=left)
)
```

The container is locked to 300px wide with a 20px inset on each side. `fit`
computes the available width (`300 - 20*2 = 260`) and calls `setMaxWidth(260)`
on each `Text` child, so the text wraps to the container instead of growing
past it. Because the container has `lockSize=true`, it will not grow back to
fit the now-taller wrapped text - only height driven by `arrange` positioning
changes.

## Percentage-of-Canvas Sizing

### Parameters Used

- [anchor](./core-anims.md#anchor): `widthPct / wpct / pw` (float, 0-100), `heightPct / hpct / ph` (float, 0-100)

### Example: Percentage-of-Canvas Sizing

```script
Empty(lockSize=true bgColor=#333333
  anchor(to='center' wpct=80 hpct=40)
)
```

The container is sized to 80% of the canvas width and 40% of the canvas
height, then centered. Because this is a percentage of the canvas, it scales
correctly whether the canvas is a wide desktop viewport or a narrow mobile
one - no separate portrait/landscape values are needed for simple
proportional sizing. If the target is a `Text` object, `widthPct` also
cascades into `maxWidth` so the text re-wraps to the new pixel width.

## Relative Font Sizing

### Parameters Used

- [Text](./objects.md#text--txt): `size / sz` (int | string) - accepts a plain pixel number, or a string with a canvas-relative unit: `vw` / `vh` (% of canvas width/height), `vmin` / `vmax` (% of the smaller/larger canvas dimension), or `rem` (multiple of `TextObject.rootSize`, default 16)
- [update](./core-anims.md#update): used to re-resolve the unit when the canvas orientation changes

### Example: Relative Font Sizing

```script
Text(text='Responsive Headline' size='6vmin'
  update(size='6vmin' in='orientation-change' reset=true)
)
```

`vmin` is scaled against the smaller of the canvas width/height, so the text
stays proportionally sized whether the canvas is wide (desktop/landscape) or
narrow (mobile/portrait) without needing separate values per orientation.

The unit is resolved to an absolute pixel value once, at the moment the
property is set - it does not track the canvas continuously like a CSS
`vmin` would. `size` is a plain object property (not an anim), so getting it
to update on resize means re-setting it explicitly: pairing it with
`update(size=... in='orientation-change' reset=true)` re-applies the
percentage every time portrait/landscape flips, the same idiom used for
`anchor`'s `widthPct`/`heightPct` in
[Orientation-Responsive Re-Layout](#orientation-responsive-re-layout) below.

`rem` does not depend on the canvas at all - it is always
`value * TextObject.rootSize` px - so it is unaffected by orientation and
never needs the `update`/`reset` pairing.

## Orientation-Responsive Re-Layout

For layouts that need to *restructure* (not just proportionally resize) between
portrait and landscape - e.g. switching a row of items to a column on mobile -
combine percentage sizing with the existing `IS_PORTRAIT` global variable
(set automatically whenever the canvas is resized) via `compare`, and
re-trigger on resize using the universal `in`/`reset` anim properties
together with the built-in `orientation-change` event. No code changes are
required for this recipe - it is pure composition of existing primitives plus
the `widthPct`/`heightPct` properties added above.

### Example: Orientation-Responsive Re-Layout

```script
_(id=panel
  anchor(to='top' wpct=90 hpct=30 in='orientation-change' reset=true)

  compare(key1=isPortrait literal key2=true
    true="@(arrange(dir=vertical gap=10))"
    false="@(arrange(dir=horizontal gap=30))"
    in='orientation-change' reset=true
  )

  arrange(dir=horizontal gap=30)
  Text(text='One')
  Text(text='Two')
  Text(text='Three')
)
```

- `anchor(... in='orientation-change' reset=true)` re-applies the
  percentage-of-canvas size and position every time the canvas flips between
  portrait and landscape.
- `IS_PORTRAIT` is stored as the **string** `"true"`/`"false"`, so the
  `compare` uses `literal` to compare `isPortrait` against the literal
  string `true` (the default comparison `type` is already `str`) - not a
  numeric comparison.
- The `true`/`false` actions use [@ notation](./prototypes.md#-notation)
  (`true="@(arrange(...))"`), which adds a fresh `arrange` anim to the target
  object. This is the correct mechanism here (not `update(...)`), because
  `dir`/`gap` are `arrange` properties, not `GameObject` properties that
  `update` could set directly.
- `compare(... in='orientation-change' reset=true)` re-evaluates only when
  orientation actually changes, instead of polling every frame with `repeat`.

## See Also

- [Text Objects](./objects.md#text--txt) - `maxWidth`, `size`, and other text properties
- [Container Objects](./objects.md#container--cont--empty--_) - `padding` and `lockSize`
- [arrange](./util-anims.md#arrange) - `fit` / `stretch`
- [anchor](./core-anims.md#anchor) - `widthPct` / `heightPct`
- [update](./core-anims.md#update) - re-applying properties like `size` on an event
- [Compare Anim](./compare-anim.md) - orientation branching
- [Prefixes](./prefixes.md) - global variable reference syntax
- [Animation Philosophy](./animation-philosophy.md) - the alchemy principle these recipes follow
