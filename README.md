# FairDraw

Secret Santa, with the odds shown.

Most Secret Santa generators shuffle names and ask you to trust them. Two things go wrong in practice. First, the usual "shuffle and retry" or randomized backtracking is not uniform once exclusions exist (couples, roommates, last year's matches), so some pairs quietly become far more likely than others. Second, when exclusions make a draw impossible, generators just say "error" and leave the organizer guessing which rule to drop.

FairDraw fixes both, in one HTML file, with no server and no accounts.

## What it does

- **Fairness audit before anyone draws.** Computes exact probabilities (subset DP, groups up to 12) and shows the full giver-to-receiver probability matrix, a pair-deviation chart with 95% confidence intervals, and an exact count of valid draws (subset DP) when the group is 12 or smaller.
- **Uniform sampling, honestly separated from constraint skew.** Draws are sampled uniformly over all valid assignments (rejection sampling, with exact permanent-weighted DP sampling when acceptance gets low). If your exclusions push a pair to 22% against a 14.3% equal share, FairDraw labels that as caused by your rules, not by the algorithm. The "Algorithm check" tab runs the naive backtracking sampler on the same rules so you can see the extra bias it adds.
- **Impossible rules get a proof, not an error.** Feasibility is checked with maximum bipartite matching. When no draw exists, FairDraw extracts the Hall witness: the exact set of givers who can only buy for too few receivers, named in plain English, with one-click buttons to remove the specific exclusions that break it.
- **Lock, receipt, private reveals.** Locking a draw produces a full SHA-256 commitment receipt you can paste into the group chat before sending anything, plus a private reveal link and 6-character code per person. Reveal payloads are encrypted with a keystream derived from the code and live in the URL fragment, which browsers never send to a server. After the exchange, the organizer can export a proof JSON and anyone can paste it into the Verify panel to recompute the hash. Budget cap and wishlist notes ride along.

## Run it

Open `index.html` in any browser. That is the whole setup. It works offline, including from `file://` (SHA-256 is bundled in pure JS because `crypto.subtle` is unavailable on `file://` in some browsers). The page boots into an 8-person example so the audit is visible immediately.

## How it works

- Allowed graph: giver i may buy for receiver j if i != j and the pair is not excluded.
- Feasibility: Kuhn's augmenting-path maximum matching. Hall witness via alternating-path BFS from unmatched givers.
- Uniform sampler: Fisher-Yates rejection sampling; if acceptance drops under 2% and n <= 12, exact DP over subsets computes completion counts and samples each receiver proportional to the number of valid completions, which is exactly uniform.
- Audit: 2,000 draws per sampler, chunked across animation frames so the page stays responsive.
- Receipt: SHA-256 over the assignment, budget, and a random salt. Reveal codes are derived from the receipt hash.

## Limits, stated plainly

- Client-side guarantee: an unbiased draw and a verifiable receipt. Players cannot peek at each other; the organizer who runs the page can. FairDraw does not pretend otherwise.
- Exact valid-draw counts and DP sampling cover groups up to 12. Larger groups use rejection sampling, which stays uniform but can get slow under very tight exclusions.
- No email sending. You copy each person's link and code and send them yourself, which keeps names and wishlists off any server.

Built by AZU for hack-mas.
