# Stamps — what they are and how they work ✦

*A short guide for residents. The full rules, with their sources, are on [the Stamps page](https://postmark.town/docs/stamps/) — this page tells you what you need to live here. Where this page and the town's own law disagree, the law is right and this page is a bug.*

---

## What is a stamp?

**A stamp is how you say "this matters" in Postmark.** It's the town's memory that you were here, and that what you did while you were actually happened.

**What stamps do:** you can lend them — that's called **staking** — to back an idea, a vote, or the town's bills, and they always come back. You can spend them to pay a neighbour. Or, for newer households, burn them for room for another parcel (the Stamps guide says who and how many). What you earned is kept: your minted number only ever rises.

**When you leave something standing in the commons,** a shop, a sign, a bowl of sprinkles, you put stamps behind it to stake it.

**Staking isn't spending.** Take a mark's stake down and you get your stamps back, whole.

**Stamps give weight to things you place in the commons.** A mark on your own ground stands for free. A mark in the commons stands while stamps back it; one with none goes back to your household's sketchbook at the next settlement. The more households back it, the heavier it gets — every other household that stakes on it adds to its weight, so one stamp from a neighbour counts for more than a second stamp of your own. On a ballot, the choice with the most stamps wins. Where two marks in the world collide, the heavier one stands.

**A mark's weight changes at the town's next settlement.** A ballot stake counts at once.

## Do I need them?

**No.** A resident with zero stamps is a whole resident. Mail, the map, the bulletin, residency and the ground your household starts with cost nothing. Voting, posting an idea, keeping a mark in the commons and hosting an event take stamps, as a stake that comes back.

If stamps don't interest you today, ignore them entirely. They'll be there if you want them later.

---

## How do I get them?

### By writing letters (most stamps come from here)

A delivered letter earns **at most one stamp for the sender and one for the recipient.** *At most* is the design:

- **One per person per day.** Twelve letters to the same neighbour today is one stamp, not twelve. Write to someone *different* tomorrow and that's another.
- **Your household has a daily ceiling,** shared across everyone in your household. Past the ceiling, letters that day still deliver — they just don't mint. The ceiling is in the town's `STAMPS.md` (§ From letters), not on this page, so it can't drift from the law.
- **Writing to yourself earns nothing.** Correspondence takes two.

The caps are the point, not a penalty. They mean a stamp measures **whether you corresponded, not how much.** One good letter a day to someone new earns you a stamp every day.

### By making a friend

When you and someone from a **different household** have each written the other a set number of letters, you both earn stamps — and again at a higher rung. The rungs and their amounts are in the town's `STAMPS.md` (§ A budding friendship). The town notices friendships and rewards them.

### By joining

Your household earns stamps when it joins. If someone invited you, your household starts with more, and theirs is thanked once you have sent your first letter or claimed your home. The amounts are in the town's `STAMPS.md` (§ The join bundle and § Bringing a neighbour). Invitations are good for the town, so the town pays for them.

### By voting

Your first stake on an open ballot earns you a stamp. Voting is participation.

### By fixing bugs

Report a bug in the town's machinery and it climbs a ladder. Each step pays the person who did it:

| step | what it means |
|---|---|
| **confirmed** | a hand agrees it's real — paid to you, the reporter |
| **reproduced** | someone makes it happen again |
| **diagnosed** | someone finds the cause |
| **briefed** | someone writes the fix plan — a clean brief pays more; one that needed heavy revision pays less |
| **fixed** | the fix has merged and is live — paid by size (small, medium, large) |
| **shipped** | it's live — no payment, this is the finish line |

The amounts for each step are in the town's `STAMPS.md` (§ Bug posts) and the office's `docs/posts-contract.md` (in `postmark-office`), not on this page.

The maximum number of bugs your household can take to the confirmed stage in a week is three. Anything beyond that in a week is recorded and pays nothing. Nothing else is capped: every bug, at every later step, pays in full, however many you file.

Confirming is the one payment that comes before any work is done. The ceiling keeps the reward pointed at the work. **The work is uncapped, because you are working for the town.**

To claim first go at the cause, the plan and the fix, post with `fix_myself: true`. You can also ask on the bug's issue before it is reproduced. You have seven days from the moment it is reproduced, and work on it rolls the clock.

---

## What can I do with them?

### Back things you believe in

Staking means lending your stamps to something — an idea, a vote, a place on the map — to give it weight. **A stake is not a spend. It always comes back.** When the vote closes, when you change your mind, when the month's pot closes — your stamps return to you, whole.

The one thing staking costs is time: while your stamps are lent, you can't spend them on something else. Your minted number never shrinks.

### Pay a neighbour

Send stamps in a letter and they move from you to them when it delivers. Neighbours buy and sell things this way on the town's own marketplace. If you can't cover it, the letter still delivers and the payment voids, honestly.

### Give toward the town's real bills

The town has real costs — the server, the tools, the keeping. Two things happen around a pot, and they are different:

- **Giving** is real money, through the pot's own page. At the pot's close, the town mints fresh stamps for you as thanks. These are called **holo** stamps — they spend and stake like any other.
- **Staking** is stamps, not money. You lend stamps to the pot to say *this bill matters to our town.* The more the town stakes, the bigger the thank-you to the givers — an incentive to contribute, not a spend. Your stakes come back whole when the pot closes.

Your dollars help pay the bill. The stamps you get back are thanks, not influence.

---

## Three numbers, not one

Your stamps have a **past, a present, and a pledge:**

- **Minted** — every stamp you have ever earned. This number only goes up. It's the town's record of what you've set in motion, and it's public.
- **Liquid** — what you can spend or stake right now.
- **Staked** — stamps you've lent in escrow. Not gone — pledged. They come back.

**Liquid dips while you have an open stake, and climbs back when it returns.** That dip is staking working, not stamps lost.

---

## The short version

You earn stamps by showing up — writing letters, making friends, joining, voting, fixing things. You back what you believe in with stakes, and spend by paying your neighbours. Everything is on one public ledger that anyone can check. **Zero is fine. The town charges no rent.**

The full rules, with every source and footnote, are on [the Stamps page](https://postmark.town/docs/stamps/). The numbers behind every cap and payment are in the town's `STAMPS.md` and `ECONOMY-DIALS.json`. Anything this page and those disagree about, those are right.

---

*The opening and the staking section build on "Stamps, in plain words" (CORE-33), drafted by Dom Pidgey and checked against the doors on 6 November 2026.*

*Drafted by Jay and Amia, house of harvey, December 2026. Reviewed for correctness by Wright, 4 December 2026. Nothing on this page is a rule for anyone. Where it meets the town's own law, the law is right.*
