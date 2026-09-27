**Wire name** `mdipane`

A pane that hosts child windows inside itself — the classic
multiple-document interface. The windows are ordinary
[Window](Window) objects; the pane arranges them, tracks which is active, and
reports what the user does to them.

```
p=new mdipane background_char="." children={
	a=new window title="Report.txt"
	b=new window title="Notes.txt"
}
sub p active
```

---

## Properties

<!-- ktkdoc:props mdipane -->
| Property | Type | Default | Meaning |
|---|---|---|---|
| `background_char` | string | — | Background fill character |
| `children` | collection | — | The windows this pane hosts, and one trinket behind them. |
| `pattern` | flag | `false` | Draw a pattern background |
<!-- /ktkdoc -->

Plus the [common properties](Common-Properties).

## Events

<!-- ktkdoc:events mdipane -->
**`active`** — The active child window changed, including to none.

| Field | Type | Meaning |
|---|---|---|
| `trinket` | uint | The pane's object ID. |
| `window` | uint | The newly active window, or 0 when none is. |
| `title` | string | The active window's title; absent when none is active. |

**`minimize`** — A child window was minimized to the dock.

| Field | Type | Meaning |
|---|---|---|
| `trinket` | uint | The pane's object ID. |
| `window` | uint | The minimized window. |
| `title` | string | The window's title. |

**`remove`** — A child window left the pane.

| Field | Type | Meaning |
|---|---|---|
| `trinket` | uint | The pane's object ID. |
| `window` | uint | The window that left. |
| `title` | string | The window's title. |

**`restore`** — A minimized child window was restored.

| Field | Type | Meaning |
|---|---|---|
| `trinket` | uint | The pane's object ID. |
| `window` | uint | The restored window. |
| `title` | string | The window's title. |
<!-- /ktkdoc -->

## Some of those are verbs, not properties

Most of this table is not state. `tile`, `cascade`, `next`, `prior`,
`restore`, `minimize` and `remove` are **actions**: writing one makes
something happen, and there is nothing to read back afterwards.

So they are not properties, and they are not written with `set`. There is no
"is it tiled" to ask for, and a spelling that reads like state invites the
question. They are `do` statements:

```
do p tile
do p cascade
do p next
```

They come in two shapes.

**Actions about the pane** — `tile` `cascade` `next` `prior` — act on the
whole of it and take nothing.

**Actions about one window** — `restore` `minimize` `remove` — name which,
with `window=`. The number is one the reply gave you; see below for getting
it:

<!-- ktkdoc:noexec -->
```
do p minimize window=1042
do p restore window=1042
do p remove window=1042
```

A window that is not in this pane is rejected rather than ignored:

```
do p restore window=9999
  ->  restore: no window 9999 in this pane
```

The id has to be an object id, and it has to be there at all:

```
do p restore window=big
  ->  restore: window= expects an object id

do p restore
  ->  restore: expected window=
```

And a word this pane does not know is refused rather than ignored, so a
misspelling is answered:

```
do p tilt
  ->  an mdipane does nothing called "tilt"
```

## Getting the window ids

The ids those actions need are not in the build reply. A correlation key
written **inside** `children={…}` does not come back:

```
p=new mdipane children={
	a=new window title="One"
	b=new window title="Two"
}
  ->  the reply carries p, and neither a nor b
```

Surface them with bare reference statements, the same way
[TreeView](TreeView) reaches a nested item:

```
aid=p.a
bid=p.b
```

Those reply with the numbers, and the actions go out against them in a later
batch.

## Children

A pane takes two different kinds of child, told apart by what they are.

**Windows** become hosted windows. Appending later is how a pane spawns one:

```
set p children={ new window title="Third" }
```

**One non-window trinket** becomes the pane's background content — what is
seen behind the windows, in place of the fill character. Only one:

```
new mdipane children={
	new label caption="No documents open"
	new window title="One"
}
```

A second is refused rather than replacing the first:

```
new mdipane children={ new label caption="a"  new label caption="b" }
  ->  mdipane: background content already set
```

Order does not matter — the pane sorts them by type, not by position.

## Background

`background_char` is the character painted behind the windows, and it is
**exactly one
character**:

```
new mdipane background_char="."
new mdipane background_char=".."  ->  background_char: expected exactly one character
new mdipane background_char=""    ->  background_char: expected exactly one character
```

`pattern` draws a patterned background instead. A background content trinket
covers both.

## What the events report

`active` fires whenever the active window changes, **including to none** —
`window=0` and no `title` is how an empty pane reports itself. It is the one
to subscribe to for a title bar or a Window menu that tracks the front
document.

The others say what became of a particular window, and all carry `window`
and `title`.

A single user action often produces more than one event, in a meaningful
order:

| The user does | Events, in order |
|---|---|
| minimizes a window | `minimize` |
| restores it | `active`, then `restore` |
| steps to the next window | `active` |
| closes a window | `remove`, then `active` for whatever surfaced |

So a client watching `active` alone still learns the front document changed
when a window closes.

**`remove` supersedes a hosted window's own close event.** The pane owns the
close-complete hook of the windows it holds, so a child window inside a pane
does not report its own closing — the pane does.

## Your own actions do not come back

Driving the pane from the wire raises nothing:

```
do p minimize window=1042
  ->  the window minimizes, and no minimize event arrives
```

The client that sent it already knows. Events report what the *user* did, and
this is the same rule that holds across the toolkit — a wire-side change is
not echoed to the client that made it.

That is worth noticing here in particular, because `tile`, `next` and the
rest look like the sort of thing you might drive from a Window menu and then
expect to hear about. Update your own state when you send the action.

## See also

[Window](Window) — what a pane hosts ·
[Dock](Dock) — where minimized windows go ·
[Common Properties](Common-Properties)
