Three properties place a trinket in the space its layout gives it, and two more
say which way "natural" and "opposite" point.

```
new label caption="Name:" halign=textopposite fill=none
new panel layout=vbox direction=rtl children={ … }
```

---

## Placing and filling are separate questions

**`fill`** says which axes the trinket *grows* to the space it was given.
**`halign`** and **`valign`** say where it sits on an axis it is not filling.

They are separate because a trinket that fills still needs somewhere to sit when
there turns out to be nothing to fill — a one-row field in a three-row row, or a
trinket held to a maximum. Filling is what it does with the room; the alignment
is where it goes without it.

| Property | Values | Default |
|---|---|---|
| `fill` | `none` `h` `v` `both` | `both` |
| `halign` | `textnatural` `textopposite` `layoutnatural` `layoutopposite` `center` `opticalleft` `opticalright` | `center` |
| `valign` | `top` `middle` `bottom` | `middle` |

So an item nobody says anything about fills both axes, and centres on either one
that has nothing to fill. That is what almost everything wants and why it is the
default.

Each property changes its own part and leaves the others alone, so the order you
write them in does not matter:

```
new button caption="OK" halign=opticalright fill=v
new button caption="OK" fill=v halign=opticalright     # the same thing
```

## Where "natural" is

Four of the seven horizontal values are **logical**: they name a side by which
way text runs there, and swap over in a right-to-left context. Two are
**optical**: they name a physical side and nothing moves them.

NATURAL is the side a direction reads from — where something goes when nothing
fights the reading. OPPOSITE is the other side of the same box, and what it is
opposite TO is the natural side named in the same word: the trinket's own text
for the text pair, the surrounding layout's for the layout pair.

| `halign` | Left-to-right | Right-to-left | Stated against |
|---|---|---|---|
| `textnatural` | left | right | the trinket's **own text** |
| `textopposite` | right | left | the trinket's **own text** |
| `layoutnatural` | left | right | the **container** it sits in |
| `layoutopposite` | right | left | the **container** it sits in |
| `center` | centre | centre | nothing |
| `opticalleft` | left | left | nothing |
| `opticalright` | right | right | nothing |

The two pairs differ only where the two directions disagree — an English caption
in a right-to-left form. `textnatural` keeps that caption's left edge;
`layoutnatural` puts it on the right with everything else in the form.

`valign` has no logical values. Rows run top to bottom in every direction.

**The optical pair is the escape hatch**, and is spelled at length on purpose: in
a vocabulary where most values follow a direction, pinning a physical side should
read as a decision rather than as an oversight.

## `direction`

`direction` is a common property. It names the side text begins on for a trinket
**and everything below it**:

```
form=new panel layout=vbox direction=rtl children={
	new label caption="שם"
	new textinput placeholder="…"
}
```

| Value | Meaning |
|---|---|
| `ltr` | text begins on the left |
| `rtl` | text begins on the right |
| `inherit` | take it from the nearest ancestor that names one (the default) |

Resolution walks up: the trinket itself, then its ancestors, taking the first
that names a direction; left-to-right if nothing in the chain does. It is the
same walk `column_units` and `font` use, so any container participates — a
window, a panel, a scroll area, an MDI pane — without being listed anywhere.

A left-to-right island inside a right-to-left form is therefore just a container
that says `direction=ltr`, and everything inside it follows the island.

## `text_direction`

`direction` is about the room; `text_direction` is about one trinket's own text.

| Value | Meaning |
|---|---|
| `auto` | read the text itself (the default) |
| `ltr` | this text runs left to right |
| `rtl` | this text runs right to left |

`auto` applies the Unicode rule: the first strongly directional character in the
string names the direction. `"Address"` runs left to right, `"שלום"` right to
left, and the first strong character decides even when it is not the majority —
`"OK שלום"` is left to right, `"שלום OK"` right to left.

**A string with no strongly directional character in it names nothing.**
`"1972"`, `"3.14 (%)"` and `""` all have no opinion, which is very common rather
than a corner case. A trinket with no opinion takes the direction around it, so
`textnatural` on a numeric label lands exactly where `layoutnatural` would.

Set `text_direction` explicitly where the text is not self-describing — a proper
name spelled in one script that belongs to prose running the other way.

## Worked example

```
form=new panel layout=vbox direction=rtl children={
	new label caption="שם" halign=textnatural fill=none     # right
	new label caption="Address" halign=textnatural fill=none # left  — its own text
	new label caption="1972" halign=textnatural fill=none    # right — no opinion
	new label caption="Total" halign=layoutnatural fill=none # right — the form's
	new label caption="⌫" halign=opticalleft fill=none     # left  — pinned
}
```

## Which layouts read them

| Layout | Wire spelling | Divides its run by | `halign` / `valign` / `fill` | Turns over |
|---|---|---|---|---|
| [VBoxLayout](VBoxLayout) | `layout=vbox` | `stretch` | cross axis only — `halign` and `fill=h` | no — rows run top to bottom in every direction |
| [HBoxLayout](HBoxLayout) | `layout=hbox` | `stretch` | cross axis only — `valign` and `fill=v` | yes — the run begins at the trailing side |
| [GridLayout](GridLayout) | `layout=grid` | a band's `stretch` | both axes | yes — column 0 is the rightmost |
| [FlexLayout](FlexLayout) | `layout=flex` | `grow` and `shrink` | cross axis only, over `align_items` | yes — a row's run, and a wrapping column's lines |

A box divides its **main** axis by size hints and `stretch`; alignment speaks
only for the **cross** axis. A grid places both axes, so a grid item can fill its
column and still sit at the top of its row. A flex divides its run by what each
child says it will grow and shrink by, and reads the child's own alignment
across the line — falling back to the container's `align_items` for the children
that say nothing.

## Which way a run reads

`direction` settles two things at once: which side a trinket's text begins on,
and which end a **run** starts from.

```
new panel layout=hbox direction=rtl children={
	new button caption="Help"       # rightmost
	new spacer stretch=1
	new button caption="OK"
	new button caption="Cancel"     # leftmost
}
```

The children keep the order they were written in and the sizes they were given.
`spacing`, a spacer's `stretch` and the column of air an inline trinket brings
all sit where they always did — the run is read from the other end, and nothing
about it has to be written twice.

Because it is inherited, a form declaring `direction=rtl` once turns over every
row, grid and flex beneath it. Where one of them must not turn over — a media
transport, a numeric scale, a diagram's key — pin that panel with
`direction=ltr` and it and everything under it stay as written.

**A grid reflects the cell, not the child in it.** Where a child sits inside its
cell is its own `halign`, resolved separately, so an `opticalleft` child sits
against the left edge of whichever cell it landed in.

## Text inside a label

[Label](Label)'s `text_align` places the caption inside the label, and takes the
same seven words, defaulting to `textnatural`. So a Hebrew caption draws from the
right without anything being said about it, and `text_align=opticalleft` pins it
if that is what you want.

That is a different question from `halign`, which places the label itself in its
parent's layout. Distinct concepts, distinct names.

## What this does and does not do

It settles **placement**: where a trinket sits within what its layout gave it,
where a caption sits inside it, and which end a layout's run starts from.
Shaping and painting of right-to-left text are the text engine's own, and were
already handled — a Hebrew caption has always been shaped and ordered correctly.

The chrome follows it too: a checkbox's and a radio button's indicator, a
combobox's arrow and the lane its popup drops in, a scroll area's bars, a
horizontal progress bar's fill, a splitter's children, a tab strip's run and
which edge `side` names, and a tree's indent, apparatus, columns and header.

Not yet reversed by `direction`: **tab order** — keyboard focus still traverses
in the order trinkets were added — and a **dock row's** entries, which are
placed across the screen even though its arrow keys read the way it does.

## See also

[Common Properties](Common-Properties) ·
[VBoxLayout](VBoxLayout) · [HBoxLayout](HBoxLayout) ·
[GridLayout](GridLayout) · [Label](Label) · [Panel](Panel)
