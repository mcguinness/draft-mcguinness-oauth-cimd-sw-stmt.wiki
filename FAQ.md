# Frequently Asked Questions

Common questions about the CIMD Software Statement drafts: what they are for, how they compare with existing OAuth work, and what deploying them involves. The answers describe the -00 revisions submitted on 2 November 2026, and the working drafts as of that date. The drafts themselves are linked from the [README](https://github.com/mcguinness/draft-mcguinness-oauth-cimd-sw-stmt#readme).

## The basics

### What problem do these drafts solve?

The [OAuth Client ID Metadata Document](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/) (CIMD) lets a client identify itself by a URL that serves its metadata, so an authorization server can accept it without prior registration. What the document says is the client's own claim, and it can change at any time.

An organization that reviews client software has no standard way to record that it reviewed a particular version of that document. An authorization server has no standard way to enforce such a review when the client arrives. These drafts define both, so one review can be honoured by many authorization servers.

Put another way, CIMD tells an authorization server where a client's metadata lives, not whether anyone approved it. When the reviewer and the authorization server are different organizations, or the reviewer should not take part in every grant, each server needs an interoperable way to answer four questions:

* Who approved this client configuration?
* Is this the configuration they approved?
* Does that approval apply here, and is it still acceptable?
* Is the requester bound to that configuration?

The statement draft connects those answers to OAuth processing, so a review made once is enforced the same way by every server that trusts its issuer. That saves each server a separate integration review and leaves less room for an implementation to attach an approval to the wrong metadata.

### Why now?

The [MCP authorization specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization) recommends CIMD and deprecates Dynamic Client Registration, which it keeps only for backward compatibility. Where registration was the point at which an operator approved a client, that checkpoint goes away, but the need for approval does not. Specifying how a review binds to a CIMD document now can help implementations converge before they build incompatible approval formats and enforcement rules.

### What is a CIMD software statement?

A signed JWT, issued by a party an authorization server trusts, that names a client by its metadata document URL and carries a digest of the exact bytes of the document that was reviewed. It profiles the software statement of [RFC 7591](https://www.rfc-editor.org/rfc/rfc7591). It carries no client metadata of its own: the document remains the metadata, and the statement records the decision about it. Admission on a statement grants no access to resources: the authorization server's own policy, and the resource owner's authorization where a grant involves one, still govern what it issues.

### Which documents are there, and which do I need?

| Document | What it defines | Who needs it |
| --- | --- | --- |
| [CIMD Software Statement](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-cimd-sw-stmt/) | The statement, its validation, issuer trust, and admitting a client at request time on the strength of a statement | Every implementer. The other documents build on it. |
| [CIMD Software Statement Registration](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-cimd-sw-stmt-registration/) | Consuming a statement in an RFC 7591 registration, bounding the registration by the statement's expiry, and renewing it | Authorization servers that register clients dynamically |
| [CIMD Software Statement Issuance](https://mcguinness.github.io/draft-mcguinness-oauth-cimd-sw-stmt/draft-mcguinness-oauth-cimd-sw-stmt-issuance.html) | How a client obtains a statement: token exchange, a redirect flow, and asynchronous review | Issuers that want an interoperable issuance flow |
| [CIMD Software Statement Lifecycle](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-cimd-sw-stmt-lifecycle/) | Withdrawal and refusal records, supersession of earlier statements, and requiring and replacing a statement on refresh, with Token Status List as one withdrawal mechanism and optional Shared Signals events so that servers check sooner | Deployments whose reviews can change before earlier statements expire, and the attested-keys draft |
| [CIMD Software Statement Attested Instance Keys](https://mcguinness.github.io/draft-mcguinness-oauth-cimd-sw-stmt/draft-mcguinness-oauth-cimd-sw-stmt-attested.html) | An extension in which an attester the authorization server trusts vouches for an installation's key, so a native application with loopback redirects can be admitted through PAR | Deployments admitting native applications, typically on managed devices |
| [Reviewed Client Software](https://github.com/mcguinness/draft-mcguinness-oauth-cimd-sw-stmt/blob/main/mcp/reviewed-client-software.mdx) | A profile of the statement draft for Model Context Protocol authorization servers | MCP deployments |

Only the first is required. The others are optional and depend on it, not the other way round.

### What is the status of the drafts?

The statement, registration, and lifecycle drafts were submitted to the IETF as individual Internet-Drafts on 2 November 2026; the table above links their Datatracker pages. They are not working group documents. The issuance and attested-keys drafts are working drafts kept in this repository for discussion. The editor's copies are rebuilt from this repository on every change, so they can be ahead of the submitted revisions. The MCP profile is written for proposal to MCP's authorization extensions repository. There are no deployments yet.

## How it compares

### What already exists, and what do these drafts add?

| Existing mechanism | What it provides | What these drafts add |
| --- | --- | --- |
| [RFC 7591](https://www.rfc-editor.org/rfc/rfc7591.html#section-2.3) software statements | Signed assertions about client metadata at registration | A statement bound by digest to a separately hosted CIMD, admission without registration, and lifecycle rules |
| [CIMD](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/) | URL-based client identity and metadata, with a software statement allowed inside the document | A statement outside the document, which can bind to its exact bytes, plus presenter checks and rules for continuing the grant |
| [OpenID Federation](https://openid.net/specs/openid-federation-1_0.html) | Third-party trust, metadata policy, and Trust Marks resolved through a federation | A CIMD-specific mechanism with directly configured issuer trust |
| Enterprise-managed authorization through [identity assertion grants](https://datatracker.ietf.org/doc/draft-ietf-oauth-identity-assertion-authz-grant/) | A policy decision by the enterprise's identity provider on each grant | A portable review for when the reviewer is not in the grant path |

These are the predecessors the drafts build on. Existing specifications provide the ingredients; the drafts specify one combination of them: a review bound to exact CIMD content, admission without registration, presenter binding, and enforcement of the review's lifecycle. The questions below take the comparisons one at a time.

### Isn't this just CIMD with an allowlist?

An allowlist records a local decision at one authorization server. It does not say which version of the document was approved, it does not travel to other servers, and it cannot be withdrawn anywhere but locally. A statement binds the review to the exact bytes reviewed, is accepted wherever its issuer is trusted, and, at servers that implement the lifecycle draft, can be withdrawn before it expires, for example through a status list. CIMD already allows a software statement inside the document (Section 4.3), but a statement there cannot bind the review to the bytes that carry it, since its digest would have to cover itself. These drafts keep the statement outside the document and define what it asserts and how a server enforces it.

### How does it differ from OpenID Federation trust marks?

[OpenID Federation](https://openid.net/specs/openid-federation-1_0.html) resolves an entity's metadata through a trust chain, applying metadata policy along it, and a Trust Mark is a signed statement about an entity; Section 17.5 permits Trust Marks whose accreditation authority is established out of band. A software statement depends on no federation metadata resolution: each authorization server configures the issuers it trusts. And because a statement binds the document's exact bytes, the reviewed document is the metadata. The two can work together, with a federation supplying issuer trust; the [Federation sketch](https://github.com/mcguinness/draft-mcguinness-oauth-cimd-sw-stmt/blob/main/sketches/openid-federation-sketch.md) describes how. Deployments that already operate a federation may find its own mechanisms sufficient.

### How does it relate to Attestation-Based Client Authentication?

[Attestation-Based Client Authentication](https://datatracker.ietf.org/doc/draft-ietf-oauth-attestation-based-client-auth/) attests a running client instance and the key it holds. A software statement attests a reviewed client configuration: the metadata document a reviewer evaluated. They differ in what they speak for, who signs them, and how long they last, and a deployment can use both: one says what is running, the other says whether anyone approved its client configuration. The attested-keys draft combines them, binding a reviewed configuration to an installation's attested key.

### Doesn't the enterprise identity provider already decide which clients are allowed?

When a user is present, an enterprise identity provider can decide per grant whether a user may use a client, for example through an identity assertion grant as MCP's Enterprise-Managed Authorization does. That decision does not cover a client acting with no user present, does not carry a review from one server to the next, and does not notice when the client's metadata changes. A statement answers a different question: who reviewed this client configuration, and against which bytes. The two compose on the same request.

### How does it relate to the software statements used in UK Open Banking and Australia's Consumer Data Right?

Those ecosystems show that a central issuer's decision, consumed by many unrelated authorization servers, works in practice. Their statements carry client metadata directly and are consumed at registration. CIMD software statements carry a digest instead, so the authorization server fetches the metadata itself and can tell whether it still matches what was reviewed.

## Design questions

### Why bind to the exact bytes of the document?

So that what an authorization server applies is exactly what the issuer reviewed. Any change to the document, however small, produces a different digest and is detected. A digest over a canonicalized form, or a review of selected members only, are left as possible extensions.

### Does a statement vouch for the software itself?

No. A statement approves an OAuth client configuration: the redirection URIs, keys, grant types, and scope in the client's metadata document. It does not attest the software's code, dependencies, or behavior, which can change while the document stays the same. Assurance about the software itself comes from the reviewer's process and, where available, attestation of the running instance. The drafts also do not address prompt injection, misuse of tools, or what an admitted client does with the access it is granted.

### Do the drafts decide whose reviews count?

No. They do not make authorization servers agree on review quality, liability, or who may act as a reviewer. Each server decides which issuers it trusts and for which client identifiers, and the drafts let it act on those reviewers' decisions.

### What happens when a client changes its metadata document?

Existing statements stop matching. At request time, the authorization server either rejects the request or treats the client as one it has not reviewed, as its policy decides; it never treats the changed document as reviewed. The client needs a new statement over the new document. Because the issuer reviews the document it fetches, there is always a gap between publishing a change and receiving the new statement, and the drafts say so.

### How is a review withdrawn?

Through the lifecycle draft. The statement draft alone defines no withdrawal: a statement is acceptable until it expires, and its expiry ends no grant already opened. An authorization server that implements the lifecycle draft and learns of a withdrawal keeps a refusal record for the statement. It then stops admitting and registering clients on that statement, a registration the statement governs stops being valid, and a grant that records it cannot be refreshed unless the client supplies a later statement in its place, offered in the refresh request or, at a server that supports pull, pulled by the server. The lifecycle draft also recommends requiring a replacement on refresh once the recorded statement has expired. Separately, once a server accepts a later statement from the same issuer about the same software, earlier ones are superseded there for new grants and registrations, in each use the later statement permits, while grants already open on them continue. Access tokens already issued run to their own expiry either way. The lifecycle draft defines one withdrawal mechanism, a profile of [Token Status List](https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/) that authorization servers resolve on their own schedule, with optional Shared Signals events that tell them to check sooner. Expiry remains the backstop for new admissions and registrations, since no withdrawal mechanism extends a statement past its expiry. For grants already open, expiry ends refresh only where the server requires a current statement.

### What does each draft guarantee over the life of a grant?

The phrase "requires a reviewed client" means different things depending on which drafts a deployment uses. Each draft sets a minimum; a server can be stricter, and registration and attested keys are deliberately stricter than the statement draft.

| Draft | New admission | Refresh or renewal | Tokens already issued | On withdrawal |
| --- | --- | --- | --- | --- |
| Statement | An unexpired statement from a trusted issuer, a matching digest, and presenter binding | The proven key is proved again and, except for a public client, is still in the served document; no statement is evaluated | Run to their own expiry | Not defined; see Lifecycle |
| Registration | Registered metadata comes only from the reviewed document | The registration is valid until its governing statement ceases to be current, at the latest at its effective expiry; after that, authorization, token, pushed authorization, and update requests under it are rejected unless they deliver a replacement, which renews it and re-derives its metadata | Run to their own expiry | At a server that implements the lifecycle draft, the registration stops being valid, as at expiry; a valid replacement restores it |
| Lifecycle | A statement covered by a refusal record, or older than the server's `iat` floor for its use, is rejected | A replacement is needed when the recorded statement is refused, or has expired and either the server requires a current statement (recommended) or a required issuer covers the client; the client offers one or, if the server supports pull, the server pulls one. If a required issuer covers the client and the recorded statement is another issuer's, refresh is rejected | Unaffected | Takes effect when the server next resolves status, which an event can bring forward; not immediate |
| Attested keys | A current attestation of the installation's key, with the statement, at the pushed authorization request endpoint | Every refresh requires a current statement and a fresh attestation of the same key | DPoP-bound, and expire no later than the attestation accepted for the request | Redemption is refused, and refresh unless a replacement is accepted; issued tokens run to their capped expiry |

### How does a statement reach the authorization server?

In one of two ways. The client can present it in a token request or a pushed authorization request. Or the client's metadata document can name a `software_statements_uri` where its statements are published, and the authorization server fetches them itself, so the client sends nothing new. Either way the server validates the statement, compares its digest with the document it fetched, and admits the client without creating a registration.

### Can a stolen or copied statement be misused?

Within limits the drafts state. A confidential client must prove possession of a key its reviewed document carries, so a copy alone admits nothing. A public client with `https` redirection URIs is bound by them, together with PKCE and a DPoP key, so another user's authorization code reaches only the reviewed redirect. A party that controls its own user agent, or authorizes with its own account, can still complete a grant under a public client's statement, which is the native-app impersonation risk RFC 8252 (Section 8.6) describes. At registration a statement is a bearer artifact, so it is usable there only if its issuer permits registration, and an optional audience claim limits which servers accept it.

### What about desktop and native apps that redirect to localhost?

Another application on the same device can listen on a loopback redirect, so no review can be attributed to the application presenting it. RFC 8252 (Section 8.6) describes the same impersonation risk for native apps, and names claimed `https` redirects as one measure that can prove a native client's identity. For such clients a statement is review-only: it counts for nothing in admission. Unless the server rejects the presentation, the request proceeds as one presenting no statement, under the server's policy for clients it has not reviewed, and the server ought not to present the review to users as an assurance. Clients with `https` redirection URIs on a non-loopback host are bound as described above. The attested-keys draft admits a loopback application where an attester the authorization server trusts vouches for the installation's key, which is available today mainly on managed devices.

### Why does a statement carry no client metadata, when RFC 7591 says a statement asserts metadata?

A statement asserts metadata by reference, through the digest, rather than by value. Statement signing keys are published in a dedicated key set, so an RFC 7591 server that does not implement these drafts cannot verify a statement and register a client with metadata taken from the request instead.

### Why reuse the `software_statement` name for runtime presentation?

Because the artifact is the same RFC 7591 software statement, carried to the same authorization server for the same purpose. The statement draft registers `software_statement` as an OAuth parameter for authorization and token requests, and the existing `software_statement` client metadata member is unaffected. A distinct name would make a client carry one artifact under two names, and a server would not recognize at the token endpoint what it accepts at the registration endpoint. Whether the media type keeps its generic name is a separate open question, tracked in [issue #54](https://github.com/mcguinness/draft-mcguinness-oauth-cimd-sw-stmt/issues/54).

### What do the drafts depend on?

The statement draft depends on the OAuth working group drafts for Client ID Metadata Documents and the Identity Assertion Authorization Grant (used only for the `aud_tenant` claim), plus published RFCs including RFC 7591, RFC 8414, RFC 9126, and RFC 9449. The registration draft adds RFC 7592 and RFC 9700. The lifecycle draft also depends on the registration draft, and adds Token Status List, the OpenID Shared Signals Framework, and the Security Event Token RFCs. The attested-keys draft depends on the lifecycle draft and on Attestation-Based Client Authentication, and Deferred Token Response is a dependency of the issuance draft only.

## Deployment

### When is this worth deploying?

Portability matters only if independent authorization servers want to rely on someone else's review. The strongest fit is a marketplace, enterprise reviewer, or ecosystem authority whose decisions several independently operated authorization servers consume. Other deployments may not need it:

* A single operator with its own list of approved clients can use local policy.
* An enterprise identity provider that decides on every grant already answers the question for each request.
* An established federation can carry the review in its own trust and metadata mechanisms.

### Who issues statements?

Any party that reviews client software and that authorization servers are willing to trust: a platform's marketplace or verified-client program, an enterprise security team, or a catalog of client software. An existing authorization server can take the role. A reviewer that runs none signs statements and publishes a statement key set, whose URL trusting authorization servers record in their trust configuration. For the lifecycle draft's Token Status List profile, they record its Status List key set URL the same way. No issuer operates yet.

### What does an authorization server need to implement?

A configured list of trusted issuers, each with its statement key set and the client identifier namespaces it may vouch for; statement validation; retrieval of the client's metadata document and comparison with the statement's digest; and presenter binding. A server that admits clients at request time must accept statements presented in token and pushed authorization requests. Fetching statements from the client's `software_statements_uri` is optional, and a server that does so advertises `software_statement_pull_supported`. A server that consumes statements only at registration implements the registration draft and need not support runtime presentation. Without the registration draft, a server rejects these statements in registration requests. Withdrawal, supersession, and refresh replacement come from the lifecycle draft, whose servers advertise `software_statement_replacement_supported`.

### What does a client need to do?

Host its Client ID Metadata Document as CIMD already requires, declaring `token_endpoint_auth_method`, which the statement draft requires of a reviewed document, and obtain a statement from an issuer. To use pull, it publishes its statements at the URL its document names and replaces them before they expire. A confidential client authenticates with a key its document carries, as CIMD clients using `private_key_jwt` already do.

### How does this apply to MCP?

MCP recommends identifying clients by Client ID Metadata Document and has deprecated dynamic client registration, keeping it only for compatibility, so admitting clients at request time is exactly its shape. The [Reviewed Client Software](https://github.com/mcguinness/draft-mcguinness-oauth-cimd-sw-stmt/blob/main/mcp/reviewed-client-software.mdx) profile applies the statement draft to MCP: authorization servers pull statements, desktop clients with loopback redirects are review-only, access tokens remain Bearer tokens as MCP requires, and the profile composes with Enterprise-Managed Authorization. Client verification has been discussed in MCP before, for example in [SEP-1289](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1289).

## Getting involved

### What would move this forward?

An end-to-end interoperability test: one real reviewer issuing statements, two independently implemented authorization servers consuming them, and a demonstration of admission, metadata replacement, and withdrawal. If you operate a reviewer, a marketplace, or an authorization server and want to take part, please comment on [issue #134](https://github.com/mcguinness/draft-mcguinness-oauth-cimd-sw-stmt/issues/134), which tracks implementation and deployment evidence.

For the working drafts:

* Issuance can wait for independent issuer implementations, since consuming statements interoperates even when reviewers use different issuance workflows.
* Attested keys needs practical evidence that attesters and protected key use deliver the assurance the draft assumes.

### How can I give feedback?

Comments on the submitted drafts are welcome on the IETF OAuth working group mailing list, [oauth@ietf.org](mailto:oauth@ietf.org) ([archive](https://mailarchive.ietf.org/arch/browse/oauth/)). Issues and pull requests in [this repository](https://github.com/mcguinness/draft-mcguinness-oauth-cimd-sw-stmt/issues) are also welcome, especially for the working drafts.
