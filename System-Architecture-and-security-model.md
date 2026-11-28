## 1. High-Level System Architecture & Actor Flow
```mermaid
flowchart LR
    Sponsor[Sponsor / Business] -->|1. Deposit Funds + Set Verifier| Pool[(BountyPool PDA<br/>Rust Escrow)]
    Verifier[Whitelisted Community Verifier] -->|2. Mint Non-Transferable Pass| Pass[(LearnerPass PDA)]
    Learner[Youth Learner] -->|3. Submit Upskilling Proof| Verifier
    Verifier -->|4. Co-Sign Milestone Verification| Pool
    Pool -->|5. Instant Micro-Payout| Learner
    Learner -.->|6. Off-Ramp Hook| Bridge[Mobile Money / Voucher Bridge]
    Pool -.->|7. Top 5% Track Completion| Talent[Sponsor Talent Pipeline]

erDiagram
    BOUNTY_POOL ||--o{ LEARNER_PASS : gates
    BOUNTY_POOL {
        pubkey sponsor
        pubkey verifier
        u64 pool_id
        u64 reward_per_quest
        u64 remaining_balance
        u64 daily_verifier_cap
        u64 spent_today
        i64 last_reset_unix
    }
    LEARNER_PASS {
        pubkey learner
        pubkey pool
        u16 completed_quests_bitmap
        u64 total_earned
        u32 reputation_score
    }

sequenceDiagram
    actor L as Youth Learner
    actor V as Whitelisted Verifier
    participant P as Rust Anchor Program
    participant Vlt as BountyPool PDA

    L->>V: Submits GitHub PR or Practical Proof
    V->>P: Calls claim_milestone(quest_id)
    P->>P: Verify LearnerPass PDA exists
    P->>P: Check quest_id bit == 0
    P->>P: Check daily cap limit
    P->>Vlt: Deduct reward_per_quest
    Vlt->>L: Transfer micro-payout
    P->>P: Set quest bit = 1 and update score

flowchart TD
    T1[Threat: Sybil Bot Farm] -->|Blocked by| M1[Non-Transferable LearnerPass PDA<br/>Minted by Whitelisted Verifier]
    T2[Threat: Double-Claiming Quests] -->|Blocked by| M2[u16 Bitmask Check<br/>Reverts if quest bit == 1]
    T3[Threat: Verifier Collusion or Drain] -->|Blocked by| M3[Sponsor-Assigned Verifier Key<br/>24h Rolling Daily Payout Cap]
    T4[Threat: Volatility and Off-Ramp Gap] -->|Mitigated by| M4[Stablecoin Denominated Rewards<br/>Voucher and Mobile Money Bridge]



