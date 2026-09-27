**Wire name** `listview`

A single-column list of selectable rows.

```
l=new listview items={
	new item caption="Alpha"
	new item caption="Beta"
	new item caption="Gamma"
} selected=0
```

---

## Properties

<!-- ktkdoc:props listview -->
| Property | Type | Default | Meaning |
|---|---|---|---|
| `display` | string | — | The record field shown in each row. |
| `items` | collection | — | The rows in the list. |
| `ledger` | flag | `false` | Alternate non-selected rows in the ledger colors. |
| `selected` | int | `-1` | Selected row index (-1 = none). |
| `source` | string | — | Where the rows come from: source:<name>, or a bundle key. |
| `trouble` | flag | `true` | Draw a refusal as a line of its own, above the rows. |
| `value` | string | — | The record field a row stands for, where it is not the one shown. |
<!-- /ktkdoc -->

Plus the [common properties](Common-Properties).

Rows go in `items=`, each one the shared virtual `item` type, whose
`caption` is the row text. The same `item` builds a [TreeView](TreeView) and a
[ComboBox](ComboBox); nesting items is a tree's business, and a list rejects
it.

<!-- ktkdoc:props item -->
| Property | Type | Default | Meaning |
|---|---|---|---|
| `caption` | string | — | Row or node display text. |
| `editable` | flag | `true` | Whether this row joins the row editor; !editable holds one row out of a column that is otherwise editable. |
| `expanded` | flag | `false` | Node expanded (tree nodes). |
| `items` | collection | — | Nested items, which make this one a tree node. |
<!-- /ktkdoc -->

`expanded` is there because the type is shared. It means something to a tree
and nothing to a list, which has no branches to open.

Being virtual, `item` takes none of the [common properties](Common-Properties)
— there is no `fg` or `stretch` on a row. Colour a list through the list.

## Events

<!-- ktkdoc:events listview -->
**`activate`** — A row was activated — double-clicked, or Enter on the selection.

| Field | Type | Meaning |
|---|---|---|
| `trinket` | uint | The list's object ID. |
| `selected` | int | Index of the activated row. |

**`change`** — The selection moved.

| Field | Type | Meaning |
|---|---|---|
| `trinket` | uint | The list's object ID. |
| `selected` | int | Index of the newly selected row, or -1 for none. |

**`trouble`** — Something this list asked for was refused — a source it named, or a scope of it. The list goes on showing what it has.

| Field | Type | Meaning |
|---|---|---|
| `trinket` | uint | The list's object ID. |
| `text` | string | Why, in the words of whoever refused it. |
| `at` | int | The row it was asking about, or -1 where it was asking about none. |
| `decision` | uint | The decision to answer about THIS refusal: `do <id> deny` and the list draws no line, because you have shown the reader yourself; `do <id> allow` and it draws its own. Answer promptly — the line waits, and appears anyway shortly if nothing comes. `trouble=false` is the same thing said once about every refusal. |
| `within` | uint | How many milliseconds the list will wait for the answer before drawing its own line. Short: this is a line on a screen, not a question for a person. |
<!-- /ktkdoc -->

`change` is the selection moving — by arrow key, by click, or by an
application `set`. `activate` is the user *choosing* a row: double-click, or
Enter on the selection. A list that opens something wants `activate`; a list
that drives a detail pane beside it wants `change`.

## Getting `selected` right

`selected` indexes rows that have to exist already, and properties apply in
the order they are written. Out of order it does **not** error — it quietly
lands somewhere else:

```
new listview selected=2 items={new item caption="A"; new item caption="B"; new item caption="C"}
  ->  selected = 0

new listview items={new item caption="A"; new item caption="B"; new item caption="C"} selected=2
  ->  selected = 2
```

Both build the same three rows. Only the second honours the index you asked
for, and there is no error at build time — just the wrong row highlighted
later.

Writing `children` first is enough in one statement. Where the same list is
built more than once, a [template](Templates-and-Aliases) settles it for
good, because a template's children are applied before any instance's
properties:

```
template Sizes=listview items={
	new item caption="Small"
	new item caption="Medium"
	new item caption="Large"
}
lv=new Sizes selected=2
```

The order is now the template's business rather than each caller's.

The same applies to [ComboBox](ComboBox) and [TreeView](TreeView).

## Selection

`-1` means nothing is selected, and an empty list reports `-1`. A client's
handle mirrors the value, so reading it is local:

```go
l := ui.ListView("l")
l.Selected()          // the replica's index
l.Select(2)           // write through
l.OnChange(func(i int) { … })
```

## Keys and mouse

| | Does |
|---|---|
| `Up` `Down` | Move the selection. |
| `Home` `End` | First / last row. |
| `PageUp` `PageDown` | A screenful. |
| `Return` | Activate the selection. |
| Click | Select. |
| Double-click | Activate. |

It takes focus by Tab and by click.

## Appearance

**`ledger` and `alternate_rows` are the same switch.** Either one bands the
non-selected rows in the scheme's ledger colors — the green-bar look — and
the selection keeps its own colors either way.

They are not two features that combine. They write the same state, so the
last one written wins:

```
new listview ledger !alternate_rows items={new item caption="A"}
  ->  banding off
```

**Prefer `ledger`.** It is the name [TreeView](TreeView) uses, and the only
one of the two that says what the banding looks like. `alternate_rows` is
kept so existing scripts keep working.

## See also

[TreeView](TreeView) — nesting, columns, sorting, in-place editing ·
[ComboBox](ComboBox) — the same list, collapsed ·
[Common Properties](Common-Properties)
