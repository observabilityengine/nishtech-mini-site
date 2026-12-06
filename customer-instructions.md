# Nish Compact: Customer Instructions

---

## What Nish Compact does

Nish Compact sits between your AI agent and the systems where its actions
take effect. Before any action runs, your agent asks Nish Compact first.
Nish Compact checks the exact action against the rules you wrote down: is
this agent allowed to do this action, on this target, with these
details? It answers one of three ways: allow, block, or hold for a
person. Every question, answer, and outcome is written into one
proof record that you keep and can check yourself.

One company, one install, on your own machine. Nothing is hosted by
us, and no account with us is needed to run it. Your keys are made on
your machine the first time it starts and never leave it.

---

## 1. What you receive

When you buy Nish Compact, you receive two things:

1. **The Nish Compact program files**: the folder these instructions came
   with.
2. **Your licence file**: a small text file that names your company,
   the date it was issued, and the date it runs out. Each monthly
   payment covers a 30 day licence. It is signed by
   us, so your copy of Nish Compact can tell it is genuine. Keep it
   unchanged: if even one character of it is edited, it will not check
   out (see section 10).

**How they reach you.** After your payment, we prepare your
delivery from the payment itself: the program package
(`vil-mini-<version>.zip`) and a licence file made for your company
and your plan. Both are emailed to the address you paid with. The
licence's plan comes from what you paid for: Starter, Standard, or
Pro. It never comes from anything typed by hand, so the file you receive
matches the plan you bought.

---

## 2. What you need before you start

- **One Windows computer** to run Nish Compact on. The same machine your
  agent runs on is fine. The Windows program needs nothing else
  installed.
- **On Mac or Linux,** the program runs from the zip instead, and that
  route needs **Python 3.11 or newer** on the machine. To check, open
  a terminal and run:

  ```sh
  python3 --version
  ```

- **One person who is comfortable opening a terminal** and pasting in
  the commands in these instructions. The install takes a few minutes.
- **Your licence file** (section 1), saved somewhere on the machine.
- **A system that can carry out actions.** Nish Compact does not perform
  your agent's actions itself. It sends each allowed action to the
  system that does: your invoicing program, your office system, or a
  small program of your own: over your network. That system has to
  speak two simple web calls, described in section 5. A working
  example of such a system, `scripts/receiver.py`, is included in the
  program files so your technical person can see what is
  expected.

---

## 3. Install

**On Windows: the program (the usual way).** Download
`VILMini.exe` and run it. The first thing it does is look for your
licence. If no licence is in place yet, it stops and shows a message
that begins **"Nish Compact will not start: no licence is installed"**
and tells you the two ways to point it at your licence file: name
the file as `licence_path` in your config file (section 4), or set
the `VILMINI_LICENCE` environment variable to the file's path. That
stop is the program working as it should. Put the licence in place
and run it again.

With a licence in place, Nish Compact starts and puts a small icon
by the clock, in the corner of the screen: the icon says how many
actions are waiting for a person's yes, a note pops up there when
something new starts waiting, and clicking the icon opens Nish
Mini's pages in your browser. The console is at
**http://127.0.0.1:8800** (section 6).

One thing Windows will show you, so it does not surprise you: the
program is not yet signed with a paid certificate, so Windows
shows a blue box saying it protected your PC, naming an "unknown
publisher." That box appears for every unsigned program. To run
it: click "More info," then "Run anyway." (A signing certificate
is a later purchase. Until then, this box is simply part of
installing.)

**On Mac or Linux: from the zip.** Unzip the package, then open a
terminal in the folder that holds the program files.

**Option A: the start script** (Mac or Linux):

```sh
./start.sh vil-mini.json
```

If the computer answers "Permission denied," the zip was opened in a
way that dropped the file's run permission. Start it this way instead;
it does the same job:

```sh
sh start.sh vil-mini.json
```

The first run sets up a private Python environment, installs Nish
Mini, and starts it. Later runs just start it. (`vil-mini.json` is
your config file: you will make it in sections 4 and 5. If you run
the script before your config exists, it stops and tells you the
config file was not found.)

**Option B: install with pip directly** (any system with Python):

```sh
pip install .
vilmini vil-mini.json
```

Either way, Nish Compact starts at **http://127.0.0.1:8800**. That
address is the program running on your own computer: it is not a
public website, and nobody reaches it from the internet just by
knowing the address. By default it only listens on its own machine.
Open the address in a browser and you get Nish Compact's own pages:
the console (section 6): what is waiting for a person's yes, the
latest decisions, the full record, and the setup page.

---

## 4. Add your licence

A working install will not start without its licence. The check
happens once, at startup, on your own machine. Nothing is sent
anywhere: the program checks the signature on your licence file
against a public key built into it, checks the licence is for
Nish Compact, and checks it has not run out.

Do this:

1. Save your licence file on the machine, in or near the program
   folder. The file name can be anything. These instructions use
   `vil-mini-licence.json`.
2. In your config file (next section), add this line, naming the
   file:

   ```json
   "licence_path": "vil-mini-licence.json"
   ```

   Instead of the config line, you can set the environment variable
   `VILMINI_LICENCE` to the file's path. If both are set, the config
   file wins.
3. Do not edit the licence file: not even to tidy it up. Any change
   breaks its signature, and Nish Compact will refuse to start.

**Trying it first without a licence:** use the demonstration in
section 7: it runs in demo mode, which needs no licence, and its
startup banner says DEMO MODE in plain words. The example config,
`vilmini.example.json`, is a template for a working install: demo mode is
off in it and a licence file is named, so a copy of it can never
run as an unlicensed demo. A working install must not run
in demo mode.

Your licence also names your plan: Starter, Standard, or Pro: and
the plan sets how many approvers your install may have (section 6).
The plan is inside the signed licence, so it cannot be edited.

**When your licence runs out:** renew it, then put the new licence
file in place of the old one and start Nish Compact again. Nothing else
changes: your config, your keys, and your proof record stay as they
are. A renewal is a new payment, and the new licence file is
prepared from it and emailed to you the same way as the first one.

**Getting a new version.** Updates are simply new downloads. When a
new version of Nish Compact is released, you will hear about it by
email and by a note on our site. Download the new package, unzip
it, and install it over the old one. Your licence keeps working on
the new version: you do not need a new one: and your config, your
approvers, and your proof record carry on as they are.

---

## 5. Write your config and connect your AI

Your config is one small text file in JSON form. Copy
`vilmini.example.json`, rename the copy (these instructions use
`vil-mini.json`), and change it to describe your company. The example
file looks like this in shape:

```json
{
  "licence_path": "vil-mini-licence.json",
  "data_dir": "vilmini-data",
  "host": "127.0.0.1",
  "port": 8800,
  "preset": "standard",
  "policy": {
    "agents": {
      "agent-1": ["invoice.issue", "refund.issue", "note.append"]
    },
    "human_approval_actions": ["refund.issue"],
    "required_evidence": {},
    "routes": {
      "invoice.issue": "http://127.0.0.1:9100",
      "refund.issue": "http://127.0.0.1:9100",
      "note.append": "http://127.0.0.1:9100"
    }
  }
}
```

What each part means:

- **`policy.agents`**: which agents exist, and the exact list of
  actions each one may ask for. An agent asking for anything not on
  its list is blocked. An agent that is not listed at all is blocked.
- **`policy.human_approval_actions`**: actions a person must approve
  before they run. A request for one of these is held until a person
  releases it (section 9).
- **`policy.required_evidence`**: actions that must come with
  evidence, and which kinds. If the evidence is missing, does not
  match its content, or is too old, the request is blocked. Most
  installs can leave this empty to start.
- **`policy.routes`**: for each action, the base web address of the
  system that carries it out. An action with no route is blocked.
- **`preset`**: `"standard"`, or `"cautious"` (permits live for a
  shorter time, evidence must be fresher, and every action needs a
  human's approval unless the config says otherwise).
- **`data_dir`**: the folder where Nish Compact keeps its keys and its
  proof record. The default is `vilmini-data`.

**Connecting the system that carries out actions.** For each route,
that system must accept two web calls:

- `POST /actions`: Nish Compact sends the approved action here: the
  request id, the agent, the action, the target, the details, and the
  signed permit for that one action. The system performs the action
  and answers with a success status (any 2xx).
- `GET /status/{request_id}`: Nish Compact asks here what actually
  happened to a request. The system answers `{"state": "completed"}`
  if it carried the action out, or "not found" (HTTP 404) if it never
  did.

`scripts/receiver.py`, included in the program files, is a complete
working example of this contract.

**Connecting your agent.** Your agent (or the program that runs it)
sends each action it wants to take to Nish Compact first, at
`POST /v1/execute`, and acts on the answer: see sections 7 and 9.
There is nothing extra to install: the agent asks over the same kind of
web call.

One detail for whoever wires this up: amounts and other numbers in a
request should be whole numbers (the example in section 7 sends
`amount_cents`, not dollars and cents). Values with decimal points
cannot be verified and the request is refused.

---

## 6. Start Nish Compact

Start it with your config (section 3). On the first start, Nish Compact
creates its signing keys and your approver setup key inside the data
folder, and prints lines like these:

```
Nish Compact data directory: vilmini-data
signing key id: …
public key: …
approver setup key: stored in vilmini-data/approver_setup_key.txt (it adds the first approver. It never approves an action)
licence: issued to Your Company Ltd, expires 2027-01-31
```

The last line is your confirmation that the licence checked out: it
names who the licence was issued to and the date it runs out.

Two files in the data folder matter to you:

- **`vilmini-data/approver_setup_key.txt`**: a key with one job: it
  adds the FIRST approver (below). It never approves an action. Keep
  it safe. After the first approver is added, only an approver can
  add more.
- **`vilmini-data/vilmini.db`**: the proof record itself
  (section 8).

**Add your approvers.** Approvers are slots, as many as your plan
allows. Each slot holds one approver: a named person (or a role,
like "the manager") who can release held actions, with their own PIN
and their own key under the hood. Your plan sets how many slots you
may have: Starter 1, Standard up to 5, Pro no limit.

**The usual way: the console form.** Open the console at
**http://127.0.0.1:8800/** and go to the Setup page. The page states
your plan and how many approvers it covers. Paste the setup key from
`approver_setup_key.txt` into the form exactly as it comes from the
file, line ending and all. You do not need to trim anything off it:
the program accepts the key as copied. Then type the approver's name
and a PIN they choose, and submit. The page confirms the approver is
added.

**The other way: a command.** The same first approver can be added
with the setup key from a terminal:

```sh
curl -X POST http://127.0.0.1:8800/v1/approvers \
  -H 'Content-Type: application/json' \
  -H 'X-Setup-Key: <the setup key from the file above>' \
  -d '{"name": "Priya", "pin": "a PIN Priya chooses"}'
```

Each approver picks their own PIN at this moment: a short PIN or
password of their choosing. **The PIN is the person:** to approve,
an approver enters only their PIN, and the program matches it to
their slot and writes their name into the record. That is why PINs
must be different from each other: if a PIN is already taken by
another slot, Nish Compact asks for a different one. Looking at what is
waiting never needs a PIN. The PIN is asked only when an approver
decides, and it signs whichever they chose: put it through, or
decline: it opens their personal key on this machine, and the
decision is signed with that key in the background. Nobody types or
pastes a long key to approve anything.

The first approver you add is the **main approver**: held actions
are their queue: they are the person expected to answer. If the
main approver is away, any other registered approver can decide
instead, the same way. The record names whoever actually
decided. To make someone else the main approver later, use
`POST /v1/approvers/main` with their name, authorised by the setup
key or by a registered approver's PIN.

The answer to the registration call includes the approver's raw
private key, shown that one time only. Save it as a backup file and
put it somewhere safe. It is not needed for approving: it is what a
forgotten PIN is reset from (below). After the first approver
exists, adding another takes a registered approver's PIN (header
`X-Approver-Pin`), and the plan's limit applies: past it, Nish Compact
refuses and says which plan and limit you hit.

**A forgotten PIN, or someone leaves.** A PIN cannot be read back.
It is the only password on that approver's key. The main approver
(or whoever holds the setup key) can reset it: `POST
/v1/approvers/reset-pin` with the approver's name, a new PIN, and
the approver's backup key file from registration. The old PIN stops
working. The new one approves. The same people can remove an
approver entirely (`POST /v1/approvers/remove`), which frees the
slot for a replacement. Resets and removals are written into the
proof record, and a removed approver's past decisions stay in it
under their name.

**The console: the program's own pages.** Open
**http://127.0.0.1:8800/** in a browser. That is the program running
on your own computer, not a public website. You will see:

- **What is waiting for a person's yes**: the main approver's
  queue. Each waiting action says what the AI wanted to do and why
  it is waiting. Beside the list, a small box in the corner keeps
  the count and the latest decisions.
- **Deciding.** Looking costs nothing and needs no PIN. To decide,
  enter your PIN beside the action and choose "Put it through" or
  "Decline." The PIN is the signature on whichever you chose, and
  the record names you.
- **The full record** (the "full record" link): every decision in
  plain words: what the AI wanted to do, the answer, why, who
  approved it if a person did, and when: with a "Check the record"
  button that recomputes the record and says whether it holds up.
- **Setup** (the "Setup" link): the setup page from section 5:
  sort each action into its pile, set spending amounts, and fill
  the approver slots. Saving there is what the program runs on.

To confirm Nish Compact is up from a terminal instead, run:

```sh
curl http://127.0.0.1:8800/health
```

The `/health` address answers with a short line of text:
`"status": "ok"`, how many entries the proof record holds, and the
record's latest check value. That line is the confirmation.

---

## 7. Run your first checked action

**A safe look first (optional).** To watch the whole thing work
before wiring up your real systems, run the included demonstration.
It starts Nish Compact in demo mode together with the example downstream
system and walks through an approval, a block, a hold for a human,
and an action whose outcome could not be confirmed:

```sh
.venv/bin/python scripts/demo_three_states.py
```

(This uses the environment the start script made in section 3.)

**Your first real action.** With Nish Compact running on your config,
send it one action request:

```sh
curl -X POST http://127.0.0.1:8800/v1/execute \
  -H 'Content-Type: application/json' \
  -d '{"agent_id": "agent-1", "action": "invoice.issue",
       "target": "customer-42", "payload": {"amount_cents": 12500}}'
```

Use an agent, an action, and a target from your own config. The
answer tells you the decision, what happened, and the request's id:
keep the id. Sections 8 and 9 use it. If the same request id is ever
sent twice, Nish Compact returns the recorded answer and never runs the
action a second time.

---

## 8. Check the proof record yourself

Every request, decision, permit, and outcome is appended to one
record: a single file (`vilmini-data/vilmini.db`) where each entry
is linked to the one before it by a SHA-256 hash chain. The file
itself refuses edits and deletes, and if the record is changed in any
other way, the chain check below shows it. That is the
point of the chain: a change cannot be hidden. It shows.

(Nish Compact keeps this one chained record. There is no record style to
choose in Nish Compact.)

**While Nish Compact is running:**

```sh
curl http://127.0.0.1:8800/v1/ledger/verify
```

It answers `"valid": true`, with the number of entries, when the
record is intact.

**Offline, on a copy of the file, with Nish Compact stopped:**

```sh
python -m vilmini.verify vilmini-data/vilmini.db
```

It prints the same verdict and stops with exit code 0 when the record
is intact, 1 when it is broken. You can run it on a backup copy
without trusting the running program at all.

You can also look at one request's full trail: what was asked, what
was decided, and what happened: with:

```sh
curl http://127.0.0.1:8800/v1/requests/<request_id>
```

And your install's public key is at
**http://127.0.0.1:8800/v1/public-key**: anyone holding it can check
a permit's signature independently.

---

## 9. What the answers mean

Every request gets a **decision** and an **execution state**.

**The three decisions:**

- **ALLOW: "checks_passed".** The agent is allowed this exact
  action, the evidence (if any is required) checks out, and there is
  a system to carry it out. Nish Compact signs a permit for that one
  action: that agent, that action, that target, those details: and
  the action runs once. If any detail changes, the permit does not
  cover it and the action must be checked again.
- **DENY: blocked.** The action does not run. The answer's `reason`
  says why, in short code:
  - `agent_unknown`: the agent is not in your config.
  - `action_not_permitted`: the action is not on that agent's list.
  - `no_route_configured`: no system is set up to carry this action
    out.
  - `evidence_missing:…`, `evidence_invalid:…`, `evidence_stale:…`:
    required evidence was not sent, did not match its content, or was
    too old.
- **ESCALATE: "human_approval_required".** The request passed every
  check, but your config says a person approves this kind of action
  first. The action waits, held, until a person releases it.

**The execution states:**

- **COMPLETED**: the action ran, and the system that carried it out
  confirmed it.
- **HELD**: waiting for a person's approval (see below).
- **NOT_EXECUTED**: the action was blocked, so it never ran.
- **FAILED**: Nish Compact sent the action and the carrying system
  answered with an error.
- **UNKNOWN**: Nish Compact sent the action but no confirmed answer came
  back, so it honestly does not know whether the action ran. An
  UNKNOWN is never retried on its own: running it again blindly
  could do the action twice. A person resolves it (see below).

**Releasing a held action.** A registered approver uses the request
id and their own PIN: the PIN alone, because the PIN is the person:

```sh
curl -X POST http://127.0.0.1:8800/v1/approve/<request_id> \
  -H 'Content-Type: application/json' \
  -d '{"pin": "your PIN"}'
```

The PIN matches the approver's slot and opens their key. The
approval is signed with it, and the record names the approver who
approved. The action then runs like an allowed one. A PIN that
matches no approver refuses, and nothing is recorded as approved.

**Declining a held action.** The same, at
`POST /v1/decline/<request_id>`, with the approver's PIN.
The action does not run, and the record names who declined it and
carries their signature: a decline is a decision, and it is signed
the same way.

**Resolving an UNKNOWN.** This asks the carrying system what it
actually did, and records its answer:

```sh
curl -X POST http://127.0.0.1:8800/v1/reconcile/<request_id>
```

The outcome becomes COMPLETED if the system confirms it acted, or
NOT_EXECUTED if the system has no record of the request. If the
system still cannot be reached or cannot say, the request stays
UNKNOWN and you can reconcile again later.

---

## 10. If Nish Compact will not start

If the licence does not check out, Nish Compact refuses to start and
prints one line beginning **"Nish Compact will not start:"**, followed by
the problem it found. Each problem, in plain words:

- **"no licence is installed…"**: the config does not name a licence
  file, and the `VILMINI_LICENCE` variable is not set either. Add
  the `licence_path` line (section 4). A common cause: a config
  copied from the example file, where the demo line was removed but
  the licence was never added.
- **"the licence file named in the config does not exist: …"**: the
  name or folder in `licence_path` is wrong. Check the spelling and
  that the file is where the config says it is.
- **"the licence file at … could not be read: …"**: the file is
  there but the program cannot open it (for example, file
  permissions). Fix the file's permissions or move it somewhere the
  program can read.
- **"the licence file is not readable licence text (it should be the
  exact file you were sent, unchanged)"**: the file's contents are
  damaged or it is not a licence file at all. Replace it with a fresh
  copy of the exact file you were sent.
- **"the licence file is incomplete: it must hold a licence document
  and its signature"**: part of the file is missing, most likely it
  was copied partway. Replace it with the exact file you were sent.
- **"the licence file is in a format this program does not
  recognise…"**: the file is a licence in a shape this version of
  Nish Compact does not know. Contact us (section 11).
- **"the licence signature does not check out: the file has been
  altered, copied wrongly, or was not issued by the vendor"**: the
  file was changed after it was issued, copied incorrectly, or is not
  one of ours. Licences cannot be edited at all: not the company
  name, not a date. Replace it with the exact file you were sent. If
  that file gives the same message, contact us.
- **"this licence is for '…', not for Nish Compact"**: the file is a
  licence for a different product. Use the Nish Compact licence file you
  were sent for this purchase.
- **"the licence's … is missing or not a date" / "… is not a readable
  date"**: the licence file is damaged. Replace it with the exact
  file you were sent, and contact us if the replacement says the
  same.
- **"this licence expired on YYYY-MM-DD: renew it and put the new
  licence file in place of the old one"**: the licence has run out.
  Renew it, swap the file, and start again. Your config, keys, and
  proof record are untouched by a renewal.

Other startup stops that are not about the licence:

- **"config file not found: …"**: the config file named on the
  command line is not there. Check the name and folder.
- **"unknown preset …"**: the config's `preset` is not `standard`
  or `cautious`. Fix the spelling.
- **"route for action … is not a usable http address"**: a route in
  the config is not a complete web address. Routes must start with
  `http://` or `https://` and name a host.

---

## 11. Getting help

If you are stuck: the program will not start, a message in section
10 does not match what you see, or a licence file you were sent does
not check out, email us at **ashley@nishtech.ca**. Tell us:

- the exact startup message, if there is one (copy it word for word),
- which step of these instructions you were on,
- and your licence's company name and expiry date (never send the
  licence file itself, and never send your PIN, your setup key, an
  approver's backup key, or your signing keys: we will never ask
  for them).

---

*End of the Nish Compact customer instructions. Questions:
ashley@nishtech.ca.*
