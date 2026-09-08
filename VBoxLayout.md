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
	new button caption="OK" halign=textopposite fill=none # its own width, trailing edge
}
```

See [Direction and Alignment](Direction-and-Alignment) for the seven `halign`
words and which direction each is stated against.

**A column does not turn over.** Rows run top to bottom in every direction, so
`direction=rtl` has nothing to say about the order of a column's children. It
speaks across the column instead, through each child's `halign`: a
`halign=layoutnatural` child sits on the right in a right-to-left form and the left
in a left-to-right one.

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

On a cell surface every child is a whole number of rows tall, and starts on
one. What a child is measured at is rounded **up** to the row it needs, and what
a room too small for its children can pay for is rounded down — a room that is
short is short, and quantizing settles where the boundaries fall rather than who
gets clipped.

## Packing a column to one end

There is no separate "add a stretch" statement: a [Spacer](Spacer) with a
`stretch` is one.

```
new panel layout=vbox children={
	new label caption="Ready."
	new spacer stretch=1
	new button caption="Close"
}
```

One spacer first pushes everything below it down; one at each end centres the
run. A spacer with `height` instead of `stretch` is a fixed gap.

## Spacing and margins

`spacing` is the gap between children, in units, and is **rounded down to a whole
row** — a box on a cell surface cannot open half a row between two children.

```
new panel layout=vbox spacing=16 children={ … }
```

A box has no wire spelling for contents margins. Where a column needs to be
inset from its panel, put it in a panel that has one.

## Decoration is set aside before anything is aligned

A trinket that reserves room for decoration — a button's drop shadow — makes the
column wider by the room it asked for. That room is taken off before alignment
runs, so a trailing-aligned neighbour stops where the button's *cap* stops rather
than reaching into the shadow's column, and a centred child is centred on the
content rather than on the content plus somebody else's shadow.

## See also

[HBoxLayout](HBoxLayout) — the same manager, laid across ·
[Direction and Alignment](Direction-and-Alignment) ·
[GridLayout](GridLayout) · [Panel](Panel) · [Spacer](Spacer) ·
[Common Properties](Common-Properties#units)
