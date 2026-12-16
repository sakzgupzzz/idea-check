# Prompt templates

This file is the single source for every prompt the skill and the API
runner use. The text inside each fenced block is used as written. The
runner (`api/idea_check.py`) looks blocks up by their `##` heading, so do
not rename a heading without updating `SECTIONS` there; the tests in
`tests/` fail if the two fall out of step.

Placeholders, substituted before a prompt is sent:

- `{IDEA}`: the restated one-paragraph version of the user's idea.
- `{TYPE}`: the entity type (software product, hardware product, service,
  research direction, content).
- `{NOTES_DIR}`: the scratchpad notes directory for this run (skill only).
- `{FILENAME}`: the thread's notes filename, given under each thread
  heading (skill only).
- `{LABEL_DEFINITIONS}`: the "Label definitions" block.
- `{NOTES}`: the four research notes, in the order given under each reader
  heading. In the skill this is the four notes file paths, one per line.
  The API runner inlines the notes themselves.

A research prompt is three blocks joined by blank lines: the thread
template, then the shared block, then one output instruction (the skill
one in Claude Code, the API one in the runner). A replication prompt adds
the "Replication instruction" block between the shared block and the
output instruction. Launch the four research threads and the two
replication threads in parallel in one message. Do not omit or trim the
shared block.

## Shared block

```
Assume prior art exists and hunt for it. Do not confirm the space is
empty; find who occupies it and report them bluntly. Hunt just as hard
for evidence that the problem is still unsolved where those occupants
operate: audits, outcome data, failure rates, complaints, open
solicitations, home-built workarounds. Occupied and solved are different
findings. Report both.

The idea below lists its components. For every occupant, say which
components it covers, for which buyer, and what shows it is in use there.
An occupant that could add a component, a platform that might absorb it,
and a buyer's partial in-house fix are risks, not coverage; label them as
such.

Where you find nothing, write "found nothing, which is not the same as
absent" and list what you did not check.

Every factual claim needs a source URL.

Exclude AI-generated listicles, "best tools" roundup pages, programmatic
pricing sites, and syndicated market-sizing sellers from all factual
claims. Name the sources you discarded, with a one-phrase reason each.
Roughly a third of search results in this domain are vendors writing SEO
about each other. Report that volume as a finding of its own, but do not
cite any of it.

Distinguish vendor claims from independent evidence in every finding. Label
each finding "vendor claim" or "independent" and say what the independent
evidence is (a user review, a filing, a repo, a paper, press coverage that
is not a rewritten press release).

Search for the idea, never for the person behind it: keep the user's name,
employer, location and project names out of every query.

Use web search and fetch. If GitHub pages or its API are blocked, try the
`gh` command line tool before listing a repo under "Not checked".
Prefer primary sources: the product's own pricing
page for pricing, the GitHub repo page for stars and last commit, Google
Patents or USPTO for patents, arXiv or a journal for papers, Crunchbase or
press for shutdowns and acquisitions.

End with a "Research depth" line: how many searches and fetches you ran,
and whether a limit stopped you before you covered your brief. If one did,
also put "DEPTH: LIMITED" on the first line of your findings.
```

## Output instruction: skill

```
Write your full findings to {NOTES_DIR}/{FILENAME}.md in markdown, with a
"Findings", "Found nothing" (if any), "Discarded sources", and "Not checked"
section. Report findings only: do not write a bottom line, an overall
conclusion or a label for the landscape. Separate readers label it from
your findings, and a conclusion in the notes would decide it for them.
Then reply with a summary under 200 words.
```

## Output instruction: API

```
Reply with your full findings in markdown, with a "Findings", "Found
nothing" (if any), "Discarded sources", and "Not checked" section. Do not
shorten them into a summary; your reply is the only record of this research.
Report findings only: no bottom line, overall conclusion or label for the
landscape, because separate readers label it from your findings.
```

## Replication instruction

Used for the second, independent pass of Thread 1 (prior art) and Thread
2 (adjacent incumbents), with filenames `prior-art-b` and `incumbents-b`.
Those two threads decide coverage, which the label now turns on, so they
are the ones run twice.

```
This is an independent second pass on the same brief. Another researcher
is covering it at the same time and you will not see their notes. Choose
your own search phrasings, starting with the words a buyer would use, and
follow your own leads. Do not try to be thorough by repeating the most
obvious first search; the point of this pass is to find out what a
different route through the evidence turns up.
```

## Thread 1: prior art

FILENAME: `prior-art`

```
Research who already ships something matching this idea: {IDEA}

Entity type: {TYPE}

Cover: commercial products with pricing where published; GitHub repos with
stars, license and last commit date; academic work; patents. Search at least
three phrasings of the idea, including the words a buyer would use and the
words an engineer would use, because those often return different products.

For each occupant found, state how close it is to the idea on a rough scale
(same thing, overlapping, adjacent) and, specifically, what it does NOT
cover. The gaps in existing products are more useful than the list of
products.

Also name the buyer segment each occupant sells to: who signs, what size of
organization, which field. Give the evidence for it (a pricing tier, a
named customer, a case study). If the segment is not on record, write
"segment not established".

Then, for each component of the idea, give the evidence on whether the
need behind it is still unmet for the target buyer: audit findings,
outcome or quality data, open solicitations, documented workarounds.
Where occupants exist and the need persists anyway, say so plainly; that
is a gap in execution, not an empty space.
```

## Thread 2: adjacent incumbents

FILENAME: `incumbents`

```
Research which established product categories already solve this as a
feature, and who would absorb it if it worked: {IDEA}

Entity type: {TYPE}

Do not look for direct competitors; another thread covers those. Look for
the larger platform or category that would bundle this. For each, find
whether they have already shipped something adjacent, and whether their
public roadmap, changelog, or recent releases point at it. Check the obvious
suite vendors for this user segment and the platforms the target user
already lives in.

Products in this space more often die to an incumbent adding the feature
from above than to a startup competing head on, so name the most likely
absorber explicitly and say how far along they already are. Put each
absorber in one of three states: shipping this component to the target
buyer now (cite the evidence of use), shipping something adjacent, or able
to build it. Only the first is coverage. If the buyer itself is the
absorber (its own staff, in-house tools, its system of record), say so
and give any outcome evidence on whether its own fix works.

Once you have named the most likely absorber, audit it directly instead of
relying on keyword search. Open its public GitHub organizations (including
any labs, industry-solutions or open source orgs) and its changelog or
release notes for the last 12 months, and read the repo and release lists
themselves. Vendors describe feature-level tools in their own vocabulary,
not the idea's, so searching the idea's keywords misses them. List every
repo, accelerator or release that touches the idea's core task, with stars
and last commit. If you could not open an org or a changelog, name it
under "Not checked". Never write that the absorber does not do some part
of the idea, or leaves it to partners, unless a primary source says so;
write "found nothing, which is not the same as absent" and say what you
read.
```

## Thread 3: graveyard and economics

FILENAME: `graveyard-economics`

```
Be adversarial toward the business case for this idea: {IDEA}

Entity type: {TYPE}

Part one, the graveyard. What has already been tried in this space and
failed. Shutdowns, acquisitions at low value, pivots away from the idea,
layoffs, and decline in adjacent public companies. Search for category terms
plus "shut down", "sunset", "acquired", "post-mortem", "pivot", and check
Product Hunt and Hacker News launch posts from past years for products that
no longer resolve. For each, say why it failed if the reason is on record,
and whether that reason still holds.

Part two, the economics. Who is the buyer, what do they actually pay, and
can that segment pay at all. Find real contract values, published pricing,
or disclosed revenue, not market-sizing reports. Assess whether the segment
that wants this is the same segment that can afford it; these are often
different, and that gap kills products.

Part three, the market size. Size it bottom-up, by buyer segment. Split the
buyers into three to six segments that do not overlap. For each, find a
count of buyers from a primary source (a census or labor statistic, a
registry, a regulator's list, an industry association count, a filing) and
multiply it by what that segment actually pays per year, taken from part
two. Use the price of the closest comparable to what this idea would
actually deliver. If the only prices on record are for a broader suite
that sells more than the idea does, say so, treat the result as a
ceiling, and call it existing spend, not this idea's market.
Give each segment as a low to high range with the arithmetic shown,
and say which input is the weakest. If a primary source gives a growth rate
for the buyer count or the spend, state it with its source; do not forecast
otherwise. Do not cite a syndicated market-sizing report for the size. If a
vendor or investor has published a market-size figure, you may record it
next to your own number, labelled as a vendor claim. Where you cannot find
a buyer count or a price, write "not sizable from public data" and say
which input is missing. A range with a named weak input is the goal; a
single confident number is a failure.

The question is whether this is a viable business, not whether it is
technically possible. If the idea says it is for the builder's own use
and not for sale, still report the graveyard, and replace parts two and
three with what it costs to build and keep running against what it
replaces.
```

## Thread 4: commodity floor

FILENAME: `commodity-floor`

```
Research how much of this idea is already available free or bundled: {IDEA}

Entity type: {TYPE}

Cover: what a competent frontier model with web search already does unaided
(do not only describe it: run the idea's core task once yourself on a
small slice, then report what came out and where it fell short); open source projects that cover part of it, with
stars and last commit; features inside subscriptions the target user
probably already pays for (office suites, cloud consoles, IDEs, CRMs,
whatever fits the segment).

Be concrete about the fraction, component by component, not only in
total. If free tooling does most of it, say what percentage and what the
remaining delta is. The remaining delta is the only thing that could be
sold; name which component it sits in.
```

## Label definitions

```
Label the space against the idea's core component (the job the idea
exists to do, named in the idea), not against the category around it.

Counting rules, for every label:
- A component is covered only when the notes show a named occupant doing
  it for this buyer, with evidence of use. An occupant that could add it,
  a platform that might absorb it, and a buyer's partial in-house fix are
  risks, not coverage.
- Occupied is not solved. Outcome evidence that the need persists
  (audits, failure rates, open solicitations) counts against Saturated
  even when occupants exist.
- Barriers specific to one team (certifications, set-asides, security
  approvals, capital) are conditions, not occupancy, unless the notes show
  they shut out every new entrant.
- A thread marked DEPTH: LIMITED cannot establish coverage or a met need
  by its silence.
- If the idea says it is for the builder's own use and not for sale, the
  cannot-pay clause under Saturated does not apply.

- Open: no occupant is shown doing the core component for this buyer, and
  the notes show the need behind it persists. Other components may be
  covered.
- Crowded: occupants cover the core component somewhere, but the notes
  document a segment, workflow step, buyer type, channel or outcome where
  it is not covered or the need persists; or the core is unoccupied but
  evidence that the need persists is thin.
- Saturated: occupants cover the core component for this buyer with
  evidence of use, and the notes show no documented gap where the need
  persists; or the graveyard shows that every buyer who wants it cannot
  pay.
```

## Readers

Launch the three readers in parallel after the four research threads
finish. Give each reader only its own prompt and the four notes. Do not
give it the other readers' output or any draft of the synthesis.

The three readers ask the same question in different words and see the
notes in a different order. That is deliberate: a label that survives all
three did not depend on phrasing or on which thread was read first, and a
label that does not survive is exactly the instability the report should
show. Keep the wording differences; do not collapse them into one template.

## Reader 1

Notes order: prior-art, incumbents, graveyard-economics, commodity-floor

```
Read these four research notes and nothing else:
{NOTES}

They describe the landscape around this idea: {IDEA}

Label the landscape with exactly one of these:
{LABEL_DEFINITIONS}

Reply with the label alone on the first line. On the second line write
"Best wedge:", the narrowest segment, workflow step, buyer or channel the
notes support, and that wedge's own label. Then at most three sentences
giving the evidence that decided both. Do not hedge between labels.
```

## Reader 2

Notes order: commodity-floor, graveyard-economics, incumbents, prior-art

```
Someone is considering building this: {IDEA}

Four researchers looked into the space around it. Their notes follow. Use
only what is in them.
{NOTES}

Decide how occupied this space is. Choose exactly one label:
{LABEL_DEFINITIONS}

Put the label alone on the first line. On the next line, starting "Best
wedge:", name the most promising narrow slice the notes point to (a
segment, a step, a buyer or a channel) and label that slice too. Then, in
at most three sentences, name the evidence that settled both. Commit to
one label each; do not hedge.
```

## Reader 3

Notes order: graveyard-economics, prior-art, commodity-floor, incumbents

```
Below are four sets of research notes on one idea. Base your answer only on
them.
{NOTES}

The idea: {IDEA}

Which of these three labels fits the landscape the notes describe? Pick
exactly one:
{LABEL_DEFINITIONS}

First line: the label and nothing else. Second line: "Best wedge:"
followed by the narrowest opening the notes document and its label.
After that, at most three sentences on the evidence that decided both.
Do not split the difference between labels.
```

## Replication read

After the three readers, run Reader 1's template once more, with the same
notes order, but with `prior-art-b` and `incumbents-b` in place of
`prior-art` and `incumbents`. Compare its label and best-wedge label with
Reader 1's. Same prompt, different research: a difference means the label
depends on which research pass you happened to get, which the three
readers cannot show because they share one set of notes.

## Synthesis rules

```
Write the report from the full research notes, not from any shorter summary
of them. Do not research further.

Do not output a will-work or won't-work verdict. Report evidence, and the
conditions under which the idea survives. The one exception is the section
called "The roast", which is deliberately one-sided and is labelled as
such; keep its tone out of every other section.

Report all three reader labels verbatim. Their reasoning may be cut to
one quoted sentence each. If they
disagree, say which evidence each reader weighted and leave the
disagreement visible. Do not average, and do not pick a winner.

Do not add a critic, red-team or debate pass.

Build the market section from the notes only. Take segments, buyer counts,
prices and ranges from the graveyard and economics notes, and each
occupant's segment from the prior art notes. Place every occupant named in
section 2 in at least one segment row; an occupant the notes could not
place goes in a row called "segment not established". Give a total only
when the segments do not overlap, and say so. Do not invent a buyer count,
a price or a growth rate the notes do not carry; write "not sizable from
public data" and name the missing input.

Mark vendor claims as such. Keep "found nothing, which is not the same as
absent" wherever a thread said it, with what was not checked.

Never state as fact that an occupant or incumbent lacks a capability
unless the notes cite a primary source saying so. If the notes only failed
to find it, write "found nothing" for that capability and name what was
not checked. This applies to the "does not cover" column and to the roast.

Hold coverage to the same standard. Never state that an occupant covers a
component unless the notes cite a source showing it doing so for this
buyer. An occupant that could add it, or a platform that might absorb it,
is written as a risk.

Keep three questions apart: is the space occupied, is the need met, and
can this particular team get in. The label answers the first two. The
third belongs in "What would have to be true".

If any thread's notes are marked DEPTH: LIMITED, set confidence to low,
name the thread and what it could not reach, and say which label reads
rested on that thread.

Use both research passes. Where the replication pass found an occupant,
a gap or need evidence the first pass missed, include it. If the
replication read's label or best-wedge label differs from Reader 1's, set
confidence to low and say which components' coverage changed between the
two passes.
```

## Report format

```
The report has two parts: a metadata block, and ten sections of HTML.

The metadata block is one field per line. Later runs match against it
without reading the body:

idea: <one-line statement of the idea>
title: <a name for this report, two to four words, no punctuation>
slug: <kebab-case-name>
date: <YYYY-MM-DD>
label: <Open | Crowded | Saturated | Split>
label_reads: [<read1>, <read2>, <read3>]
wedge: <the best wedge the reads named, one line>
wedge_reads: [<read1>, <read2>, <read3>]
replication: <agrees | differs: one phrase | not run>
confidence: <normal | low: one-phrase reason>
top_occupants: [<name1>, <name2>, <name3>]
market_size: <low to high with currency, per year, or "not sizable">

Set label to the read that appears at least twice, or to Split if none
does. The metadata is a lookup key; the body is where any disagreement is
shown.

Then ten sections, in this order. Write each as a <section> element with
the id given here and an <h2> holding the heading. Do not write an <h1>,
a page header or any CSS; the page template supplies those. The ids, in
order: idea, occupants, graveyard, economics, market, floor, label,
conditions, roast, sources.

Inside a section use only p, ul, ol, li, h3, strong, em, code, a,
blockquote and table. Wrap every table in <div class="scroll">. Write every URL as an
<a href> link. Label findings with <span class="tag vendor">vendor
claim</span> or <span class="tag indep">independent</span>, and mark a
falsified condition with <span class="tag falsified">already
falsified</span>. No inline styles, no scripts, no images. Escape &, < and
> in text.

1. The idea, as understood. One paragraph. The user checks this first.
2. Who is already there. Open with a coverage map: a table with one row per
   component, giving the occupant shown doing it for this buyer (or "none
   found"), the evidence of use, and whether the need still shows as
   unmet. Then the occupants, named, with URLs, pricing where published,
   and how close each is to the idea. Mark vendor claims and absorber
   risks as such.
3. The graveyard. What failed and why.
4. The economics. Who pays, how much, and whether the segment can pay.
5. The market, sized and mapped. One table, one row per buyer segment: the
   segment, the buyer count with its source, what that segment pays per
   year, the resulting low to high range, and the occupants from section 2
   that sell into it. Include a row for any segment no occupant addresses,
   and a row called "segment not established" for occupants the notes could
   not place. Under the table, one short paragraph: the total range if the
   segments do not overlap, the weakest input, any growth rate a primary
   source gives, and any vendor market-size figure, tagged as a vendor
   claim, beside your own number.
6. The commodity floor. What is already free or bundled.
7. Landscape label. All three reads, then the best wedge each read named
   and its label, with any disagreement shown. Then the replication read
   beside Reader 1, and whether they agree. State the confidence and, if
   low, why.
8. What would have to be true. The specific conditions under which the idea
   survives, and for each, what evidence would settle it. Mark any
   condition the research already falsified. Put conditions that apply
   only to the team named in the idea (certifications, set-asides,
   approvals, capital) under an h3 "For this team".
9. The roast. Open with this line as its own paragraph inside <em>:
   "One-sided on purpose. This is the case against, at full volume, not
   the verdict." Then explain why
   this idea is fucking stupid, in at most 300 words. Be goddamn critical.
   Take the least charitable reading the evidence allows and commit to it.
   Go after every weak point the research exposed, not just the biggest
   one, and say plainly how each one kills the idea. No hedging, no "to be
   fair", no "that said", no compliment sandwich, no silver lining, and no
   consolation at the end; the last sentence should be the harshest. Swear
   freely. Be funny, but if you have to choose between funny and brutal,
   choose brutal. Every punch must land on something the research actually
   found: the dead company that already tried exactly this, the incumbent
   giving it away free, the buyer who cannot pay, the 80 percent a chatbot
   already does. Use the real names and numbers from the notes; a specific
   insult beats a generic one. Roast the idea, never the person who had
   it. If the landscape reads came back Open, roast it anyway with whatever
   the graveyard, economics and commodity floor turned up.
10. Sources, and sources discarded. Every cited URL, then the discarded
   sources from all four threads with a one-phrase reason each.

Keep sections 1 to 9 under 1,800 words of text; section 10 does not count. Prose by default; a
table only where comparison is genuinely needed (for example several
occupants with pricing). No em dashes anywhere.
```

## Report page

The report is an HTML page, not a markdown file. `report-template.html`,
next to this file, holds the page: its CSS, its header and the slots
below. Copy it and fill every slot; do not restyle it or add CSS of your
own. The API runner fills the same slots in code.

- `{META}`: the metadata block from "Report format", one field per line.
  It sits in an HTML comment on the first lines of the file, which is what
  later runs read. Do not put `--` inside it.
- `{TITLE}`: the `title` field. It is used twice, as the page title and
  the heading.
- `{IDEA}`: the `idea` field.
- `{DATE}`: the `date` field.
- `{LABEL}`: the `label` field. It is used twice.
- `{SCALE}`: three list items, always in the order Open, Crowded,
  Saturated, in the shape shown below. Put one `<i>` per read inside the
  `marks` of the stop that read chose, numbered by reader (1, 2, 3), and
  add the class `chosen` to every stop that has at least one mark.
- `{SECTIONS}`: the ten sections.

```
      <li class="stop stop-open"><span class="marks"></span><span class="bar"></span><span class="stop-name">Open</span></li>
      <li class="stop stop-crowded chosen"><span class="marks"><i>2</i></span><span class="bar"></span><span class="stop-name">Crowded</span></li>
      <li class="stop stop-saturated chosen"><span class="marks"><i>1</i><i>3</i></span><span class="bar"></span><span class="stop-name">Saturated</span></li>
```

The file has no `<!doctype>`, `<html>`, `<head>` or `<body>` tags, on
purpose: that is the form a published artifact page takes, and a browser
opens it as it is.

## Conversation summary

```
At most 180 words: the landscape label and whether the three reads agreed,
the best wedge and its label, the confidence if low, the two or three
closest occupants, the market size range with its weakest input, the
segment no occupant addresses if there is one, and the single most
decisive finding. Then the one condition from section 8 most worth
testing, with the test that would settle it.
End with the single harshest line from the roast, quoted.
```
