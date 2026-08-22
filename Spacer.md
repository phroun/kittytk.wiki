**Wire name** `spacer`

Empty space. It draws nothing and exists to push other things apart.

```
new panel layout=hbox children={
	new button caption="Help"
	new spacer stretch=1
	new button caption="OK"
	new button caption="Cancel"
}
```

That row puts Help at the left and the other two at the right, because the
spacer takes every unit the row has left over.

---

## Properties

<!-- ktkdoc:props spacer -->
| Property | Type | Default | Meaning |
|---|---|---|---|
| `height` | int | — | Explicit spacer height in units |
| `width` | int | — | Explicit spacer width in units |
<!-- /ktkdoc -->

Plus the [common properties](Common-Properties).

`width` and `height` give a spacer a **fixed** size in
[units](Common-Properties). `stretch` makes it **elastic** instead, taking
whatever the row or column has left over. A spacer with neither takes its
minimum and pushes nothing, which is the usual reason one appears to do
nothing at all.

## Events

<!-- ktkdoc:events spacer -->
`spacer` emits no events.
<!-- /ktkdoc -->

## Spacer or spacing?

Both make gaps, and they are for different jobs.

| | Use |
|---|---|
| [`spacing`](Panel) on the panel | An even gap between **every** child. |
| `spacer` with `width`/`height` | One gap of a known size, in one place. |
| `spacer` with `stretch` | One elastic gap that absorbs the leftover room. |

Reach for `spacing` first — a row that needs a spacer between every pair of
controls is a row that wanted `spacing`.

## See also

[Panel](Panel) — `spacing`, `layout` ·
[Common Properties](Common-Properties) — `stretch` ·
[Separator](Separator)
