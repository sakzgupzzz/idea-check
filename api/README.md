# idea-check via the Claude API

The same procedure as the Claude Code skill, for people who do not run
Claude Code: four parallel research threads using Claude's server-side web
search and web fetch, three independent landscape reads, one synthesis.

Every prompt, the label definitions and the report format are read from
`../references/thread-prompts.md` at run time, so editing that file changes
both the skill and this runner. The runner refuses to start if a block it
needs is missing, and refuses to send a prompt with an unfilled
placeholder.

## Setup

```
pip install -r requirements.txt
export ANTHROPIC_API_KEY=sk-ant-...   # or run `ant auth login`
```

## Run

```
python idea_check.py "a tool that turns meeting recordings into Jira tickets"
python idea_check.py --idea-file idea.txt --type "hardware product"
python idea_check.py "..." --reader-model claude-sonnet-5-5   # cheaper reads
python idea_check.py "..." --dry-run                           # print prompts, no API calls
python idea_check.py "..." --fresh                             # run despite a related earlier check
python idea_check.py "..." --no-replicate                      # skip the second research pass
python idea_check.py --resume ../checks/notes/<run>            # finish an interrupted run
```

Entity types: software product, hardware product, service, research
direction, content. Leave `--type` off and the runner picks one with a
short extra request before the research starts.

## What it does

1. Looks in `--out` for earlier reports whose idea shares several
   significant words with this one. If it finds any it lists them and
   stops, so you can read them first; `--fresh` skips this. The match is a
   plain word overlap on the reports' front matter, so it can miss a
   related check that was worded differently.
2. Launches the four research threads at once, each a single streamed
   request with `web_search_20260209` and `web_fetch_20260209` enabled and
   the mandatory shared block appended. Server-side tool loops that hit
   their iteration cap (`pause_turn`) are resumed automatically, up to ten
   times per request. Unless `--no-replicate` is given, the prior art and
   incumbents threads also run a second time at the same moment, with the
   "Replication instruction" block added, writing `prior-art-b.md` and
   `incumbents-b.md`.
3. Sends the four notes to three independent readers in parallel. Each
   reader sees only the notes and the label definitions, never another
   reader's answer or a draft of the report. The three readers get
   differently worded prompts and the notes in a different order. A fourth
   request, the replication read, sends Reader 1's prompt with the second
   pass of the two replicated threads in place of the first. The runner
   compares its space and best-wedge labels with Reader 1's and writes
   `replication: agrees` or `replication: differs: ...` to the metadata;
   a difference sets `confidence` to low.
4. Runs one synthesis pass that writes the nine report sections as HTML,
   then prints a summary of at most 150 words. There is no critic or
   debate pass, by design (see the top-level README). The runner drops the
   sections into `../references/report-template.html`, draws the label
   scale, and sets `slug`, `date`, `label` and `label_reads` in the page's
   metadata itself, from the reads it parsed, so those fields do not
   depend on the model copying them correctly.

The model's HTML is not trusted. Before it goes into the page the runner
rebuilds it from an allowlist: the tags and classes the template styles,
`http(s)` links only, no scripts, styles, event handlers, images or
frames. Text inside a removed tag is kept.

The result is one self-contained `.html` page that opens in any browser.
The runner cannot publish artifacts; that step belongs to the Claude Code
skill.

Outputs go to `--out` (default `../checks`): the report at `<run>.html`, and
under `notes/<run>/` each thread's notes, each read, and a `run.json` with
the idea and type. `<run>` is `YYYY-MM-DD-<slug>`, with `-2`, `-3` and so
on appended when that name is taken, so a rerun never overwrites an
earlier report.

## When a request fails

A stage waits for all of its requests before reporting a failure, and
everything that finished is already on disk. The error message ends with
the exact `--resume` command. Resuming reuses the saved notes and reads
and only re-sends what is missing, so one refused or dropped thread does
not cost you the other three.

## Model and cost

Defaults to `claude-opus-5-5` for every stage, with `effort: high` on the
research threads and synthesis and `effort: low` on the readers. Server-side
refusal fallbacks are enabled (`fallbacks: "default"`) so a safety decline
on one stage is re-run on the fallback model inside the same call. A full
run makes eleven requests (twelve when the type is inferred), six of them
long and search-heavy; `--no-replicate` brings that down to eight, four of
them long; expect it to
take several minutes and to cost a few dollars at Opus rates. Pass
`--reader-model claude-sonnet-5-5` to make the three reads cheaper.

## Tests

`python -m unittest discover -s tests` from the repo root. The tests are
offline: they run the whole flow (type inference, four threads, a paused
turn, the replication pass and read, three reads, synthesis, a failed
thread and `--resume`, the
related-check stop) against a fake client, so they need neither the SDK
nor a key. They do not prove the live API accepts the requests; the
request parameters were checked against `anthropic` 1.1.0, the version
`requirements.txt` asks for.

## Known limits

Web fetch only opens URLs that already appear in the conversation, so the
threads fetch pages that search surfaced. Each thread is capped at 25
searches and 40 fetches (`RESEARCH_TOOLS` in the script); raise them for a
deeper run. The threads cannot write files, so their "Not checked" lists are
the only record of what the budget cut off.
