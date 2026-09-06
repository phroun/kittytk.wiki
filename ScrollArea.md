**Wire name** `scrollarea`

A viewport onto content larger than itself, with scrollbars.

```
sa=new scrollarea children={
	new panel layout=vbox children={
		new label caption="…many rows…"
	}
}
```

---

## Properties

<!-- ktkdoc:props scrollarea -->
| Property | Type | Default | Meaning |
|---|---|---|---|
| `children` | collection | — | The one trinket this area scrolls. |
| `resizable` | flag | `false` | Content tracks viewport width |
| `scroll_x` | int | — | Horizontal scroll offset |
| `scroll_y` | int | — | Vertical scroll offset |
<!-- /ktkdoc -->

Plus the [common properties](Common-Properties).

`scroll_x` and `scroll_y` are offsets in [units](Common-Properties), and set
where the viewport currently sits.

## Events

<!-- ktkdoc:events scrollarea -->
`scrollarea` emits no events.
<!-- /ktkdoc -->

Scrolling raises nothing. The position is state an application can set and
the user can move; nothing reports the movement back.

## One content trinket

The same rule as [Window](Window) and a tab:

```
new scrollarea children={ new label caption="a"; new label caption="b" }
  ->  scrollarea: only one content trinket (wrap several in a panel)
```

So a scroll area's child is usually a [Panel](Panel) holding the rest.

## `resizable`

By default the content keeps its own width and scrolls horizontally when it
does not fit. `resizable` makes the content track the viewport's width
instead, so it re-wraps rather than scrolling sideways — what a page of
word-wrapped text wants, and what a wide table does not.

## Keys and mouse

| | Does |
|---|---|
| Wheel | Scroll vertically. |
| Drag a scrollbar | Scroll along that axis. |
| Drag past the edge | Auto-scrolls while the pointer is held out there. |

The scroll area takes focus by Tab and by click.

## See also

[Panel](Panel) · [ListView](ListView) — scrolls its own rows ·
[Splitter](Splitter) · [Common Properties](Common-Properties)
