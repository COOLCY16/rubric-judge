# RubricJudge

A reusable GenLayer Intelligent Contract for rubric-based scoring. A round owner defines weighted criteria, anyone submits a public URL, and validators independently grade each entry with an LLM. Validators must agree **exactly** on the grades, and totals, rankings and the winner are computed deterministically from them, so every accepted result leads to the same outcome.

Use it for hackathon judging, grant triage, bounty submissions, content review, or any "score this against a rubric" workflow. Other contracts can read results with `get_winner(round_id)` or `get_score(entry_id)`.

## How it works

1. **`create_round`**: the owner sets a title and a rubric of 1 to 5 criteria, each with a name, description and weight (1 to 10).
2. **`submit_entry`**: anyone submits a name and a public URL. One entry per address per round, up to 20 entries.
3. **`score_entry`**: anyone can trigger scoring of an entry. Every validator fetches the page and grades each criterion from 0 to 4 on a fixed scale. Validators must produce the same grades as the leader.
4. **`finalize_round`**: the owner closes the round once every entry is scored. The highest weighted total wins.
5. **`get_leaderboard`** / **`get_winner`**: read the ranking and the winner.

## Consensus design

The contract uses `gl.vm.run_nondet_unsafe` with a custom leader and validator function.

**Design principle:** consensus must be exact on the data that decides the outcome. An earlier version let validators accept scores within a tolerance of the leader's. Because the leader's scores were the ones stored, validators could approve numbers that differed from their own and that could change totals, rankings and the winner. This version removes that gap.

| Aspect | Choice |
|---|---|
| Non-deterministic block | Fetch the entry page, then grade it with the LLM |
| Grade scale | Whole numbers 0 to 4 with fixed definitions: 0 absent, 1 weak, 2 adequate, 3 strong, 4 excellent |
| Noise control | Each validator runs 3 independent gradings and takes the **median** grade per criterion |
| Leader output | `{"scores": [int, ...], "note": str}`, one grade per criterion |
| Validator rule | Re-run the grading independently; accept only if the grade list is **identical** to the leader's |
| Structural checks | Result must be a dict with exactly one integer 0 to 4 per criterion, otherwise the validator rejects it |
| Advisory text | The note is explanatory only. It is not compared and affects no total, ranking or winner |
| Total score | Computed deterministically from stored grades: `sum(grade x weight) x 100 / (4 x sum(weights))`, giving 0 to 100 |
| Tie-break | The earliest submitted entry wins a tie |
| Fallback | A page that fails to load grades zero on every criterion, with a note |
| Prompt injection | Page content is marked as untrusted, and text that tries to dictate its own grade is ignored |

Why a coarse scale: exact agreement is only realistic when the answer space is small and the levels are defined. Five levels with written definitions, a "choose the lower grade when torn" rule and median-of-three sampling make agreement achievable while keeping the consensus guarantee strict.

## Contract interface

**Write methods**

| Method | Parameters | Notes |
|---|---|---|
| `create_round` | `title`, `criteria_json` | Returns the round id |
| `submit_entry` | `round_id`, `name`, `url` | One entry per address per round |
| `score_entry` | `entry_id` | Anyone can trigger; scores once |
| `finalize_round` | `round_id` | Owner only; needs all entries scored |

**View methods**

| Method | Returns |
|---|---|
| `get_round(round_id)` | Round details, rubric and status as JSON |
| `get_entry(entry_id)` | Entry, per-criterion grades, total and note as JSON |
| `get_score(entry_id)` | Weighted total, 0 to 100 |
| `get_leaderboard(round_id)` | Ranked list of scored entries as JSON |
| `get_winner(round_id)` | Winning entry as JSON (finalized rounds only) |
| `total_rounds()` / `total_entries()` | Counters |

Example rubric:

```json
[
  {"name": "Clarity", "description": "Is it explained clearly?", "weight": 3},
  {"name": "Originality", "description": "Is the idea novel?", "weight": 2}
]
```

## Using it from another contract

```python
judge = gl.get_contract_at(Address("0x...RubricJudge address..."))
winner = json.loads(judge.view().get_winner(round_id))
# pay out, mint, or grant access to winner["submitter"]
```

## Testing in GenLayer Studio

1. Upload `rubric_judge.py` and deploy it.
2. Call `create_round` with a title and the example rubric above.
3. Submit one entry from each of two accounts.
4. Call `score_entry` for each entry and wait for ACCEPTED (scoring takes longer because of the three samples).
5. As the round owner, call `finalize_round`, then `get_leaderboard` and `get_winner`.

## Test results

Run in GenLayer Studio under Normal (Full Consensus) mode, with a two-criterion rubric (Clarity weight 3, Originality weight 2):

| Entry | URL | Grades (0-4) | Total |
|---|---|---|---|
| GenLayer | genlayer.com | 3, 3 | 75 |
| Example | example.com | 0, 0 | 0 |

- `create_round`, both `submit_entry` calls, both `score_entry` calls and `finalize_round` were accepted. One scoring attempt for the near-empty example.com page ended UNDETERMINED (no state was written) and succeeded on a later attempt
- In the Studio version used (v0.123.12) the status badge on finalized transactions shows red even for successful ones (the deploy, for example, shows red FINALIZED with Result SUCCESS); each transaction's Result field and consensus history are the real indicators
- The leaderboard ranked GenLayer first and Example second
- `get_winner(0)` returned entry 0 (GenLayer) with a total of 75
- Stored notes explain the grades: the genlayer.com entry explains decentralized AI consensus clearly, while the example.com page is a placeholder with no project content

Screenshots of the run are in the `screenshots/` folder.

## Edge cases handled

- Rubrics must be valid JSON with 1 to 5 named criteria and integer weights from 1 to 10
- One entry per address per round, and a 20-entry cap per round
- An entry can be scored only once, and only while the round is open
- `finalize_round` is owner only and refuses to run while any entry is unscored
- An unreachable page grades zero instead of blocking the round
- LLM output is clamped to integers from 0 to 4; malformed output falls back to zeros

## Limitations and ideas

- Entries must be public web pages
- A coarse 0 to 4 scale trades resolution for guaranteed agreement; wider scales need more samples or a different aggregation rule
- Three LLM samples per validator make scoring slower; the sample count is a constant that can be tuned
- Exact agreement across validators running different models can occasionally fail. A scoring attempt that ends UNDETERMINED writes nothing and can simply be retried, which picks a new leader
- Prize payout can be built on top by reading `get_winner`

## License

MIT
