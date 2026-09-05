A vertical box stacks its children top to bottom in one column.

```
new panel layout=vbox spacing=8 children={
	new label caption="Find what:"
	new textinput placeholder="…"
	new listview stretch=1
}
```

---

## The two axes

**Down the column is the main axis.** A child's height comes from its size hint
and its `stretch`, and alignment has nothing to say about it.

**Across is the cross axis.** That is what `halign` and `fill=h` speak for: a
child either takes the panel's full width, or takes its own and sits somewhere in
the rest.

```
new panel layout=vbox children={
	new textinput                                   # fills the width
	new button caption="OK" halign=textend fill=none # its own width, trailing edge
}
```

See [Direction and Alignment](Direction-and-Alignment) for the seven `halign`
words and which direction each is stated against.

## Heights

Each child starts at its size hint, floored by its own `min_height`. What is left
after that is divided by `stretch`:

- `stretch=0` (the default) — the child takes its preferred height and no more.
- `stretch=1` on two children — they split the leftover evenly.
- `stretch=1` beside `stretch=2` — one third and two thirds.

A child whose vertical size policy is `expanding` takes the leftover whether or
not a stretch was written on it.

**Wrapped text is measured at the width it will actually get.** A child that
reports a height-for-width — a wrapping [Label](Label), a nested box containing
one — is asked for its height at its allocated width rather than at its
unwrapped hint, so a paragraph that wraps to four lines is given four lines.

## Spacing and margins

`spacing` is the gap between children, in units, and is **rounded down to a whole
row** — a box on a character grid cannot open half a row between two children.

```
new panel layout=vbox spacing=16 children={ … }
```

Contents margins are Go-side (`SetContentsMargins`); they inset the whole column
within the panel's bounds.

## Decoration is set aside before anything is aligned

A trinket that reserves room for decoration — a button's drop shadow — makes the
column wider by the room it asked for. That room is taken off before alignment
runs, so a trailing-aligned neighbour stops where the button's *cap* stops rather
than reaching into the shadow's column, and a centred child is centred on the
content rather than on the content plus somebody else's shadow.

## Go API

```go
l := layout.NewVBoxLayout()          // or NewBoxLayout(core.Vertical)
panel.SetLayoutManager(l)

l.AddTrinket(w)                      // takes the child's own stretch/alignment hints
l.AddTrinketWithStretch(w, 1)
l.AddStretch(1)                      // a stretching spacer
l.AddSpacing(16)                     // a fixed gap, in units
l.InsertTrinket(0, w)
l.RemoveTrinket(w)
l.SetSpacing(8)
l.SetContentsMargins(core.UnitMargins{Left: 8, Right: 8})
```

`AddTrinket` reads `stretch` and the alignment off the child, which is why the
wire form can put both on the child's own statement.

`ItemAt(i)` returns the `LayoutItem` for direct adjustment (`WithStretch`,
`WithAlign`); `Count()` reports how many there are.

## See also

[HBoxLayout](HBoxLayout) — the same manager, laid across ·
[Direction and Alignment](Direction-and-Alignment) ·
[GridLayout](GridLayout) · [Panel](Panel) ·
[Common Properties](Common-Properties#units)
