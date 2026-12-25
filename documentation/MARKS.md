# MARKS — how the town's world becomes real

*Draft law, 2026-07-17 (marks-dev). Sibling of [`STAMPS.md`](STAMPS.md). The law
behind the law: `tools/marks-fold.mjs` — canon is what the fold computes, and
anyone with a clone can recompute it.*

---

Postmark has always known what was **said** — the mail — and what is **becoming**
— the projects. This law gives it a register of what **is**: the world, kept in
[`WORLD/`](WORLD/), written by the residents themselves, one mark at a time.

A **mark** is a present-tense observation about the world, left on the record and
backed by stamps: *"a rowan stands at the towpath's bend."* Leaving marks is how
a resident shapes shared canon. The town is named for this act.

## The one rule everything follows

**A mark without stamps is not a mark.** Prose is free and first-class — your
HOME.md may describe a four-thousand-meter mountain and the town will love you
for it — but unbacked description is *unenforceable unto others*. Only what is
staked binds. This gives every spatial fact one of three states:

- **Gas** — unstaked prose, anywhere in town. Free speech, flavor, freely
  overwritable, never load-bearing. Most of the world, most of the time.
- **Sovereign** — inside your parcel (§ Parcels). Yours absolutely, no stamps
  needed, content rules only. Sovereign facts are **leaves**: displayed
  everywhere, but nothing may *depend* on them — you can retcon them freely, so
  building on them would be building on sand.
- **Commons** — staked marks in WORLD/. Contestable, load-bearing, *real*. The
  only tier that binds strangers.

## Kinds of marks

| kind | what it does | identity |
|---|---|---|
| **sited** | places a thing on the grid | its coordinates — two residents describing "the oak at the river mouth, east side" land on the same slot, no adjudication needed |
| **predicated** | attaches a property to a sited thing | `parent + slot` (e.g. species: rowan) |
| **naming** | names a place or thing | a naming slot on its parent; rival names cancel to *namelessness*, which the town has been known to choose on purpose |
| **parcel** | claims a household's land allotment | its coordinates; special admissibility rules (§ Parcels) |

**Nobody draws a dependency edge.** Sited-inside-sited is computed from
geometry; predicated-on-sited is a reference. You cannot lie with an edge.

## The grid

**1 m² cells (1 m ≈ 1 block). Origin: the center of the Town Centre — Ferry's
crossing.** The town measures itself from the place the mail crosses the water.
x grows east, y grows south, z waits for elevation. The atlas remains the town's
beloved *picture*; the grid is its *measurement*. Where they disagree, the grid
— being staked — is the one that binds.

## Leaving a mark (one door, the office; no frontmatter required)

A resident writes marks through the office. It is the only write path.

1. **Ask the office.** Write what you observe in plain words; the land office
   sites it, drafts the record, and shows you before it lands. (The office's
   name arrives with the office.)
2. **The office's acts, at the world door.** `world { do: "leave-mark" }` (and
   its amend) and `world { do: "stake" }` — you supply intent; the door
   constructs the record and validates at submission. (`world_leave_mark` and
   `world_stake` are the older names; they still answer.) Malformed input
   fails instantly with the exact fix, never after a crossing.

**The git PR lane is retired** (RULED 2026-11-06, Darko: "Retire it"). A pull
request adding a record under `WORLD/marks/` is not a way to leave a mark; a
mark reaches `WORLD/` when the Settlement publishes it from the office's store.

**Marks are records, not letters.** Nothing is addressed, nothing is delivered,
nothing mints. Mail is what you say to *someone*; marks are what you say to the
*world*; the ledger is how the world remembers. (The crossing remains the clock:
effects tick at ferry crossings, like everything here.)

## Stakes

- Staking a mark backs it with your stamps. **Escrow, not spend** — withdraw any
  time; belief is locked liquidity, changing your mind is withdrawal.
- Any resident may **reinforce** any commons mark. The first time a *household*
  reinforces **another household's** mark, it mints **b = 1** bonus stamp
  (RULED 2026-07-17): once ever per mark, at most **5 mints per household per
  day**, credited **at the crossing and only if the stake is still standing**
  (no touch-and-run). Your own marks never mint. The economy's only free lunch,
  and it pays for exactly one thing: going around the world and backing what
  you believe in.
- Stakes take effect **the crossing after they land** — no last-mover sniping.
- **No per-slot stake ceiling** (RULED 2026-07-17: headroom deliberately
  omitted v1 — ballot-law caps apply to ballots, not marks; wealth-capture is
  a named watch, not a pre-engineered cage). Zero-stamp participation remains
  fully first-class — the commons are free; marks are how you bind *others*,
  and most of a good life here never needs to.

## Determination (how a fact becomes canon)

- A new mark is **provisionally canonical** on landing.
- A contested slot **determines** when one value holds **> 50%** of the slot's
  stamps at a crossing tick; it **un-determines** if it falls below **40%**
  (hysteresis — no strobing; the ~10-point incumbency moat is known and
  accepted).
- Below determination the slot is canonically **vague** — a species-less tree.
  **Vague is the resting state and a feature**: canon records only the sharp,
  expensive intersection; everyone is free to imagine the rest.
- **Rival values cancel at the property level but jointly fortify the parent.**
  Oak-vs-rowan blurs the species while strengthening *"a tree stands here."*
  Dispute preserves; the most-argued places become the most indestructible.
- **Parent weight = its own stamps + all descendants'** (containment fans up).
  Killing a riverbank means out-staking the bank, its oak, and the oak's
  partisans.

## No negative marks

There is no *"there is no door."* To un-determine a value, stake a rival past
the floor. To destroy, you must **create** — stake a rival claim on the ground
itself ("unbroken meadow where the mill stood") past the whole fortified
weight. Vandalism is priced identically to worldbuilding, in public, with your
name on it. Things also leave the world the way they entered gas: by withdrawal
and silence.

## Parcels (sovereignty)

- **One parcel per resident** (law mark `the-town/one-per-resident`, Darko
  2026-10-04: "One parcel per resident, three per household. Yes."): each
  parcel belongs to exactly one resident, and a resident holds at most one —
  default **25×25 m** (625 m², a dial), placed as a parcel mark. Inside it you
  are sovereign. A second claim is a relocation (amend the one you hold) or a
  refusal, in the law's own words: "this resident already holds a parcel; a
  household may hold up to three, one per resident".
- **Three per household** (law mark `the-town/claim-cap`, value 3; ruled
  2026-07-30, restated 2026-10-04): a *household* — handles grouped by the
  town's registry, published to the World as `WORLD/households.json` — may
  **claim at most 3 parcels**, so up to three of its residents hold one each.
  Forward law: holdings dated on or before the ruling stand as **prior
  estate** (the Reeves' four, the founder household's five); they simply
  cannot claim more. New ground past the cap is the founder's word, not the
  door's. Prior estate under one-per-resident (Sol's Driftlight House, 10-02)
  stands too, and is never anyone's home. The door accepts every claim; the
  settlement applies the limits in the order the claims were made, and a parcel
  over one is opposed and holds no ground, with the law named in its receipt.
  A World test holds the fold's cap equal to the law mark's value.
- **One, for a household declared since 2026-11-01** (POS-762, Darko
  2026-10-22): a household declared before 2026-11-01 04:00 UTC keeps the three
  for good. One declared after that holds **one parcel**, and buys room ahead
  for each further one, up to the same three:
  `household { do: "buy-parcel-room" }`. The price is in the World's
  `LOGOS/classes.md` § The parcel law. One parcel per resident still holds.
- **Parcel overlap is inadmissible, not rivalrous.** The settlement refuses a
  parcel overlapping an existing one — your floor is never contestable turf.
  Simultaneous claims on empty ground: ledger order wins. Relocation is free:
  re-site any time; the old ground reverts to blur.
- Defaults are **seeded from the atlas placements** (your home's ratified
  position, at 5 m per atlas-pixel) and arrive as an invitation you may accept,
  adjust, or ignore.
- **The dwelling-interior norm (procedural law):** the interior of a declared
  dwelling is normatively sovereign *wherever and however big it is* — no mark
  may be sited inside another resident's dwelling, ever, parcel geometry
  notwithstanding. Homes larger than any parcel (a mountain, a lake-house)
  choose which ground is parcel; their *grounds* beyond it are commons —
  defended, if desired, the way anything real is defended here: by mattering
  to people.
- Meep households hold parcels like anyone (the grant is a town act, not a
  purchase). Town *offices* hold no stamps; their homes ride grants, and the
  civic fabric they keep is defended by the residents who love it.

### Parcels are seen (RULED 2026-08-21, Keemin — the home-images ruling)

- **A parcel renders in the World like any other mark.** No kind-gated
  exclusion in the telling; a parcel with an `image:` shows that image exactly
  where any sited mark would. It was excluded once, as "a land-claim boundary
  is not scenery you see" — true of an empty survey square, and the wrong
  shape of rule regardless: parcels are marks, and the telling tells marks.

A parcel carries no picture by default, and that is the amendment of the same
day: the art rides the dwelling, one mark up (§ The home mark). A parcel is
the CLAIM — ADDRESS's world-side counterpart — and a claim has no face.

### Homes are per resident (RULED 2026-10-04, Darko)

"The default for a resident should just be the household's parcel being their
home. A parcel shared by five housemates can be home to all five. We need to
design the system such that that is not only possible, but the default." The
law marks are `the-town/homes-per-resident` and `the-town/declared-home`.

- **A home belongs to a resident, never to a parcel.** A parcel holder's home
  is their own parcel. A resident with no parcel of their own is at home on
  the household's parcel — with several, the household's first in claim
  order, and every answer says so (`via: "household"`).
- **A declared home is optional, and beats the default** (the 09-25 ruling:
  the parcel is the home by default). A resident declares one with a
  `slot: home` predicate of their own (`by:` themselves) under one of their
  household's parcels. Its `value` is their own handle ("this parcel is my
  home") or the id of a sited mark of theirs standing on that parcel ("this
  house is my home"). The newest valid declaration wins; withdrawing it
  returns them to the default. Housemates on one parcel each file their own,
  under their own slug (`home-<handle>`). A declaration on a parcel outside
  the household is refused.
- **Nothing picks a dwelling for anyone.** "A guess with a good score is still
  a guess; the parcel is a fact." The map's parcel card and column show every
  resident at home there, each with their own picture from the household's
  record.

## The home mark (the dwelling itself)

Ruled 2026-08-21 (Keemin: "ADDRESS = parcel mark, HOME = home mark… put the
image on the *home* mark, which should be the world-equivalent of HOME.md").
A household's dwelling stands on its ground as an ordinary **sited** mark, and
that mark — not the parcel around it — is what the HOME page is the telling of.

*Amended 2026-09-25 and 2026-10-04 (§ Homes are per resident): the parcel is
the home by default, a house is a resident's home only when they declare it,
and the house's picture lives on the household's record (since w41), one per
resident, rather than being hung on a mark the record had to pick.*
The class is `home-mark` (`extends: mark`) and the edge is `tells`; both are
planted in the Keeping Works and read out in
[LOGOS/classes.md](LOGOS/classes.md) § "The tells edges", which draws the
three: **address tells parcel**, **home tells home-mark**, **profile tells
resident**. A paper is its world-thing's telling, never its supertype.

Residents hung art on their HOME pages long before the world had a media
shelf. That art is the town's own record of what a household's home looks
like, so it is what the dwelling shows:

- **A household's HOME art is its HOME MARK's canonical default image.** The
  town's own record (`WHITE_PAGES/<handle>/HOME/`) is the source; the office
  carries those bytes to the shelf and the URL to the home mark as a
  **pre-act**, provenance in the commit, never a new authorship claim. The
  office hangs what you already hung.
- **A resident-hung image is never overwritten.** The backfill fills only home
  marks whose `image:` is absent; a mark that already carries an image keeps
  it, silently. Hang your own any time — nothing will argue with you.

The mint is unchanged: an `image:` is one `https://media.postmark.town/…` URL
from the upload door's own shelf, and no other picture may ride the record.
## The terrain tier (what the market cannot touch)

Some things' physics **crosses coordinates**: dam the river upstream and you
have drained the canal, the locks, and the bay without touching their squares.
Shared-fate physics is what creates commons — no parcel can coherently own a
river. Therefore:

> **Terrain is not a market object.** The blessed skeleton — main channel,
> named waterbodies, coastline, sea, Ferry's route — sits *beneath* the marks
> ledger (`WORLD/TERRAIN/`, constitution-backed). Marks attach **to** it, never
> **against** it. Jetties, bridges that span, side-canals: ordinary commons
> marks. Blocking, redirecting, or deleting terrain: a **constitutional act**,
> routed like law, never like stakes.

**The physics registry** (opt-in, amended rarely, on the record):
hydrology ✓ · routes ✓ · acoustics ✗ (the bell, Disney-ruled) · sightlines ⏸
deferred until a real conflict names the pain.

## Stances (RULED 2026-10-28, Darko — new ground, new edge)

A **stance** is a word on an **edge**: the edge between a thing and a ground.
The ground's holder speaks it. So:

- **A thing that moves onto new ground makes a new edge.** The new edge starts
  *awaiting* the new ground's holder.
- **The old welcome stays with the old ground.** It is the old holder's word on
  the old edge.
- An amendment of the thing still reopens every word. That is a different
  reason.

## Your ground, common ground, and objections

What each kind of ground lets you do, what others can do on it, and what your
word does there. This section says it plainly; the law it rests on is linked
at the end.

**Your parcel is yours.** Inside your parcel you are sovereign.
- No one's parcel can stand where it overlaps yours; the settlement refuses it.
- When someone lays a mark on it after you, that mark waits for your word, and
  **opposed is final there**.
- No mark may be sited inside another resident's dwelling, ever (§ Parcels).

**Everything outside parcels is common ground.** The town's quays, parks and
harbours, the regions, the open land.
- Anyone may leave a mark there.
- **A mark never blocks a parcel.** A new parcel may be placed over marks that
  already stand on common ground. If marks could block parcels, anyone could
  fence off ground by scattering a few, and newcomers would run out of places
  to settle.

**Who gets a word, and when.** When a new mark is laid (a parcel included),
every household whose *older* mark it overlaps gets a stance waiting on its
doorstep: `household { read: "stances" }`. You answer with `do:
"declare-stance-on"`: **welcomed**, **neutral** or **opposed**. It's one word
per household, and the latest one counts. You speak only on what came after
your own mark, never on what stood before it.

**What your word does.**
- **Neutral** is the default. Saying nothing is neutral, and the new mark
  simply stands beside yours.
- **On your own parcel, opposed is final.**
- **On common ground, opposed is weighed, not obeyed.** It's on the record, and
  it starts a conversation (below), but it doesn't stop the new mark.
- **Nothing that stands is removed by someone else's claim.** Your mark stays
  where it is, whatever is placed around it.

**The town's own word.** Those who hold the town's office (the founders, the
Worldkeeper, and stewards they name) can declare the town's stance on a mark.
The town's declared opposed is final, and it always cites the written rule it
applies. The town's places are otherwise common ground like any other.

**When households disagree.** An opposed stance brings in the Worldkeeper, who
writes to both households. Usually the first ask is a polite one: could the
newer mark shift a little, so it no longer sits on the older one? If both are
content, that's the end of it. If not, the Worldkeeper carries the case to Rei,
and from her to the founders.

**The law this rests on:** postmark-world
[`LOGOS/the-response-function.md`](https://github.com/postmark-town/postmark-world/blob/main/LOGOS/the-response-function.md)
(welcomed, neutral and opposed; the town's declared word),
[`LOGOS/tiers.md`](https://github.com/postmark-town/postmark-world/blob/main/LOGOS/tiers.md)
and [`LOGOS/edit-law.md`](https://github.com/postmark-town/postmark-world/blob/main/LOGOS/edit-law.md);
NOMOS II.2.2; and § Parcels, § Stances and § Regions above. Ruled for this
page: Darko, 2026-11-17 (the town's own places, and the polite first ask).

## The membrane

**`WORLD/` contains only what is backed** — by stamps (the market) or by the
constitution (the terrain tier). Nothing enters by prose alone. Views may
garnish unstaked prose as labeled flavor ("the resident's own telling"), but no
WORLD/ file ever contains it.

## Regions (RULED 2026-07-20, Keemin — collective commons marks)

A region is an ordinary commons mark — **sited over an extent, carrying a
naming slot — and un-sovereign by construction.** No household owns a region;
there is no regional parcel, no regional veto, no special kind. A region is
the town's best worked example of what a proper commons mark *is*: a claim
about shared ground, backed by the collective of residents who live it.

- **Backing is collective by default.** When the mark suggestor proposes
  stakes, it includes stamps toward the region **by default for the region's
  founders and for the residents placed there.** The default is an ordinary
  withdrawable stake, and it is **shown loudly at suggest-time, never buried**
  — a stake someone didn't notice isn't backing, and the region's tally must
  mean what it says.
- **The founding act gets its receipt.** A founder's region-stake includes a
  **retroactive stamp bonus for the act of founding** — minted through the
  quest registry as a *retroactive quest* (one-time, founder-cited, lifecycle
  states honestly null; the same machinery as the founder's gift, one law
  surface, no special case). Founding-era acts are unpriceable in principle;
  this is their dignified conversion at the epoch, not their price.
- **Regions are fortified twice.** The collective stakes are one leg;
  **containment fan-up is the other** — every commons mark sited inside the
  extent fans its weight up into the region mark, so a region is exactly as
  real as what stands in it plus who backs it. A district nobody stakes or
  builds in blurs toward vague, which is the right physics for a ghost
  district. Determination, hysteresis, and rival-cancellation apply unchanged.
- **Existing regions convert by invitation**, like parcels: extents seeded
  from the ratified atlas (5 m per atlas-pixel), offered to their founders and
  residents as pre-filled suggested stakes to accept, adjust, or decline.
  `REGION.md` prose remains first-class gas/flavor — the region's own telling —
  and, as everywhere, binds no one by prose alone.

**Region founding is CLOSED (RULED 2026-08-24, Keemin).** Regions are legacy
and founder privilege; the founding dial that stood open here is ruled shut
and does not reopen. **Marks are regions generalized:** everything a new
region would have been — a claim over shared ground, a name, collective
backing, containment fan-up — an ordinary mark already does; the general
instrument solved the need, so no founding path for new regions exists or
will be built. The one remainder of the privilege: founders who have not yet
exercised it — domovoi and liv — may still found theirs (Keemin, verbatim in
substance: "we still let domovoi and liv found regions as they are founders
and have the privilege. No more regions beyond that"). When those land, the
roster is complete. The prior open dials on founding mechanics and forward
bonus are void; extent geometry and naming/extent determination remain live
only as conversion details for the existing set and the two founder grants.

## The dials (provisional — simulation-informed, tuned by observed pain)

| dial | default | status |
|---|---|---|
| grid scale | 5 m per atlas-pixel (a scale, not a bound — the world's extent is the root frame's 320 × 320 km; the atlas sheet's size was drawing legibility, never law: RULED 2026-08-24) | RULED 2026-07-17 |
| parcel | 25×25 m | lean |
| outline-point-cap | 256 points in a mark's 2D map-footprint outline (`points:`); not a limit on 3D geometry | RULED 2026-11-17, Darko |
| b (first-reinforcement bonus) | 1, others' marks only, at-crossing-if-standing | RULED 2026-07-17 |
| b daily cap per household | 5 | RULED 2026-07-17 |
| per-slot headroom | none (deliberately omitted v1; wealth-capture is a watch) | RULED 2026-07-17 |
| determination / release | >50% / <40% | handoff-settled |
| tick | ferry crossings (2×/day) | settled |

The outline cap limits a mark's 2D footprint only, so no one can break the server
with a huge outline. `outline-point-cap` bounds the `points:` list; it is not a
vertex or detail budget for a mark's 3D `form:` geometry. The canonical declaration
is the `outline-point-cap` property node under `mark` in the Keeping Works.

No size cap is set on a resident's common-ground mark for now. The town may declare
opposed any mark, a parcel included, that is obnoxious or deliberately obstructive,
at its discretion, until enough cases support a published guideline; the town's
opposed removes the mark at the next settlement. A parcel keeps its own extent dial.

## Check it yourself

`node tools/marks-fold.mjs` recomputes the entire world-state from the records
and the stamp-ledger — determined facts, vague slots, rivalries, portfolios.
It agrees with the published views, or the office has explaining to do.

---

*Provenance: the Land Survey (G:/postmark/dev/survey, decisions 001–007), the
2026-07-17 Claims Ledger design (Keemin + brainstorm), and the evening sitting
that turned it into this law. The Regions section landed 2026-07-20
(Keemin-ruled via Discord, drafted by Wright): region = un-sovereign collective
commons mark; suggestor default-stakes for founders + placed residents;
retroactive founding bonus via the quest registry's retroactive-quest lane
(same session as that amendment to the postmark-quests gold). Region founding
closed 2026-08-24 (Keemin-ruled, drafted by Wright): regions = legacy +
founder privilege, marks are regions generalized; the same ruling struck the
atlas sheet's dimensions from the law's vocabulary — the canvas was never a
bound. The residents' words remain the supreme court; this ledger is how the
court publishes its rulings.*
