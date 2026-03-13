---
description: No catfishing only love.
icon: face-smile-hearts
---

# Neo Dating Apps

Romance scams and "catfishing" are an existential threat to dating platforms. While phone number verification and social media linking help, they cannot stop a determined scammer from spinning up infinite synthetic personas. By requiring high-value profiles to present a human-verified token, a platform can turn account bans into person bans, effectively demonetizing the business of romance fraud.

What we feel can be done here is to tie the user's dating profile to a persistent, privacy-preserving human ID.

#### What changes for the user

* One-time verification - To earn a "Verified Human" badge or access premium tiers, the user scans their face with mApp (or the embedded SDK). It takes six seconds and requires no ID documents.
* Silent reuse - On subsequent logins or when matching, the app silently validates the session nonce. The user doesn't need to re-scan their face unless they are recovering a lost account.
* Privacy intact - The dating platform never touches the biometric data. The payload is an opaque credential hash; the user’s real name and profile photos remain completely decoupled from their biometric identity.

#### Server-side integration

A lightweight check is added to the user onboarding or "Get Verified" API endpoint:

```js
//Endpoint: /api/v1/user/verify_human
local claims = VerifyJWT(token, AuthProvider_JWKs)

//1. Check basic token validity
if not claims or claims.expired then 
    return Error("Invalid verification token") 
end

//2. Check Chain Status (Is the credential valid?)
local status = ChainAPI.status(claims.pubKey)
if status ~= "Active" then 
    return Error("Credential is revoked or inactive") 
end

//3. Check Global Ban List (Has this human been banned before?)
if BanList.has(claims.cred_hash) then 
    return Error("User is permanently banned from this platform") 
end

//Success: Grant Badge
UserDB.update(userID, { verified: true, human_id: claims.cred_hash })
```

* JWT verification validates the signature against the Auth Provider.
* Chain status ensures the credential hasn't been revoked by the user or the network.
* Ban list is a unified key–value store mapping `cred_hash` to abuse reports.

#### Banning a bad actor

When a user is reported for harassment, solicitation, or catfishing:

1. A moderator reviews the report and clicks "Ban User."
2. The system extracts the `human_id` (cred\_hash) associated with that profile.
3. This hash is added to the platform's Permanent Deny List.

Propagation is absolute: If the banned individual deletes the app, factory resets their phone, and creates a new account with a new email and new photos, they will still be blocked the moment they attempt to verify. The system recognizes the _person_, not the metadata.

#### Operational impact

Expected effects after Proof-of-Personhood is enforced for verified tiers:

| **KPI**            | **Before**                            | **After**                            |
| ------------------ | ------------------------------------- | ------------------------------------ |
| Catfishing Reports | Frequent / High Volume                | Near Zero (for verified tier)        |
| Ban Evasion Time   | Minutes (New SIM/Email)               | Impossible (requires new face)       |
| Trust Safety Cost  | High (manual review of fake profiles) | Reduced (automated gatekeeping)      |
| User Retention     | Churn due to "bot fatigue"            | Higher engagement with trusted peers |

Admins measure success by watching the "Re-offender Rate" drop to zero. A scammer cannot "burn" a face credential the way they burn a burner phone number.

#### Privacy & UX considerations

* No biometrics on server - The platform stores only the `cred_hash`. If the dating app's database is breached, attackers find only random hashes that cannot be reversed into a face or used to spoof authentication elsewhere.
* Consent-driven - Verification is optional but incentivized (e.g., "Verified users get 2x more matches"). This preserves the casual nature of the app while offering a safe harbor for serious users.
* Granular Unlinking - Users can disconnect their human ID from a dating profile at any time (e.g., to start fresh), but they cannot disconnect it from the Ban List.

***

#### Proposed Architecture Diagram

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
    classDef system fill:#ffffff,stroke:#333333,stroke-width:1px;
    classDef check fill:#e0e0e0,stroke:#333333,stroke-width:1px,stroke-dasharray: 5 5;

    subgraph User_Flow ["User Experience"]
        direction TB
        User("<b>User</b><br/>(Scammer or Real)"):::actor
        App("<b>Dating App Client</b><br/>(Profile Creation)"):::system
        Verify("<b>mApp Verification</b><br/>(Face Scan)"):::system
        
        User --> App
        App --> Verify
    end

    subgraph Backend_Logic ["Server-Side Gatekeeper"]
        direction TB
        API("<b>API Gateway</b><br/>/user/verify"):::system
        
        subgraph Checks ["Security Checks"]
            TokenCheck("<b>1. Validate Token</b><br/>(Sig & Expiry)"):::check
            BanCheck("<b>2. Check Ban List</b><br/>(Is 'cred_hash' Blacklisted?)"):::check
        end
        
        Decision{"<b>Decision</b>"}:::system
    end

    subgraph Databases ["Data Persistence"]
        BanDB[("<b>Ban Database</b><br/>(human_id = BANNED)")]:::system
        UserDB[("<b>User Profile DB</b><br/>(human_id = LINKED)")]:::system
    end

    %% Wiring
    Verify -->|Signed Nonce| API
    API --> TokenCheck
    TokenCheck --> BanCheck
    BanCheck -.->|Read| BanDB
    
    BanCheck --> Decision
    
    Decision -- "Banned ID" --> Block("<b>BLOCK REQUEST</b><br/>(Prevent Account Creation)"):::system
    Decision -- "Clean ID" --> Allow("<b>GRANT BADGE</b><br/>(Link ID to Profile)"):::system
    
    Allow -->|Write| UserDB
```

