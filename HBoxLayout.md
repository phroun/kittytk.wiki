A horizontal box lays its children out in one row.

```
new panel layout=hbox spacing=8 children={
	new label caption="Find what:"
	new textinput stretch=1
	new button caption="Find"
}
```

---

## The two axes

**Along the row is the main axis.** A child's width comes from its size hint and
its `stretch`, and alignment has nothing to say about it.

**Down is the cross axis.** That is what `valign` and `fill=v` speak for: a child
either takes the row's full height, or takes its own and sits somewhere in the
rest.

```
new panel layout=hbox children={
	new textinput stretch=1                       # one row tall, centred
	new button caption="Browse..."                # taller, sets the row height
}
```

A one-row field beside a taller button does **not** stretch to the button's
height, because a field's vertical size policy is fixed: there is nothing to
fill, so it sits where its `valign` puts it — the middle, by default.

See [Direction and Alignment](Direction-and-Alignment) for how filling and
placing divide the question.

## Widths

Each child starts at its size hint, floored by its own `min_width`. What is left
after that is divided by `stretch`:

- `stretch=0` (the default) — the child takes its preferred width and no more.
- `stretch=1` on two children — they split the leftover evenly.
- `stretch=1` beside `stretch=2` — one third and two thirds.

A child whose horizontal size policy is `expanding` takes the leftover whether or
not a stretch was written on it.

## Spacing, and the gap around inline trinkets

`spacing` is in units and is **rounded down to a whole column** — a box on a
character grid cannot open half a column.

It does not apply everywhere, though. A horizontal box distinguishes *inline*
trinkets — the small controls that read as part of a sentence rather than as
blocks — and gives them their own breathing room instead:

- between two neighbours where **neither** is inline: the configured `spacing`;
- between two where **either** is inline: exactly **one column**, whatever
  `spacing` says;
- one column before the run if the first child is inline, and one after it if the
  last is.

It is what keeps a row of checkboxes and labels from running together, and it is
why a row of them is wider than the arithmetic of `spacing` alone suggests.

Contents margins are Go-side (`SetContentsMargins`); they inset the whole row
within the panel's bounds.

## The shadow row is not a row to sit on

A trinket that reserves room for decoration — a button's drop shadow — makes the
row taller by the row it asked for. That row is set aside before alignment runs:

- a `valign=middle` neighbour centres on the **cap**, not on cap-plus-shadow;
- a `valign=bottom` neighbour sits on the bottom of the cap's band, leaving the
  shadow's row to the shadow;
- a filling neighbour grows to the band, not to the whole row.

Without that, a one-row field beside a button sat half a row low, or grew to two
rows, for a row that only existed because of somebody else's shadow.

## Go API

```go
l := layout.NewHBoxLayout()          // or NewBoxLayout(core.Horizontal)
panel.SetLayoutManager(l)

l.AddTrinket(w)                      // takes the child's own stretch/alignment hints
l.AddTrinketWithStretch(w, 1)
l.AddStretch(1)                      // a stretching spacer: pushes what follows along
l.AddSpacing(16)                     // a fixed gap, in units
l.SetSpacing(8)
```

`AddStretch` is how a row is packed to one end: a stretching spacer first pushes
everything trailing, one at each end centres the run.

## See also

[VBoxLayout](VBoxLayout) — the same manager, laid down ·
[Direction and Alignment](Direction-and-Alignment) ·
[GridLayout](GridLayout) · [Panel](Panel) · [Spacer](Spacer)
