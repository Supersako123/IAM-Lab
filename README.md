# Microsoft Entra ID — Enterprise IAM & Zero Trust Lab

A hands-on Identity and Access Management (IAM) administration lab built in **Microsoft Entra ID P2**. This project simulates enterprise identity governance end-to-end: least-privilege RBAC group architecture, audited Joiner-Mover-Leaver (JML) lifecycle management, Zero Trust Conditional Access enforcement, and quarterly access recertification.

---

## Lab Architecture & Scope

| Domain | Controls Implemented |
| :--- | :--- |
| **Administrative Security** | Dedicated `IAM Lab Admin` account + cloud-only `Emergency Access Account` (`bg.emergency`) break-glass account |
| **Role-Based Access Control (RBAC)** | Security group taxonomy separating baseline access, department roles, and privileged administration |
| **Identity Lifecycle (JML)** | Full onboarding (Joiner), department transfer (Mover), and offboarding (Leaver) with session revocation and audit verification |
| **Conditional Access (Zero Trust)** | Custom policies replacing Security Defaults (`CA01` MFA enforcement, `CA02` legacy auth block, `CA03` Finance location restriction) |
| **Identity Governance** | Quarterly Access Review recertification for sensitive Finance group membership |

---

## 1. Administrative Separation & RBAC Security Groups

To enforce least privilege and prevent tenant lockout, administrative duties were separated from daily user accounts and backed by a dedicated break-glass account (`bg.emergency`) excluded from all Conditional Access policies.

![Admin and Break-Glass Users](screenshots/01-admin-and-break-glass-users.png)

Four assigned security groups were created to standardize role-based provisioning across the directory:
* `SG-All-Employees` — Baseline organizational membership
* `SG-Finance-Analysts` — Access to Finance resources and stricter location-based controls
* `SG-IT-Support` — IT operations membership
* `SG-Privileged-Admins` — Privileged administrative tier

![RBAC Security Groups](screenshots/02-rbac-security-groups.png)

---

## 2. Joiner-Mover-Leaver (JML) Lifecycle & Audit Trail

The full identity lifecycle was executed and audited using a test employee account (**Alex Rivera**) to validate clean access transitions and prevent privilege creep.

### Joiner (Onboarding)
Provisioned **Alex Rivera** as an active directory member and assigned initial role-based group memberships (`SG-All-Employees` and `SG-Finance-Analysts`).

![Joiner Overview](screenshots/03-joiner-alex-rivera-overview.png)
![Joiner Finance Groups](screenshots/04-joiner-alex-rivera-finance-groups.png)

### Mover (Department Transfer)
Simulated an internal transfer from Finance to IT Support by revoking `SG-Finance-Analysts` and granting `SG-IT-Support` while maintaining baseline `SG-All-Employees` membership—eliminating lingering access from the prior role.

![Mover IT Groups](screenshots/05-mover-alex-rivera-it-groups.png)

### Leaver (Offboarding)
Executed a complete offboarding sequence: disabled sign-in (`Account enabled` unchecked), revoked active refresh tokens/sign-in sessions, and stripped all remaining security group memberships.

![Leaver Offboarding](screenshots/06-leaver-alex-rivera-offboarding.png)

### Directory Audit Log Verification
Verified every lifecycle action in **Entra ID Audit Logs**—capturing `Add user`, `Update PasswordProfile`, group membership additions/removals, `Disable account`, and `Update StsRefreshTokenValidFrom` (session revocation) in chronological order.

![JML Audit Logs](screenshots/07-jml-audit-logs-alex-rivera.png)

---

## 3. Conditional Access & Enforcement Validation

Three custom Conditional Access policies were built to replace Microsoft's baseline Security Defaults with granular Zero Trust controls:

| Policy Name | Scope | Control | Exclusion |
| :--- | :--- | :--- | :--- |
| `CA01 - Require MFA for All Users` | All users / All cloud resources | Require multifactor authentication | `Emergency Access Account` |
| `CA02 - Block Legacy Authentication` | All users / Legacy auth clients | Block access | `Emergency Access Account` |
| `CA03 - Block Finance Access from Unapproved Locations` | `SG-Finance-Analysts` | Block access outside approved named locations | `Emergency Access Account` |

### Staged Rollout & "What If" Simulation
All three policies were first staged in **Report-only** mode to prevent accidental lockouts during testing.

![Conditional Access Policies](screenshots/08-conditional-access-policies.png)

Using the Conditional Access **What If** evaluation tool (simulated for test user **Jordan Lee** on `Windows` / `Browser`), confirmed that `CA01 - Require MFA for All Users` matched and applied as expected before enabling enforcement.

![Conditional Access What If](screenshots/08b-conditional-access-what-if.png)

### Live Enforcement & Sign-In Log Verification
After validating policy impact, **Security Defaults** were disabled and the policies were switched to **On**. A live sign-in attempt by **Jordan Lee** to the **Azure Portal** triggered an MFA challenge and logged an `Interrupted` (`50074`) event. Inspecting the **Conditional Access** tab in Sign-in Logs confirmed `CA01 - Require MFA for All Users` evaluated with **Result: Failure** (MFA requirement not satisfied), while `CA02` and `CA03` correctly evaluated as **Not Applied**.

![Sign-in Log Jordan Lee Interrupted](screenshots/09-signin-log-jordan-lee-interrupted.png)

---

## 4. Identity Governance — Access Reviews

Configured and executed a recurring **Access Review** (`Q4 Finance Group Access Recertification`) targeting all members of `SG-Finance-Analysts`, assigned to `IAM Lab Admin` as the reviewer.

* **Jordan Lee:** `Approved` — retained Finance group membership
* **Sam Taylor:** `Denied` — flagged for removal to enforce least privilege

![Access Review Results](screenshots/10-access-review-q4-finance-results.png)

---

## Key Operational Takeaways & Troubleshooting Notes

* **Zero-Gap Migration from Security Defaults:** Security Defaults and enforced Conditional Access policies cannot coexist. Building and validating policies in **Report-only** mode first—then disabling Security Defaults immediately before toggling policies **On**—prevents any window of unprotected sign-ins.
* **Lockout Prevention:** Declined Entra ID's default prompt to exclude the active Global Administrator account from `CA01`/`CA02`, relying instead on the dedicated `Emergency Access Account` (`bg.emergency`) so daily admin accounts remain protected by MFA.
* **Sign-In Log Triage:** Conditional Access only evaluates *after* primary authentication succeeds. Wrong-password attempts terminate early and log `Conditional Access: Not applied`, whereas valid credentials halted at the MFA prompt produce `Interrupted` (`50074`) entries with explicit policy results under the **Conditional Access** drawer.
* **Access Review Scope Pitfall:** Entra ID group Access Reviews default to **Guest users only**; switching the scope to **All users** is required to recertify internal employees.