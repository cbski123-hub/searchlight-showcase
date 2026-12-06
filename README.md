# Searchlight — a job-search system that explains every score and never guesses an answer

**Showcase repository.** The source code is private; this page shows what the system does
and how it's designed. Code is available to employers on request:
christian.burke.work@gmail.com.

Searchlight is the system I use to find and apply for IT and cybersecurity internships. It
reads employers' own job boards, scores every posting against my profile with a written reason
for each point, builds a tailored application packet whose every line cites its source, and
answers each employer's application questions only from facts I've confirmed. Anything it
can't answer truthfully waits for me instead of being guessed.

The screenshots below come from a fictional rehearsal workspace, not my real search.

| | |
|---|---|
| ![Autopilot](screenshots/autopilot.png) | ![Packet review](screenshots/packet-review.png) |
| **Autopilot:** what's blocked on me (with the exact question), what's waiting for approval, and what's ready. Sending is in dry-run mode. | **Packet review:** a tailored resume, cover letter and answers. Each line cites the evidence it came from, and each part is approved separately. |

---

## The pipeline

```text
employer job boards + community internship lists (feeders only)
        │  keyless public APIs, conditional requests, retry/backoff
        ▼
 collect ──► normalise ──► dedupe ──► score + screen ──► shortlist
                                            │
                     every point has a reason; screen quotes the sentence it used
                                            ▼
 packet (resume, letter, answers, every line cited) ──► read the employer's real form
        │
        ▼
 answer each question from confirmed facts ──► "Needs you" if no fact covers it
        │
        ▼
 approval ──► pre-submit checks ──► submit (dry run by default) ──► log + follow-ups
```

## Measured on my real search (December 2026)

- **135 employers** and **45 pollable job-board sources** across Greenhouse, Lever, Ashby,
  SmartRecruiters and Workable.
- **6,079 open postings** normalised and scored.
- Community internship lists checked: **22,381 listings**, filtered down to **118** that
  matched my tracks before anything was fetched.
- **370 automated tests** (pytest) and about **19,000 lines of Python** in the engine.
- **14 architecture decision records**, including the ones where I reversed an earlier
  decision.

## Design decisions

**Employer boards, not aggregators.** LinkedIn, Indeed and Glassdoor forbid automated access,
so Searchlight doesn't touch them. It reads the employer's own Greenhouse, Lever or Ashby
board, which is published for machine use and is the canonical text of the posting.

**A score has reasons, or it isn't a score.** Each posting stores five weighted components
and its penalties, plus the sentences for and against. A posting-text screen marks each role
`skip`, `check` or `ok`, and quotes the sentence that decided it (for example "graduate
students only"). Only *required* language counts: "may require export-controlled access" is
boilerplate on hundreds of postings and rules no one out. A first version of the screen gave
bonus points to about 380 postings for that boilerplate. I caught it by dumping and reading the
matched sentences before trusting the before/after score comparison.

**Truthful answers or no application.** Sponsorship, criminal history, EEO and salary
questions are legal statements by the candidate, so a plausible guess is a false statement.
Every answer records which fact it came from. A required question with no fact sends that
application to **Needs you** with the exact question. Skill ratings are never inflated: a skill
the resume doesn't show is a question for me, not a middle rating.

**Written answers must cite their facts.** AI-drafted answers ("Why this team?") may only use
my own stories and evidence. They have to cite the lines they used, are rejected if they
contain a number that isn't in those facts, and stay drafts until I approve them.

**No CAPTCHA solving, and no direct POSTs to application forms.** In December 2026 I checked
the Greenhouse, Lever and Ashby hosted forms read-only. All three carry reCAPTCHA or hCaptcha,
and their apply APIs need the employer's own key. A direct POST would arrive without the CAPTCHA
token and risk flagging me as a bot to that employer for good. So the engine refuses to send one
live. Real submissions will go through the employer's own page in a browser pane, and a CAPTCHA
or login wall will be handed to me.

**Dry run is the default, and going live takes two separate switches.** The safety gates run
before anything is sent:

- not already submitted;
- the posting is still open and I'm eligible;
- the daily cap;
- one application per employer every 180 days.

An attempt is reserved before the network is touched, and an uncertain send is never retried
automatically.

**Everything is audited.** Application history is append-only. Every submission attempt
writes an evidence file, and every application keeps its form plan: the questions, the answers
and their sources. That means "what did we tell this employer?" always has an answer.

## The desktop app

The product is a Windows desktop app built on [Hermes Agent](https://github.com/NousResearch/hermes-agent)
(MIT), an open-source AI agent framework. Its Electron shell is rebranded and reorganised
around the job search, and it keeps its own data apart from my everyday Hermes install.

The Python engine stays the authority for scores, packet revisions, approvals and the
submission gates. The app talks to it through a private pipe, never through direct database
writes from the UI.

An AI chat can work on a packet, but it edits only through the engine's command line, which
keeps revision history and approval rules. Its edits are recorded as made by the agent.

## Stack

Python 3.12 (SQLAlchemy, Alembic, pytest, ruff, mypy `--strict`), SQLite (Postgres via
Docker for the server deployment), python-docx for resume rendering, and Electron, React and
TypeScript for the desktop app. Mail runs over SMTP/IMAP against a dedicated mailbox.

## Status

Searchlight finds, scores, shortlists and prepares packets on my real data, and reads real
employer forms. Submission runs only in dry run. The browser filler that reads every value back
before Submit is next, and live sending stays off until I turn it on myself.
