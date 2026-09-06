A flex lays its children out in a run, and can break that run into further
lines when it overflows.

```
new panel layout=flex flex_wrap=wrap spacing=4 align_items=begin children={
	new button caption="One"
	new button caption="Two"
	new button caption="Three"
	new button caption="Four"
}
```

Where a [box](HBoxLayout) divides its room by `stretch` and a
[grid](GridLayout) divides it by bands, a flex divides it by what each child
says it will `grow` and `shrink` by, and is the only one of the three that
wraps.

---

## The panel's properties

`layout=flex` comes first: the four below and `spacing` all belong to the
layout manager, so there has to be one before they are written.

| Property | Values | Default | Meaning |
|---|---|---|---|
| `flex_direction` | `row` `row_reverse` `column` `column_reverse` | `row` | Which way the run goes, and whether it runs backwards. |
| `flex_wrap` | `none` `wrap` `wrap_reverse` | `none` | Whether a run that overflows breaks into further lines. |
| `justify` | `begin` `end` `center` `space_between` `space_around` `space_evenly` | `begin` | Where a line's leftover room along the run goes. |
| `align_items` | `stretch` `begin` `end` `center` | `stretch` | Where children sit across the line, for those that do not say. |
| `spacing` | units | `0` | The gap between one child and the next, and between lines. |

**The main axis is the run**; the cross axis is across it. `flex_direction=row`
runs along the page and stacks lines downwards; `column` runs down the page and
stacks lines across. The `_reverse` pair walks the line backwards — the last
child takes the first slot — without moving where the slots are.

### Which end a line starts from

A flex reads the way its `direction` does, on whichever axis runs along the page:

- `flex_direction=row` in a `direction=rtl` panel begins at the **right** and
  grows leftwards;
- a wrapping `column` there stacks its lines from the **right**, because the axis
  its lines stack across is the one text runs along.

`direction` and `flex_direction` are separate statements and both hold.
`direction` says where a line begins; `_reverse` says which end of the children
is walked into it first, and moves no slot. So a `row_reverse` line in a
right-to-left panel still begins at the right, and the children within it read
left to right.

Pin a panel with `direction=ltr` where a run must not turn over.

## The child's properties

Three [common properties](Common-Properties) travel with a child and are read
by the flex it is in:

| Property | Type | Default | Meaning |
|---|---|---|---|
| `grow` | float | `0` | Share of a line's leftover room this child takes. |
| `shrink` | float | `1` | Share of a line's shortfall this child gives up; never below its own minimum. |
| `basis` | units | `-1` | The size it starts from along the run. `-1` takes it from the child; `0` sizes it by its `grow` factor alone. |

```
new panel layout=flex children={
	new button caption="Fixed"
	new textinput grow=1                  # takes what is left
	new button caption="Go"
}
```

A flex does **not** read a child's `stretch` — that is a box's word for the
same idea, and the two are not mixed. A child that wants a share of the
leftover in a flex says `grow`.

`shrink` is the direction nothing else in the toolkit has: where a line is
over-committed, every child gives back in proportion to its `shrink`, and none
of them goes below its own `min_width` / `min_height`. `shrink=0` refuses to
give any back, which is how one child is protected while its neighbours
absorb the shortfall.

## Wrapping

With `flex_wrap=none` (the default) there is exactly one line, holding
everything, and a run too long for its room simply overflows.

With `wrap`, the run breaks where the next child no longer fits, and the lines
stack across the cross axis. `wrap_reverse` stacks them the other way — the
first line at the bottom of a row-flex rather than the top.

A wrapping row also reports its **height for a width**: asked how tall it is at
the width it is going to get, it answers with the lines it will actually break
into. That is what lets a wrapping flex sit in a [vbox](VBoxLayout) or a
[scroll area](ScrollArea) and be given the depth it needs rather than the depth
of one line.

## Along the run

Each child starts at its `basis`, or at its own size hint where the basis is
`-1`, floored by its own minimum and held to its own maximum.

- Room left over is shared among the children with a `grow`, by weight.
- Room short is taken from the children by `shrink`, by weight, and never
  below a child's own minimum.
- `justify` places what is *still* left over when nothing grew: `begin`, `end`
  and `center` put the whole run at one place, and the three `space_` words
  spread it — between the children, around each of them, or evenly including
  the ends.

On a cell surface every child along the run is a whole number of cells, and
starts on one.

## Across the line

A line is as deep as the deepest thing in it — taken up to the whole cell it
needs, where the surface has cells, so the line below it starts on one.

Where a child sits in that depth is the child's own alignment, and
`align_items` is the fallback for the children that say **nothing at all**:

```
new panel layout=flex align_items=begin children={
	new editor min_height=64
	new button caption="OK"                     # begin, from align_items
	new button caption="Low" valign=bottom fill=none
}
```

- A child that fills across the line — `fill=v` in a row, `fill=h` in a column
  — takes the line's whole depth. That is what `align_items=stretch` means, and
  why it is the default.
- A child that does not fill sits by its `valign` in a row, or by its `halign`
  in a column, in what is left.
- A child that asked to fill and was stopped by its own maximum is placed in
  what is left over, exactly like one that asked not to fill.

**Stating any of `halign`, `valign` or `fill` takes a child out of
`align_items` entirely** — and `fill` defaults to `both`, so a child that
states only a `valign` fills the line's whole depth and the `valign` has
nothing left to place. To move a child across the line, say what it is *not*
filling as well:

| On a child of a row-flex | What it does |
|---|---|
| nothing | takes the container's `align_items` |
| `valign=bottom` | fills the line's depth; the `valign` has nothing to place |
| `valign=bottom fill=none` | sits at the bottom of the line, at its own height |
| `fill=none` | sits at its own height, centred (`valign`'s default) |

## Boundaries

`spacing` is the gap between one child and the next along the run, and between
one line and the next across it.

**The two axes are asked separately**, because a cell is taller than it is
wide: on a cell surface each gap rounds **down** to whole cells of its own
axis, so the same `spacing` can be a whole number of columns along a row and
round to a different number of rows between its lines.

A row of inline trinkets — the small controls that read as part of a sentence
rather than as blocks — keeps a column of air at each end and between
neighbours, as a [box](HBoxLayout) does, and that air is taken out of the line
before anything is shared out.

A flex has no wire spelling for contents margins. Where a run needs to be inset
from its panel, put it in a panel that has one.

## See also

[HBoxLayout](HBoxLayout) · [VBoxLayout](VBoxLayout) · [GridLayout](GridLayout) ·
[Direction and Alignment](Direction-and-Alignment) ·
[Panel](Panel) · [Common Properties](Common-Properties#units)
