## Repository Project Description (297 Characters)
Documentation of an identity security engineering project configuring a Microsoft Entra ID (MEID) Conditional Access (CA) policy to block file downloads in Office 365 SharePoint Online (SPO) using Conditional Access App Control (CAAC), isolating a silent policy bypass to a tenant licensing deficit.

---

## Project Technical Summary: Session Interception & Licensing Dependency Audit

### 1. Active Policy Configurations
The Microsoft Entra ID (MEID) Conditional Access (CA) policy was built directly inside the identity management blade to enforce session-level security boundaries:
*   **Target Application:** Explicitly scoped to **Office 365 SharePoint Online (SPO)** to isolate file-sharing traffic.
*   **Identity Inclusion Scope:** Configured with an inclusive **All Users** assignment rule to ensure the target test account (`semi-important1`) was fully captured by the policy engine.
*   **Identity Exclusion Scope:** Strict negative constraints were applied to exclude specific emergency or top-secret administrative entities, validating that the test account was successfully caught within the active inclusion scope.
*   **Access Controls (Session):** The **Use Conditional Access App Control (CAAC)** parameter was actively checked, with the drop-down enforcement mechanism explicitly set to **Block downloads**.
*   **Policy State:** Set to **On** to ensure active token evaluation.

### 2. Architectural Design & Intended Behavior
The configuration relies on a real-time reverse proxy redirection architecture. When a user completes authentication, Microsoft Entra ID (MEID) is designed to append a session handoff marker to the authentication token. This marker routes the user's connection through the Microsoft Defender for Cloud Apps (MDCA) proxy pool, rewriting the standard web address into a secure proxy Uniform Resource Locator (URL) containing `.mcas.ms`. Once encapsulated within the reverse proxy session, the security engine monitors the data stream, immediately intercepting and serving an access-denied block page whenever a binary file download stream is initiated.

### 3. Root Cause of Silent Bypass (Licensing Deficit)
During live-session validation, the test user account bypassed the file restriction entirely, accessing and downloading resources natively without receiving a proxy Uniform Resource Locator (URL) rewrite. An analysis of the global tenant state isolated the failure to a structural licensing deficit:
*   **Active Entitlements:** The lab tenant natively possesses licenses for Microsoft Entra ID P1, Microsoft Entra ID Protection P2, and Microsoft Entra ID Governance.
*   **The Deficiency:** Whis these licenses support advanced risk detection and policy evaluation, they do not include the Cloud Access Security Broker (CASB) core entitlement required to provision the reverse proxy infrastructure. 
*   **System Impact:** Because the tenant lacks a standalone **Microsoft Defender for Cloud Apps (MDCA)** license, a **Microsoft 365 E5** license, or a **Microsoft 365 E5 Security** license, the master routing bridge inside the Microsoft Defender Portal (MDP) settings area remains completely unprovisioned. This results in a silent bypass where the identity engine evaluates the policy but has no underlying security proxy engine available to receive the session handoff.

### 4. Next Actions & Validation Plan
The current policy configuration will remain fully intact and active within Microsoft Entra ID (MEID). To complete deployment execution:
1.  **Entitlement Acquisition:** Access the Microsoft 365 Admin Center Marketplace and activate a free 30-day trial of a standalone Microsoft Defender for Cloud Apps (MDCA) or a comprehensive Microsoft 365 E5 license to provision the back-end infrastructure.
2.  **Sync Propagation:** Allow 10 to 15 minutes for the global licensing entitlement to fully replicate across the Microsoft Entra ID (MEID) authentication endpoints and the Microsoft Defender Portal (MDP).
3.  **Verification Test:** Open a fresh Incognito browser window, navigate directly to the Office 365 SharePoint Online (SPO) site link to authenticate as the test user, and verify that the `.mcas.ms` proxy Uniform Resource Locator (URL) engages and actively blocks file downloads.
