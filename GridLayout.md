A grid places children by row and column, with spans.

```
new panel layout=grid spacing=8 columns={
	new band id=labels
	new band id=fields stretch=1
} children={
	new label caption="Name:" row=0 column=labels halign=textopposite fill=none
	new textinput row=0 column=fields
	new label caption="Notes:" row=1 column=labels halign=textopposite fill=none
	new editor row=1 column=fields row_span=2
}
```

---

## Bands

A **band** is one track of a grid. Which axis it belongs to is settled by the
block it is written in, not by anything it says about itself: `columns={…}`
runs left to right, `rows={…}` runs top to bottom.

<!-- ktkdoc:props band -->
| Property | Type | Default | Meaning |
|---|---|---|---|
| `id` | word | — | Name children place themselves by (row=, column=). Blank leaves the band reachable only by its position. |
| `max_size` | units | `-1` | How far the band grows, in units. -1 is no limit; 0 collapses the track while its boundaries stay. |
| `min_size` | units | `0` | Floor across the band -- width for a column, height for a row -- in units. |
| `stretch` | int | `0` | Weight with which this band takes what is left over; 0 takes none of it. |
<!-- /ktkdoc -->

A band takes its index from its position, so a form never writes a track number
down. Give one an `id` and children place themselves by naming it, which
survives an insertion ahead of it that a number would not.

**Bands are optional.** Rows and columns are implied by what children place
themselves in, and a track nobody declared has no stretch and no minimum. Declare
bands when a track needs one of those, or a name.

**`layout=grid` comes first.** `columns`, `rows` and `spacing` all belong to the
layout manager, so there has to be one before they are written:

```
new panel columns={ new band } layout=grid
  ->  columns: set layout=grid before columns
```

## Placing children

Four [common properties](Common-Properties) put a child in the grid:

| Property | Type | Default | Meaning |
|---|---|---|---|
| `row` | int or word | `0` | The row this child occupies: an index, or a band's `id`. |
| `column` | int or word | `0` | The column this child occupies: an index, or a band's `id`. |
| `row_span` | int | `1` | How many rows it covers. |
| `column_span` | int | `1` | How many columns it covers. |

**A child that states none of them lands in a row of its own**, in column 0, so
a grid nobody has placed anything in reads down the page like a column. Once a
child states *any* of the four, the ones it did not state are 0 — a child with
`column=fields` and no `row=` is in row 0.

**A name beats an index.** A child that names a band the grid has is put in that
band whatever `row=` or `column=` says, which is what lets a track be inserted
without renumbering the form. A name that matches no band falls back to the
index. Placement is settled on every layout pass, so a child may be written
before the band it names, and `set` may move a child a later build placed.

Two children given the same cell both go there and overlap; a grid does not
flow. There is no way to declare an empty trailing row other than putting
something in it — a [Spacer](Spacer) does the job.

## Which side column 0 is on

**Columns run the way the direction reads.** In a panel that is `direction=rtl`,
or that inherits one, column 0 is the **rightmost** and the columns count
leftwards; rows count downwards in every direction.

```
new panel layout=grid direction=rtl columns={
	new band id=labels
	new band id=fields stretch=1
} children={
	new label caption="שם:" row=0 column=labels halign=textopposite fill=none
	new textinput row=0 column=fields
}
```

The band that was written first is still the label column, and the field is still
beside it — the pair is simply read from the other end. Bands keep the widths and
the `stretch` they were given, and a spanning child still covers the tracks it
named.

What moves is the **cell**. Where a child sits inside its cell is its own
`halign`, resolved separately, so `halign=opticalleft` in a right-to-left grid
still puts the child against the left edge of whichever cell it landed in.

Pin a grid with `direction=ltr` where its columns must not turn over.

## Sizing

A track is as wide as the widest child that occupies exactly **one** of it, or
its band's `min_size`, whichever is larger. A child is measured at its size
hint, raised to its own `min_width` / `min_height` and held to its own
`max_width` / `max_height`. Rows work the same way down.

What is left over is divided among the bands that carry a `stretch`, by weight:

```
new panel layout=grid columns={
	new band                 # takes what its children need
	new band stretch=1       # and this one takes the rest
} children={ … }
```

Stretch is per **band**, not per child: a grid does not read a child's own
`stretch` property. A child that wants a share of the leftover gets it by being
in a band that has one.

**A spanning child sets no single track's size** — it is not one column's or one
row's to hold. It does raise the *run* it crosses when the tracks it spans,
plus the boundaries between them, cannot hold it.

`max_size` caps a band. Where a minimum and a maximum meet, the minimum wins.
`max_size=0` collapses a track to nothing while the boundaries either side of it
stay, which is how a track is hidden without restating the grid.

## Boundaries

`spacing` is the gap between one track and the next, in units. On a cell surface
it rounds **down** to whole cells — a boundary of half a column cannot be
drawn, and it would put every track after it between cells.

Column boundaries follow the same rule a row of a box does, so a form's columns
sit as far apart as the same controls in a row would:

- neither neighbour inline: the configured `spacing`;
- exactly one of them inline: nothing, because the inline child brings its own
  column of air;
- both inline: the boundary **closes up by a column**, since two columns of air
  between two controls is one too many.

A child that *spans* the boundary straddles it and brings no air to it.

Row boundaries are always the configured `spacing`: the air an inline trinket
keeps is horizontal, so nothing collapses down the page.

## Alignment, per axis

Alignment travels with the child, as it does in a box, and a grid places **both**
axes — so a child can fill its column and still sit at the top of its row:

```
new textinput row=0 column=fields fill=h valign=top
```

An axis that fills takes the whole cell along it. An axis that does not places
the child at its own size, by [the seven horizontal words](Direction-and-Alignment)
or by `top` / `middle` / `bottom`. The default is `fill=both`, so a plain grid is
a plain grid of full cells.

## No margins

A grid has no wire spelling for contents margins. Where a grid needs to be inset
from its panel, put it in a panel that has one.

## See also

[VBoxLayout](VBoxLayout) · [HBoxLayout](HBoxLayout) ·
[Direction and Alignment](Direction-and-Alignment) ·
[Panel](Panel) · [Spacer](Spacer) ·
[Common Properties](Common-Properties#units)
