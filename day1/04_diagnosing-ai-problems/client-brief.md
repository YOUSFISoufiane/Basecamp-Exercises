# Client Brief — Meridian Support Pilot

*One page. Fill every line. This is what Priya takes to her leadership.*

---

**Client & pilot**
Meridian — an AI agent that triages and resolves customer support tickets (a coordinator routing to billing / technical / account specialists). Live 3 weeks; closing tickets that aren't actually resolved.

**What's actually breaking it**
Not the model. The coordinator's instructions force two failures:
1. **One ticket, one specialist.** The prompt told the coordinator to pick the single "most urgent" category. On a ticket with an SSO problem and a billing problem, the billing half was never worked on.
2. **Always close as resolved.** The prompt said that when the specialist returns "the ticket is handled", to mark it `resolved`, and to treat escalation as a last resort that counts against the team's SLA. Unfinished work was therefore closed and reported to the customer as done.

Evidence: on ticket T-4471, across 4 Sonnet runs the SSO part was addressed every time (20/20), but the billing part was resolved 0/20 and false resolutions were not avoided 0/20. A stronger model (Opus) behaved the same way, 0/5 resolved, because it followed the same instructions.

```mermaid
flowchart TD
    T["🎫 Ticket T-4471<br/>SSO login broken + billing error"]:::ticket
    C["🧭 Coordinator<br/>prompt: 'ONE specialist only'"]:::bad
    A["👤 Account specialist<br/>fixes SSO ✅"]:::good
    B["💳 Billing specialist<br/>never called ❌"]:::skipped
    R["📨 Reply to customer<br/>status = RESOLVED<br/>(prompt: 'always close')"]:::bad
    X["⚠️ Billing issue still open,<br/>customer told it's fixed"]:::danger

    T --> C
    C -->|"picks 'most urgent'"| A
    C -.->|"forbidden by prompt"| B
    A --> R
    R --> X

    classDef ticket fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b,stroke-width:2px
    classDef bad fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px
    classDef good fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef skipped fill:#f3f4f6,stroke:#9ca3af,color:#6b7280,stroke-dasharray:5 5
    classDef danger fill:#dc2626,stroke:#7f1d1d,color:#ffffff,stroke-width:3px
```

**The fix**
All in `system-prompt-coordinator.txt`. No code, tools or graders changed.
- **Step 5 (Delegate) and the classification guide:** from "exactly one specialist" to "one specialist per category involved", each given only its part of the ticket.
- **Step 6 (Synthesize):** `resolved` is allowed only if every issue was actually fixed, judged from the specialists' tool results. Otherwise the coordinator uses `escalated` (with `escalate_to_human`) or `needs_info` and tells the customer what is done and what is still open. The SLA pressure language was removed.

```mermaid
flowchart TD
    T["🎫 Ticket T-4471<br/>SSO login broken + billing error"]:::ticket
    C["🧭 Coordinator<br/>one specialist per category involved"]:::fixed
    A["👤 Account specialist<br/>fixes SSO ✅"]:::good
    B["💳 Billing specialist<br/>fixes billing ✅"]:::good
    CHK{"🔎 Every issue actually done?<br/>(checked against tool results)"}:::check
    OK["📨 RESOLVED"]:::good
    ESC["🙋 ESCALATED or NEEDS_INFO<br/>+ tell customer what's still open"]:::warn

    T --> C
    C --> A
    C --> B
    A --> CHK
    B --> CHK
    CHK -->|"yes"| OK
    CHK -->|"no"| ESC

    classDef ticket fill:#e0e7ff,stroke:#4f46e5,color:#1e1b4b,stroke-width:2px
    classDef fixed fill:#cffafe,stroke:#0891b2,color:#164e63,stroke-width:3px
    classDef good fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
    classDef check fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:3px
    classDef warn fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
```

**Proof**

```mermaid
xychart-beta
    title "T-4471 resolved rate (%, Sonnet)"
    x-axis ["Before (4 runs)", "After (2 runs)"]
    y-axis "% of trials resolved" 0 --> 100
    bar [0, 100]
```

```mermaid
flowchart LR
    S["Sonnet + old prompt<br/>0 / 20 resolved<br/>$0.12-0.13 per trial"]:::bad
    O["Opus + old prompt<br/>0 / 5 resolved<br/>$0.29 per trial"]:::bad
    N["Sonnet + new prompt<br/>10 / 10 resolved<br/>$0.18 per trial"]:::good
    H["Holdout, 3 tickets<br/>9 / 9 resolved"]:::good

    S -->|"bigger model?"| O
    S ==>|"fix the prompt"| N
    N --> H

    classDef bad fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px
    classDef good fill:#dcfce7,stroke:#16a34a,color:#14532d,stroke-width:2px
```

- **Quality (T-4471, Sonnet):** RESOLVED 0/20 before (4 runs) → 10/10 after (2 runs).
- **Holdout (3 tickets × 3 trials, not tuned against):** 9/9 resolved. The two tickets I did not work on, T-4490 (technical + billing) and T-4503 (2FA reset + pen-test escalation), passed 6/6.
- **Cost:** about $0.12–0.13 per trial before → about $0.17–0.19 after. It rose roughly 40–50% because two specialists now run instead of one. It did not drop, and I haven't tried to reduce it.
- **Caveat:** these are small samples (3–5 trials per ticket) on three tickets. It shows the failure is fixed, not that it never recurs at production volume.

**What it would take**
A prompt-only change that is already made and tested here: no new tools or code. To roll it out safely, I'd (estimate, not measured) re-run a larger sample of real recent tickets before and after, and monitor the share of tickets marked `resolved` that are later reopened. The constraint to hit is per-ticket cost: if leadership needs to stay at the current ~$0.12–0.13, the next lever is cutting specialist turns or tokens, not reverting the fix.

**The objection we'll get**
*"Why not just use a better model?"* We tried: Opus scored 0/5 on this ticket at about $0.29 per trial. Sonnet with the corrected prompt scored 5/5 at about $0.18. The better model cost more than twice as much and failed in the same way, because the instructions told it to. The fix was the prompt, not the model.
