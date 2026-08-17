# Visor — Team Features Engineering Spec (v1)

*For the first engineering hire. These features were designed in detail but require a multi-user backend, so they are specified here rather than faked in the single-user preview. The preview codebase already demonstrates the enforcement patterns these must follow.*

**Priority: after the core backend (auth, server-side API key, per-user storage) replaces the localStorage/paste-your-own-key preview architecture.**

---

## Principles that govern everything below

1. **Enforce in code, never by instructing the model.** If a document is restricted, it must never enter a request — not its contents, not its name. "The model won't reveal it" is not a control; "the model never receives it" is. The preview's private-flag and two-step vault access already demonstrate this pattern; extend it, don't weaken it.
2. **An answer's audience may never be wider than its source's audience.** This single rule generates most of the design below.
3. **Everything the AI reasons from must be user-inspectable.** No hidden metadata layers.

---

## 1. Vault structure

Each team member has an **individual vault** (private to them, works exactly like the current single-user vault). The team additionally has a **team vault**.

### Team vault document permissions
- Every team-vault document has an access list: **all members** (default) or **named members**.
- Permission checks happen server-side at three points:
  a. **Listing** — members only ever see documents they're cleared for. Restricted docs they lack access to are invisible, not greyed out (a visible locked title is itself a leak: "Compensation—Sarah.pdf").
  b. **Triage** — the AI's document index is built per-requester, containing only their cleared documents. (Same pattern as the preview's private-flag filter, applied per-user.)
  c. **Retrieval** — even a granted request is re-checked against the requester's permissions before contents are read.

### "Private — never read by AI" flag
- Carried over from the preview, per-document, in both vault types.
- No description generation, no expiry detection, no triage inclusion, ever.
- In the team vault this composes with the access list: a document can be visible to three named people AND never AI-readable.

## 2. Chat sessions

- **Private sessions by default.** Each member's conversations are their own; Visor answers from what that member is cleared to see.
- **Shared session(s)** for the team, with the restriction below.

### Restricted content in shared chat — the private-exchange flow
When a member's question in a shared session requires a document that is restricted (not visible to every participant of that session):

1. The question is **not posted** to the shared transcript.
2. The exchange happens in the member's private session (auto-created thread, linked notification to them).
3. The shared transcript shows a **contentless marker**: "[private exchange]" — no author, no topic. The marker is visible so the record has no silent holes, but carries zero information about the content or the asker.
4. This is enforced at routing time, server-side: the triage step determines document needs *before* anything is posted, and the routing decision follows the permission check.

Rationale (agreed in design): a visible refusal leaks the question; a silent deletion falsifies the shared record; a contentless marker does neither.

### Audit log (admin-visible, Cofounder team tier+)
- Records: document access grants, permission changes, and the *occurrence* of private exchanges (timestamp + member), **not their content**.
- Purpose: restricted discussion must not become unaccountable. Admins see that it happened, never what was said.

## 3. Usage pooling
- Team AI actions are pooled; per-member caps settable by the admin.
- Every AI call is attributed to a member for the admin usage dashboard.
- Model tiering carried over from the preview: Haiku-class for triage/classification/descriptions, Sonnet-class for user-facing prose. Keep the tier map in one place (see `src/lib/anthropic.js` MODELS).

## 4. Explicitly deferred (do not build without a design round)
- End-to-end encryption of vault documents. The "private" flag covers the realistic need (AI never reads it; server access control governs who sees it). True E2EE makes documents invisible to the product and introduces key-management failure modes; revisit only on real customer demand.
- Gmail/Calendar OAuth (separate spec; Google restricted-scope verification is weeks-long — start the process early).
- OCR for scanned documents.

## 5. Acceptance tests the implementation must pass
(These mirror the tests already run against the preview code.)

- A restricted document's **name** never appears in any request built for a non-cleared member (canary-string test at the HTTP boundary).
- A member with no clearance asking about a restricted topic receives "nothing relevant found" — indistinguishable from the document not existing.
- A cleared member asking in shared chat produces: no question in the shared transcript, a contentless marker, the full exchange in their private thread, and one audit-log entry.
- A "private — never read by AI" document produces zero AI calls at save time and never appears in any triage index, including its owner's.
- Pooled usage: a member hitting their per-member cap is blocked with a clear message; the pool is decremented per call with member attribution.
