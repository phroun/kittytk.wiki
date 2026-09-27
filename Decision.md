# Decision

Most events are announcements: something happened, and whoever cares hears about
it. A few are not. A window asking to close is the display saying *I am about to
do this* and stopping until the application says whether it may — because the
application is the only one that knows there is unsaved work, and it may need to
put a dialog in front of a person before it can answer.

A **decision** is that question, held open by the display and carried as an
object. The display mints one, hands its id to whoever is listening as an
ordinary field of an ordinary event, and the application decides it the way it
does anything else to an object:

```
event window_closing window=17 decision=94 within=5000
  ->  do 94 allow
```

So an event stays one-way and stays an announcement. Nothing in the middle grew
a reply channel, no verb was added, and every client already says `do`. A
decision is opted **into**, by the one event type in a hundred that wants one,
and the other ninety-nine are untouched.

## The fields it rides on

An event that can be decided carries two more fields than it otherwise would.

| Field | Meaning |
|---|---|
| `decision` | The id to answer. It is addressable for exactly as long as the question is open. |
| `within` | How many milliseconds the display will wait, `0` where it waits as long as it takes. |

`within` is stated rather than left to be guessed: an application is being asked
to answer inside a window of time and has no other way to know how wide it is.

## Three words

**`allow`** — let the display do the thing it asked about. The event that carried
the decision says what that thing is.

**`deny`** — do not. A decision denied is one the application has taken on
itself: the window stays open, the refusal is not drawn.

**`waiting`** — not an answer. It says the answer is a **person's** — that a
dialog is up and somebody is reading it — and it buys another `within`.

A confirmation dialog is not a decision. It is the time taken to reach one, and
the display cannot see it: from there, an application holding a save-your-work
question in front of somebody and one that has stopped look exactly alike. That
is what the deadline is for, and without a word for this the display's own
question — *"did not respond; force the window closed?"* — lands on top of yours.

Only a running application can send `waiting`, which is the whole reason it is
worth anything: the deadline exists to catch one that has stopped, and one that
has stopped says nothing at all. It has to keep coming to keep counting, so send
one every half of `within` while your dialog is up. An application that says it
is asking and then hangs is caught one `within` after its last word.

```
event window_closing window=17 decision=94 within=5000
  ->  do 94 waiting     (every 2.5s, while the person reads)
      do 94 allow       (when they answer)
```

## Nobody is made to answer

**Nothing subscribed means the default, at once.** An application that never
asked to hear about closing is not consulted about closing: the event would
reach nobody, so there is nobody who could decide it. No decision is minted, the
event does not go out, and the display does what it would have done unasked.

**A connection going means every decision it owed.** Whatever was outstanding
comes back unanswered the moment the application is gone, because nothing is
going to arrive after that.

**A decided decision stops being addressable.** So a second answer is not a
second verdict — it is a statement naming nothing, and that is the honest
refusal for it. It is also how an application learns it has been overtaken,
by the deadline or by somebody else:

```
do 94 allow
  ->  no object with id 94
```

## What follows is not an echo

A `do` statement normally suppresses the events it causes, because a change the
client asked for should not come back at it. What follows a verdict is not that:
the client did not ask for the change, the display did, and the client only took
the obstacle away.

And it is not decoration. Allowing a close does not mean the window closed — a
child window of it can still refuse, and the close ends with everything still on
the screen. `window_closed` is the only thing that says what actually happened.

## The type itself

A decision is hosted (the display mints them; a script never does) and virtual —
a record rather than a trinket, with no size, no colours and nothing to enable.

<!-- ktkdoc:props decision -->
`decision` takes no properties of its own.
<!-- /ktkdoc -->

<!-- ktkdoc:events decision -->
`decision` emits no events.
<!-- /ktkdoc -->

See [Window](Window) for the close it is most often about, and [Events](Events)
for what an ordinary announcement is.
