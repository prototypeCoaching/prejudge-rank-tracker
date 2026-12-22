# PREJUDGE rank tracker

Reads where the PREJUDGE app stands in the App Store search, once a day, and posts what it found to the PREJUDGE
dashboard. Six search terms in four countries, through Apple's own public search endpoint: no key, no permission,
two hundred results per question.

A term the app is not in is written down as "not in the list", never as a made-up 201. A number that is not real
looks like movement when it is not.

## Why this is its own repository

Asking from a Cloudflare Worker gets `429` on the first question of the run: Apple rate limits the addresses the
whole of Cloudflare shares. GitHub's runners have their own addresses, so the asking happens here, four seconds
apart, with a longer wait when Apple does say 429.

## What it holds

Nothing secret. The script reads everything from the environment, and the repository contains no addresses, tokens
or keys:

| Variable | What it is |
| --- | --- |
| `RANKINGS_URL` | where to post the readings. A repository secret. |
| `RANKINGS_TOKEN` | the token that address expects. A repository secret. |
| `ASC_APP_ID` | the app's App Store id, which is public. Defaults to the PREJUDGE app. |
| `RANKINGS_PAUSE_MS` | seconds between questions, in milliseconds. Four seconds by default. |
| `RANKINGS_TERMS`, `RANKINGS_COUNTRIES` | comma separated, for a run by hand. |

## When it runs

Every day at 06:40 Amsterdam, from `.github/workflows/rank.yml`. Two schedules, because Amsterdam moves against UTC
twice a year, and a guard so only the one that is 06:xx in Amsterdam does the work. It can also be started by hand
from the Actions tab.

## By hand

```sh
RANKINGS_URL=... RANKINGS_TOKEN=... node rank.mjs
```

## Tests

```sh
npm test
```

No network, no waiting: `fetch` is replaced and so is the pause between questions.

## What the dashboard does with it

It writes the readings down, one row per day, country and term, and draws the App Store rank tile and the line in
the morning briefing from them. A day that is posted twice replaces itself instead of doubling.

## Why it commits a file it never reads

GitHub switches off the schedule of a public repository's workflow after sixty days without repository activity.
This repository talks to Apple and posts to the dashboard over HTTP and never writes to itself, so GitHub counted
it as idle from the last push on 14 October 2026 and disabled the schedule on 13 December. The readings simply
stopped. Every run before that had succeeded, nothing failed, and no log said anything was wrong.

So the workflow now writes the date into `.github/last-activity` and pushes it, but only on a scheduled run and
only when the newest commit is already thirty days old: about twelve commits a year. Nothing reads the file. Its
only job is to be a push.

A disabled workflow does not run, which is why it cannot be fixed from inside by having the job turn itself back
on — that step would never fire on the day it was needed. The keepalive action most projects use
(`efrecon/gh-action-keepalive`) records that toggling the workflow state did not beat the deadline either, which
is the other reason this commits instead.

What is not certain: GitHub documents the sixty-day rule but not which operations count as activity, and says
nothing about whether a push made with `GITHUB_TOKEN` counts. If it does not, this will not save the schedule.
That is why the dashboard also watches the readings themselves and raises an incident when the newest one is more
than forty-eight hours old. The alarm is the guarantee; this file is the prevention.
