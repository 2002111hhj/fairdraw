# Testing

Automated checks run against `window.__fairdraw` in headless Chrome (file://), plus screenshot review at 1440x1000 and 390x844. Console errors: none.

| Check | Expected | Observed |
|---|---|---|
| SHA-256("abc") | ba7816bf...f20015ad (FIPS vector) | exact match |
| Uniform sampler, n=4, no exclusions, 6,000 draws | every draw a valid derangement; P(A->B) near 0.333 | 0 invalid; P = 0.338 |
| Naive sampler, same setup | valid derangements (biased only under exclusions) | 0 invalid; P(A->B) = 0.334 |
| Impossible rules (A excluded from B and C, n=3) | Hall witness S={A}, T={} | feasible=false, S=A, T empty; uniform sampler returns null |
| Empty group / 1 person | null, no crash | null / null |
| 2 people | the only swap | ["B","A"] |
| Example group audit (8 people, 5 exclusions) | exact valid-draw count from DP | 3,284 valid draws, acceptance 8.14%, exact max pair probability 20.6% vs 14.29% equal share (subset-DP marginals, no Monte Carlo jitter for n<=12) |
| Algorithm check on example | naive sampler shows extra bias | naive max gap from equal share ~15 pp vs exact uniform 6.30 pp (the 6.30 pp is constraint skew from the exclusions themselves); red-team audit verified Priya->Leo 29.07% naive vs 20.58% exact over 20,000 draws |
| Lock draw | receipt + per-person codes/links render | verified in screenshot demo/locked.png |
| Zero Chinese characters, zero external URLs in index.html | 0 / 0 | 0 / 0 |

Screenshots: demo/desktop.png, demo/mobile.png, demo/algorithm-check.png, demo/pair-deviation.png, demo/locked.png.

| Reveal flow | receiver wishlist shown, payload encrypted | Maya -> Chloe showed Chloe's note "Stationery, baking tools"; fragment is ciphertext, wrong code rejected |
| Receipt verification | proof JSON recomputes SHA-256 | Verify panel + Copy proof JSON; locked state persists in localStorage |
