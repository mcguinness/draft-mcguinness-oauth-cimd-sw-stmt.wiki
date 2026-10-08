# Value, Novelty, and Objections

A positioning note for the CIMD Software Statement family, written ahead of the first (-00) submission. It assesses whether the drafts are worth publishing, what is genuinely new in them, and the objections the OAuth working group is likely to raise, with our answers. It reflects `main` as of 2026-10-08 (commit `8e48b99`).

## Verdict

The core is worth publishing as an individual draft. The statement draft and the MCP profile carry the value; the registration and issuance drafts are useful but secondary, and signals can wait. The likely working-group reaction is interest, followed by a request for deployment experience before any adoption call.

## What is new

Software statements ([RFC 7591](https://www.rfc-editor.org/rfc/rfc7591)), allowlists, and federation trust marks all exist. The combination these drafts define does not:

* **A review bound to exact bytes.** A third party's review is bound to the exact octets of a self-hosted [Client ID Metadata Document](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/). CIMD gives a client an identity URL but no way to say "this version was vetted", and no way to notice when the document changes.
* **Portable without a federation.** One review is honoured by many authorization servers, each trusting the reviewer locally and scoped to the client identifier namespaces it may vouch for. A review can be withdrawn through Token Status List.
* **Enforced at admission, with no registration.** A statement is presented in a request or pulled from where the client's document points. That is the shape of MCP, which has deprecated Dynamic Client Registration in favour of Client ID Metadata Documents.

The demand is visible. MCP's [SEP-1289](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1289) proposed verifying "which client software is making requests" with signed tokens and configurable trust anchors. It was closed and marked dormant: the need is real and the ecosystem has not yet settled on a design.

## Value by document

| Document | Value | Notes |
| --- | --- | --- |
| [CIMD Software Statement](https://mcguinness.github.io/draft-mcguinness-oauth-software-statement-issuance/draft-mcguinness-oauth-cimd-sw-stmt.html) (about 46 pages) | High | The contribution. Submit first. |
| [MCP profile](https://github.com/mcguinness/draft-mcguinness-oauth-software-statement-issuance/blob/main/mcp/reviewed-client-software.mdx) | High leverage | Matters only if MCP takes it up. Needs the statement -00 submitted first, so it can cite a pinned revision. |
| [CIMD Software Statement Registration](https://mcguinness.github.io/draft-mcguinness-oauth-software-statement-issuance/draft-mcguinness-oauth-cimd-sw-stmt-registration.html) (about 17 pages) | Moderate | Fills a real RFC 7591 gap: registrations that outlive the review behind them. The ecosystems that consume statements at registration today carry metadata in the statement and will not adopt digest binding quickly. |
| [CIMD Software Statement Issuance](https://mcguinness.github.io/draft-mcguinness-oauth-software-statement-issuance/draft-mcguinness-oauth-cimd-sw-stmt-issuance.html) (about 40 pages) | Moderate, unproven | Standardizes what every issuer currently builds ad hoc, including asynchronous review through Deferred Token Response. Nobody issues yet. |
| [Shared Signals Events](https://mcguinness.github.io/draft-mcguinness-oauth-software-statement-issuance/draft-mcguinness-oauth-cimd-sw-stmt-signals.html) (about 11 pages) | Low | An optional accelerator for withdrawal. Hold until status-list deployments ask for it. |

## Likely objections and our answers

### 1. "This is CIMD plus an allowlist, or CIMD pre-registration."

An allowlist is local, unversioned, and does not travel. A statement binds a review to the bytes reviewed, makes it portable to every server that trusts the reviewer, and makes it withdrawable. CIMD itself (Section 4.3) permits carrying a software statement with a Client ID Metadata Document but defines nothing about it. This family defines that missing piece.

### 2. "Use OpenID Federation trust marks."

Trust marks require joining a federation, and Federation's Resolved Metadata is derived by policy, so it is not the octets a digest covers. The two compose: a federation can supply issuer trust, as the [Federation sketch](https://github.com/mcguinness/draft-mcguinness-oauth-software-statement-issuance/blob/main/openid-federation-sketch.md) shows. This family serves ecosystems that will not federate, MCP among them.

### 3. "Use Attestation-Based Client Authentication."

[ABCA](https://datatracker.ietf.org/doc/draft-ietf-oauth-attestation-based-client-auth/) attests a running instance and the key it holds. A statement attests software and the metadata a reviewer evaluated. They differ in subject, authority, lifetime, and effect, and they compose; the statement draft sets out the comparison.

### 4. "The enterprise identity provider already decides which clients users may use."

Identity-provider policy, carried by an ID-JAG under MCP's Enterprise-Managed Authorization, answers per grant and needs a user present. It does not cover a client acting with no user, reuse of one review across many servers, or a change to the client's metadata after review. The MCP profile composes the two on the same `jwt-bearer` request: the ID-JAG says whether this user may use the client now, and the statement says who reviewed the software and against which bytes.

### 5. "Who issues these? Nobody does."

This is the strongest objection, and our answer is partial. Candidates are MCP server vendors' marketplaces, authorization-server vendors' verified-client programs, enterprise security teams, and client catalogs. Two things lower the bar: with pulled statements, clients change nothing beyond publishing a URL, and the issuer is an ordinary authorization server role. It still needs one issuer and one consuming server shipping before anyone believes it.

### 6. "A byte-exact digest is brittle."

That is deliberate: what was reviewed must be exactly what is served, and any change, even whitespace, needs fresh review. A canonicalized or partial-review digest is a named extension point. The drafts acknowledge the unavoidable gap between publishing a changed document and receiving a statement over it.

### 7. "Too big: four drafts and several ways in."

The family was split for exactly this reason. The core defines one deployable path: runtime admission, by a statement presented or pulled. Registration, issuance, and signals are optional and depend on the core in one direction only. The core is still long; trimming security considerations that restate normative text should bring it to about 35 to 40 pages.

### 8. "A software statement with no metadata misuses RFC 7591's member."

The statement asserts metadata by reference, through its digest, rather than by value. Statement signing keys live in a dedicated key set that RFC 7591 servers not implementing the profile never consult, so they cannot verify one and take metadata from the request instead. Explicit `typ` distinguishes the artifact, and use at registration is opt-in through `consumable_at`.

### 9. "Desktop and loopback clients get nothing."

True, and stated plainly. Another application on the same device can claim a loopback redirect, so no review can be attributed to the presenter; CIMD concedes the same impersonation risk. Such clients are review-only: they participate without a review being mistaken for proof of the presenter. Public clients with `https` redirects are bound by those redirects and a DPoP key.

### 10. "Too many dependencies on drafts."

CIMD, Deferred Token Response, Token Status List, and the Identity Assertion Authorization Grant are all OAuth working group drafts. Deferred Token Response matters only to deferred issuance, and the identity assertion grant only for `aud_tenant`.

## What would strengthen the case before submission

1. **CIMD editors.** Get their view on `software_statements_uri` and on the rule that a statement of this profile is never consumed from the document's own `software_statement` member. Their support defuses objection 1.
2. **A prototype.** One issuer plus one MCP authorization server pulling statements. Even a demonstration answers objection 5.
3. **Trim the core.** Cut security considerations that restate normative text.
4. **Lead with the use case.** Present the MCP use case with the profile at the next IETF meeting, rather than presenting four drafts as a suite.

## Sources

* [OAuth Client ID Metadata Document, draft -02](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-client-id-metadata-document-02)
* [OAuth 2.0 Attestation-Based Client Authentication](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-attestation-based-client-auth)
* [MCP SEP-1289: Client Identity Verification via JWT and Public Keys](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1289)
* [MCP authorization specification, 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
* [WorkOS: Dynamic Client Registration in MCP](https://workos.com/blog/dynamic-client-registration-dcr-mcp-oauth)
* [MCP Registry in 2026](https://digitalthoughtdisruption.com/2026/07/20/mcp-registry-discover-verify-safely-connect-servers/)
