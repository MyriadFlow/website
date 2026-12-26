<p align="center">
  <img src="public/brand/mf-mark.png" width="72" alt="MyriadFlow" />
</p>

<h1 align="center">MyriadFlow</h1>

<p align="center"><b>The Vibe Manufacturing launchpad.</b><br />
Many ideas. One flow from first sketch to finished product.</p>

<p align="center"><a href="https://myriadflow.com">myriadflow.com</a></p>

---

## The idea

Vibe coding changed the starting point for software: you describe what you want, an agent
drafts it, you run it and improve it. The first draft is no longer the hardest part.

**Vibe manufacturing** is the next frontier — *intent-led, agent-assisted creation of physical
products.* The difference is that in the physical world, undo is a reprint, a re-order or a
redesign. MyriadFlow exists to close that gap.

Three things changed at once, and together they make it possible now:

- **Agents got hands.** They don't just suggest code; they build, flash a board, read the
  serial log and try again.
- **Chips got capable.** A thumb-sized board with Wi-Fi and Bluetooth is an everyday,
  low-cost part.
- **Factories got upload buttons.** Upload a file, get a quote, receive parts — printing,
  PCBs, CNC and assembly run as services.

The result is a world where products no longer have to be one design for a million people.
A product can start from one person's hands, desk, colour and problem — and still be made
properly.

## What MyriadFlow is

A platform where anyone with a hardware idea can develop a prototype, show it to a community,
raise support for a production run, and bring the finished product to buyers. The creator
might be an engineer, a designer, a student, or someone who knows the problem but has never
opened a CAD tool.

- **Myriad** — the breadth of ideas and people: wearables, assistive devices, home objects,
  robotics, tools, climate hardware, furniture, and categories no one has named yet.
- **Flow** — the connected journey that carries each idea through brief, proof, backing,
  production and launch.

**The promise:** Describe it. Shape it. Prove it. Back it. Make it. Ship it.

## What works today

The app ([app.myriadflow.com](https://app.myriadflow.com)) already runs the core loop for one solid piece in one
material, up to 250 mm:

```
  idea ── TVASTR ── send to MyriadFlow ──┐
                                         ├── files ready ── pre-orders ── goes ahead ── made + FlowTag ── shipped
  your own design (files + photos) ──────┘                     │
                                                               └── not enough, or cancelled ── everyone refunded
```

- **Two ways in.** Shape an idea with TVASTR and send it to our engineers, or bring a design you already made
  (STEP, STL, 3MF…) with photos. Either way we check it, prepare it for production and keep it private if the
  creator wants.
- **One store.** Any design that's been sent to us can be sold through pre-orders, at `/pre-orders`. The creator
  writes the page; we review it. Buyers pay a 20% deposit in USDC. If enough people pre-order by the deadline, we
  ask for the rest, make the batch, put a FlowTag in each one and ship it. If not, everyone is refunded.
- **MyriadFlow makes, sells and holds the money.** Creators don't need a factory, a shop or a payment account.
  Payments stay with us; creator rewards come later.
- **Every unit has a passport.** Its FlowTag opens a Product Passport with a tamper-evident lifecycle log, owned by
  the buyer.

The webapp's README has the details.

## Two connected products

| | |
|---|---|
| **MyriadFlow** — the platform | Project workspace, discovery, feedback, campaigns, backers, production milestones, orders and creator updates. |
| **TVASTR** — manufacturing intelligence | Turns a brief into structured specifications, parametric design, feasibility checks, prototype jobs, test reports and production handoff. |

TVASTR is named for the Vedic maker and fashioner of forms. It is the engine under the hood;
MyriadFlow is the name a creator and a customer meet.

## The creator journey

| Step | What the creator sees | What it leaves behind |
|---|---|---|
| 01 Start | Describe an idea; attach a sketch, photo or existing STEP file. | Project brief, open questions, intended user. |
| 02 Shape | Compare product approaches and choose a first testable form. | Versioned requirements and a prototype plan. |
| 03 Build | Review a model, materials, feasibility checks, costs and a prototype job. | CAD files, BOM, estimates, build record. |
| 04 Learn | Handle the prototype, record what worked, invite feedback, revise. | Test evidence, changes, updated design and risk list. |
| 05 Launch | Publish the story, funding goal, milestones and the offer to supporters. | Public project page and campaign plan. |
| 06 Fulfill | Confirm demand; coordinate suppliers, a pilot run, production and shipping. | Production status, orders and creator updates. |

### The prototype loop

The first working loop is deliberately narrow:

```
brief → PartSpec → parametric CAD → DFM checks → manufacturing plan → slice → print → PrintReport → revision
```

A **PartSpec** holds geometry, fit, material and functional intent. A **ManufacturingPlan**
describes how a particular machine and material should build it. Every physical test produces
a **PrintReport** the next revision can use. Printers and suppliers plug in as structured
capabilities; actual price, quality and schedule come from real quotes and tests.

### Agents with clear boundaries

TVASTR asks clarifying questions, drafts specs, generates parametric parts, checks geometry and
materials, prepares jobs, observes results and proposes revisions. **Humans approve** designs,
spending, machine starts, production commitments, campaign terms and major changes. Every
project states what is verified, what is estimated, and what still needs testing.

## The launchpad

A project page shows the promise, the prototype, the remaining risks and the path to delivery —
so supporters back evidence, not renders.

| State | Evidence shown | Community action |
|---|---|---|
| Idea | Problem, intended user, concept, creator. | Follow, comment, join a waitlist. |
| Prototype | Working demo, photos, test notes, revisions. | Give feedback, request a pilot unit. |
| Campaign | Funding goal, unit economics, timeline, risks. | Back the project. |
| Pilot run | Supplier quotes, design freeze, sample checks. | Track milestones, receive updates. |
| Product | Availability, delivery and support. | Order, review, recommend. |

Funding is a configurable launch tool, not a default: preorders, reservations, rewards or
community backing. Before a campaign opens, the creator states the minimum viable batch,
per-unit cost, tooling and test needs, contingency and timing — and what happens if a goal is
missed or a prototype fails.

**The flywheel:** more ideas bring more builders; visible prototypes bring better feedback;
better evidence helps supporters judge a launch; finished products build trust and reusable
manufacturing knowledge for the next wave of creators.

## Also in the flow: music and phygital art

The flow that ships a desk object can ship a pressing, a print or a sculpture. Musicians and
artists use MyriadFlow to design and produce physical editions — each paired with a digital
companion that carries its edition, signature, process log and story.

## Execution

The long-range destination is a launchpad for hardware ideas of every kind. The first build
proves one complete path through the hard middle.

| Phase | Deliverable | Proof of success |
|---|---|---|
| A · Compile | PartSpec → valid parametric enclosure → STEP/STL preview. | Dimensions and features survive revisions. |
| B · Make | Manufacturing plan, DFM, slicing, reference printer connection. | A real enclosure prints with the right material and profile. |
| C · Learn | Job status, PrintReport, test notes, guided redesign. | Failure or feedback leads to a traceable, improved part. |
| D · Share | Creator workspace, project page, waitlist, updates. | A visitor understands the proof and what remains. |
| E · Launch | Campaign configuration, milestones, supporter tracking. | A vetted pilot run with explicit terms and progress. |
| F · Scale | Supplier handoff, production QA, orders and fulfilment. | A completed batch reaches buyers with visible status. |

**Early boundaries.** Prove an enclosure before arbitrary assemblies. Production electronics,
certification, tooling and high-volume manufacturing go through specialist review and partner
processes. A first print is never presented as proof that a device is safe, certified or
production-ready.

## Phygitals

A phygital is a physical object with a verifiable digital life. A **FlowTag** — an NFC chip
with its own key — goes into the product; a **Product Passport** sits behind it. One tap
shows who made it, what it's made of, which edition it is and who owns it. A QR code opens a
link anyone can copy; a FlowTag signs each tap, so the object itself proves it is the real
one. Products made through the flow fill their passport as they are built; products that
already exist can be tagged and set up by our team.

## This site

Static HTML built with Vite and deployed to GitHub Pages. No framework — one small scene
engine (`src/main.js`) drives every diagram on one `requestAnimationFrame` clock, and
`src/sotreus.js` builds the Sotreus Edge in three.js for the hero, the passport twin, the
Builds teardown and the pitch deck.

| Route | Source | Page colour |
|---|---|---|
| `/` | `index.html` | Brand gradient |
| `/builds` | `builds/index.html` | Violet `#9060FC` |
| `/phygitals` | `phygitals/index.html` | Pink `#F25BC4` |
| `/contact` | `contact/index.html` | Gradient (hero only) |
| `/legal/terms`, `/legal/privacy` | `legal/*/index.html` | Neutral |
| `/resources/` | `resources/index.html` | The Hub: everything published, the deck included |
| `/resources/pitch/` | `resources/pitch/index.html` | The pitch deck (opens in its own tab) |

`/legal/creator-terms` and `/legal/community-guidelines` redirect to `/legal/terms`.

Shared chrome (head, nav, closing CTA, footer, action pill) lives once in `partials/` and is
pulled in at build time by `<!--@include name-->`, resolved by a small plugin in
`vite.config.js`.

Nothing full width is fixed to the top: the brand and the Start a project group scroll away
with the page, and only the centre menu pill stays put (on Builds, the "On this page" pill
rides under it). Below 1024px the pill becomes a floating menu button.

The contact form has no endpoint yet: `#briefForm` carries an empty `data-endpoint`, so
`src/main.js` falls back to a pre-filled email. Giving it a real one means a small endpoint
off the static host, because a mail API key cannot be shipped in the page.

```bash
pnpm install
pnpm dev
```

```bash
pnpm check
```

`pnpm check` builds the site and then runs the same three checks CI runs on every push and
pull request (`.github/workflows/checks.yml`): `html-validate` over the built pages,
`scripts/check-anchors.mjs` for in-page `#anchors` and unresolved include markers, and
`linkinator` over every link in `dist`. Social and Discord links are skipped by default
because they rate-limit bots; CI checks them separately and only warns.

Images come from the design canvas and live in `public/img/`; the per-page logo marks are
`public/brand/mark-{gradient,violet,pink}.png`, swapped by `body[data-page]`.

### Open items

- Give the contact form an endpoint and set `data-endpoint` on `#briefForm`: a serverless
  function that calls Resend (or similar) and forwards the brief with its attachment.
  GitHub Pages serves static files only, so the send has to happen off it. Until then the
  form falls back to a pre-filled email, which loses the attachment.
- Bump the date on the Terms and the Privacy Policy whenever either text changes. The Terms
  read 12 December 2026, the Privacy Policy 26 December 2026.
- Have a lawyer licensed in Georgia review the Terms and the Privacy Policy. The open
  questions for them are listed in the legal text draft.
- Self-host the fonts (Bai Jamjuree, Barlow and JetBrains Mono load from Google Fonts).

## Get involved

- **Have an idea?** MyriadFlow is in private beta — [start a project in the app](https://app.myriadflow.com). A sentence is enough.
- **Run printers, a makerspace or a factory?** Become a manufacturing partner.
- **Follow along:** [Discord](https://discord.gg/38jktRtuY7) · [Telegram](https://t.me/MyriadFlow) · [X](https://x.com/0xMyriadFlow) · [Instagram](https://www.instagram.com/0xmyriadflow)

---

<sub>MIT licensed. Company details: <a href="COMPANY.md">COMPANY.md</a>.</sub>
