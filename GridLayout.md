A grid places children by row and column, with spans.

```go
l := layout.NewGridLayout()
panel.SetLayoutManager(l)

l.AddTrinket(trinkets.NewLabel("Name:"), 0, 0)
l.AddTrinket(nameField, 0, 1)
l.AddTrinket(trinkets.NewLabel("Address:"), 1, 0)
l.AddTrinketWithSpan(addressField, 1, 1, 2, 1)   // two rows tall
```

---

## Not yet on the wire

**A grid has no wire spelling.** `layout=` accepts `vbox`, `hbox` and `none`;
`layout=grid` is refused. A grid is reachable from the Go API only, by setting
the layout manager on a [Panel](Panel) directly.

```
new panel layout=grid
  ->  layout: unknown value "grid" (grid arrives later)
```

## Sizing

A column is as wide as the widest **size hint** among the single-column children
in it, or its configured minimum, whichever is larger. Rows work the same way
down. What is left over is divided among the columns and rows that carry a
stretch:

```go
l.SetColumnMinimumWidth(0, 120)
l.SetColumnStretch(1, 1)      // column 1 takes the leftover width
l.SetRowStretch(2, 1)
```

Stretch is per **row and column**, not per child: a grid item's own `stretch`
property is not read. Spanning children do not contribute to any single column's
or row's size — only children that occupy exactly one are measured.

A child's `min_width` and `min_height` reach the grid's own reported minimum size,
but do **not** widen the column during layout, which measures size hints. Where a
child must not be squeezed, give the column a minimum.

## Alignment, per axis

Alignment travels with the child, as it does in a box, and a grid places **both**
axes — so an item can fill its column and still sit at the top of its row:

```go
w.SetLayoutAlignment(core.Alignment{
	H: core.AlignCenter, V: core.AlignTop, FillH: true,
})
```

or, once a grid has a wire spelling, `fill=h valign=top`. An axis that fills
takes the whole cell along it; an axis that does not places the child at its own
size, by [the seven horizontal words](Direction-and-Alignment) or by
`top`/`middle`/`bottom`.

The default — filling both axes — is what a child gets when nothing says
otherwise, so a plain grid behaves as a plain grid of full cells.

## Spacing

`SetSpacing` puts the same gap between every pair of columns and every pair of
rows, in units. Unlike a box, a grid does not round it to a whole cell.
`SetContentsMargins` insets the whole grid.

## Go API

```go
l.AddTrinket(w, row, column)
l.AddTrinketWithSpan(w, row, column, rowSpan, columnSpan)
l.SetRowStretch(row, n)
l.SetColumnStretch(column, n)
l.SetRowMinimumHeight(row, units)
l.SetColumnMinimumWidth(column, units)
l.RowCount()
l.ColumnCount()
l.SetSpacing(units)
l.SetContentsMargins(m)
```

Rows and columns are implied by what is placed: `RowCount` is the largest
row-plus-span anybody occupies. There is no way to declare an empty trailing row
other than placing something in it — a [Spacer](Spacer) does the job.

## See also

[VBoxLayout](VBoxLayout) · [HBoxLayout](HBoxLayout) ·
[Direction and Alignment](Direction-and-Alignment) ·
[Panel](Panel) · [Common Properties](Common-Properties#units)
