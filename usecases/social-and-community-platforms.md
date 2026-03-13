---
description: True human talks, no BS.
icon: thumbs-up
---

# Social & Community Platforms

#### Sybil-Resistant Discourse

Online communities face a dual crisis: Bot armies that manufacture artificial consensus on social platforms, and Sybil attackers that manipulate voting outcomes in governance forums. Whether it's "astroturfing" a product launch or swinging a DAO proposal, the root vulnerability is the same: creating a new account is free, but being a unique human is costly.

By integrating a privacy-preserving Proof-of-Personhood layer, platforms can restore "One Person, One Voice" without requiring invasive ID checks or doxxing users.

#### What changes for the user

* Tiered Visibility - Unverified users can still post, but "Verified Humans" get priority in algorithm ranking and replies. This naturally suppresses bot spam without strict censorship.
* Fair Governance - In voting scenarios, users prove their uniqueness to cast a ballot. This enables Quadratic Voting and other advanced democratic tools that were previously impossible due to multi-account cheating.
* Pseudonymity Preserved - A user can be "CryptoKing99" or "AnonUser" and still prove they are a unique human. The platform knows _that_ they are real, but not _who_ they are.

#### Server-side integration

The integration logic handles two distinct flows: Rate Limiting (Social) and Vote Weighting (Governance).

```javascript
//Endpoint: /api/v1/action/post_or_vote
local claims = VerifyJWT(token, AuthProvider_JWKs)

//SCENARIO A: SOCIAL FEED (Twitter/Reddit Style)
if action == "post" then
    if claims.is_human then
        // Verified humans get high limits and algorithmic boost
        RateLimit.set(user_id, 1000_requests_per_hour)
        Post.setFlag(user_id, "Prioritized")
    else
        // Unverified accounts (bots/anons) get strict limits
        RateLimit.set(user_id, 50_requests_per_hour)
        Post.setFlag(user_id, "Untrusted")
    end
end

//SCENARIO B: GOVERNANCE VOTE (DAO/Forum Style)
if action == "vote" then
    //Check if this human credential has already voted
    if VoteRegistry.has(claims.cred_hash, proposal_id) then
        return Error("One person, one vote. Duplicate blocked.")
    end

    //Record the vote tied to the human ID, not just the account
    VoteRegistry.record(claims.cred_hash, proposal_id, vote_data)
end
```

* Social Logic: Instead of banning bots, we "de-amplify" them. This preserves free speech while protecting the signal-to-noise ratio.
* Governance Logic: The system tracks the `cred_hash` (Human ID) to ensure that even if a user has 10 different wallet addresses, they can only influence the vote once.

#### Stopping the Sybil Attack

The primary operational benefit is the neutralization of "Sock Puppet" attacks.

* Attack Vector: An attacker scripts 1,000 accounts to downvote a post or sway a poll.
* Defense: The platform requires a Proof-of-Personhood token for the action to count (or carry full weight).
* Outcome: The attacker cannot generate 1,000 unique faces. The attack becomes economically impossible.

#### Operational impact

| **KPI**             | **Before**                    | **After**                        |
| ------------------- | ----------------------------- | -------------------------------- |
| Sentiment Analysis  | Skewed by bot farms           | Representative of real user base |
| Governance Fairness | Whales/Sybils dominate        | 1-Person-1-Vote enforced         |
| Moderation Load     | High (chasing throwaways)     | Low (native Sybil resistance)    |
| Ad Revenue          | Lower (advertisers hate bots) | Higher (verified human audience) |

#### Privacy & UX considerations

* Anti-Doxxing - Unlike "Blue Checks" that often require government ID, this system requires only liveness. Governance forums can remain anonymous while being Sybil-resistant.
* Contextual Unlinking - A user can use their Human ID for a governance vote on Monday, and use it for a completely unrelated social account on Tuesday. The platform cannot link the two accounts unless the user explicitly connects them.

***

#### Proposed Architecture Diagram

The following diagram visualizes how the system filters distinct "Sybil" attempts versus legitimate human interactions.

```mermaid
graph TD
    %% Force Grayscale Theme
    %%{init: {
      'theme': 'base',
      'themeVariables': {
        'primaryColor': '#ffffff',
        'primaryTextColor': '#000000',
        'primaryBorderColor': '#333333',
        'lineColor': '#333333',
        'secondaryColor': '#f4f4f4',
        'tertiaryColor': '#e0e0e0',
        'clusterBkg': '#fafafa',
        'clusterBorder': '#999999'
      }
    }}%%

    classDef actor fill:#eeeeee,stroke:#333333,stroke-width:1px,rx:5,ry:5;
    classDef bot fill:#333333,stroke:#000000,stroke-width:1px,rx:5,ry:5,color:#ffffff;
    classDef system fill:#ffffff,stroke:#333333,stroke-width:1px;
    classDef gate fill:#e0e0e0,stroke:#333333,stroke-width:2px;

    subgraph The_Attack ["The Sybil Attack (Input)"]
        direction TB
        Attacker("<b>Attacker</b><br/>(1 Person, 100 Scripts)"):::bot
        UserA("<b>Real User A</b>"):::actor
        UserB("<b>Real User B</b>"):::actor
    end

    subgraph The_Filter ["Mercle Identity Filter"]
        direction TB
        Gatekeeper{"<b>Check Unique Human?</b>"}:::gate
        
        Logic1("<b>Attacker Request 1</b><br/>(Passes Liveness)"):::system
        Logic2("<b>Attacker Request 2...100</b><br/>(Fails: Duplicate Face)"):::system
    end

    subgraph Platform_Impact ["Platform Response"]
        direction TB
        
        subgraph Social ["Social Feed"]
            Boost("<b>Boost / Verify</b><br/>(High Trust)"):::system
            Suppress("<b>Suppress / Rate Limit</b><br/>(Low Trust)"):::bot
        end

        subgraph Governance ["Governance Forum"]
            Count("<b>Count Vote</b><br/>(Weight = 1)"):::system
            Discard("<b>Discard Vote</b><br/>(Weight = 0)"):::bot
        end
    end

    %% Wiring
    UserA --> Gatekeeper
    UserB --> Gatekeeper
    
    Attacker --> Logic1
    Attacker --> Logic2
    
    Logic1 --> Gatekeeper
    Logic2 -->|Rejected by Network| Gatekeeper

    %% Outcomes
    Gatekeeper -- "Verified Unique" --> Boost
    Gatekeeper -- "Verified Unique" --> Count
    
    Gatekeeper -- "Duplicate / No Proof" --> Suppress
    Gatekeeper -- "Duplicate / No Proof" --> Discard
```
