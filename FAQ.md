# Frequently Asked Questions

Common questions about the CIMD Software Statement drafts: what they are for, how they compare with existing OAuth work, and what deploying them involves. The answers describe the drafts as of October 2026. The drafts themselves are linked from the [README](https://github.com/mcguinness/draft-mcguinness-oauth-software-statement-issuance#readme).

## The basics

### What problem do these drafts solve?

The [OAuth Client ID Metadata Document](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/) (CIMD) lets a client identify itself by a URL that serves its metadata, so an authorization server can accept it without prior registration. What the document says is the client's own claim, and it can change at any time.

An organization that reviews client software has no standard way to record that it reviewed a particular version of that document. An authorization server has no standard way to enforce such a review when the client arrives. These drafts define both, so one review can be honoured by many authorization servers.

### What is a CIMD software statement?

A signed JWT, issued by a party an authorization server trusts, that names a client by its metadata document URL and carries a digest of the exact bytes of the document that was reviewed. It profiles the software statement of [RFC 7591](https://www.rfc-editor.org/rfc/rfc7591). It carries no client metadata of its own: the document remains the metadata, and the statement records the decision about it.

### Which documents are there, and which do I need?

| Document | What it defines | Who needs it |
| --- | --- | --- |
| [CIMD Software Statement](https://mcguinness.github.io/draft-mcguinness-oauth-software-statement-issuance/draft-mcguinness-oauth-cimd-sw-stmt.html) | The statement, its validation, issuer trust, and admitting a client at request time on the strength of a statement | Every implementer. The other documents build on it. |
| [CIMD Software Statement Registration](https://mcguinness.github.io/draft-mcguinness-oauth-software-statement-issuance/draft-mcguinness-oauth-cimd-sw-stmt-registration.html) | Consuming a statement in an RFC 7591 registration, bounding the registration by the statement's expiry, and renewing it | Authorization servers that register clients dynamically |
| [CIMD Software Statement Issuance](https://mcguinness.github.io/draft-mcguinness-oauth-software-statement-issuance/draft-mcguinness-oauth-cimd-sw-stmt-issuance.html) | How a client obtains a statement: token exchange, a redirect flow, and asynchronous review | Issuers that want an interoperable issuance flow |
| [CIMD Software Statement Status](https://mcguinness.github.io/draft-mcguinness-oauth-software-statement-issuance/draft-mcguinness-oauth-cimd-sw-stmt-status.html) | Token Status List as one way to withdraw a statement before it expires, with optional Shared Signals events so that servers check sooner | Deployments that withdraw reviews before they expire |
| [Reviewed Client Software](https://github.com/mcguinness/draft-mcguinness-oauth-software-statement-issuance/blob/main/mcp/reviewed-client-software.mdx) | A profile of the statement draft for Model Context Protocol authorization servers | MCP deployments |

Only the first is required. The others are optional and depend on it, not the other way round.

### What is the status of the drafts?

They are individual Internet-Drafts in preparation and have not yet been submitted to the IETF. The statement and registration drafts are planned for submission; the issuance and status drafts are working drafts for now. The editor's copies are rebuilt from this repository on every change. The MCP profile is written for proposal to MCP's authorization extensions repository. There are no deployments yet.

## How it compares

### Isn't this just CIMD with an allowlist?

An allowlist records a local decision at one authorization server. It does not say which version of the document was approved, it does not travel to other servers, and it cannot be withdrawn anywhere but locally. A statement binds the review to the exact bytes reviewed, is accepted wherever its issuer is trusted, and can be withdrawn before it expires, for example through a status list. CIMD already permits a software statement to accompany a Client ID Metadata Document (Section 4.3), without defining what one asserts or how a server uses it. These drafts define that.

### How does it differ from OpenID Federation trust marks?

[OpenID Federation](https://openid.net/specs/openid-federation-1_0.html) conveys trust through chains that both parties join, and the metadata a consumer applies is derived by policy along the chain. A software statement needs no federation: each authorization server configures the issuers it trusts. And because a statement binds the document's exact bytes, the reviewed document is the metadata. The two can work together, with a federation supplying issuer trust; the [Federation sketch](https://github.com/mcguinness/draft-mcguinness-oauth-software-statement-issuance/blob/main/sketches/openid-federation-sketch.md) describes how. Deployments that already operate a federation may find its own mechanisms sufficient.

### How does it relate to Attestation-Based Client Authentication?

[Attestation-Based Client Authentication](https://datatracker.ietf.org/doc/draft-ietf-oauth-attestation-based-client-auth/) attests a running client instance and the key it holds. A software statement attests client software and the metadata a reviewer evaluated. They differ in what they speak for, who signs them, and how long they last, and a deployment can use both: one says what is running, the other says whether anyone approved it.

### Doesn't the enterprise identity provider already decide which clients are allowed?

When a user is present, an enterprise identity provider can decide per grant whether a user may use a client, for example through an identity assertion grant as MCP's Enterprise-Managed Authorization does. That decision does not cover a client acting with no user present, does not carry a review from one server to the next, and does not notice when the client's metadata changes. A statement answers a different question: who reviewed this software, and against which bytes. The two compose on the same request.

### How does it relate to the software statements used in UK Open Banking and Australia's Consumer Data Right?

Those ecosystems show that a central issuer's decision, consumed by many unrelated authorization servers, works in practice. Their statements carry client metadata directly and are consumed at registration. CIMD software statements carry a digest instead, so the authorization server fetches the metadata itself and can tell whether it still matches what was reviewed.

## Design questions

### Why bind to the exact bytes of the document?

So that what an authorization server applies is exactly what the issuer reviewed. Any change to the document, however small, produces a different digest and is detected. A digest over a canonicalized form, or a review of selected members only, are left as possible extensions.

### What happens when a client changes its metadata document?

Existing statements stop matching. At request time, the authorization server either rejects the request or treats the client as one it has not reviewed, as its policy decides; it never treats the changed document as reviewed. The client needs a new statement over the new document. Because the issuer reviews the document it fetches, there is always a gap between publishing a change and receiving the new statement, and the drafts say so.

### How is a review withdrawn?

The statement draft defines what a withdrawal does, not how it is published, so issuers and authorization servers can use whichever mechanism they support. Once an authorization server learns of a withdrawal, it stops admitting the client on that statement and ends refresh for grants the statement opened, until the mechanism reports otherwise. Expiry is the backstop: a statement lapses at its expiry whether or not any mechanism is in use. The CIMD Software Statement Status draft defines one mechanism: [Token Status List](https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/), which authorization servers resolve, with optional Shared Signals events that tell them to check sooner.

### How does a statement reach the authorization server?

In one of two ways. The client can present it in a token request or a pushed authorization request. Or the client's metadata document can name a `software_statements_uri` where its statements are published, and the authorization server fetches them itself, so the client sends nothing new. Either way the server validates the statement, compares its digest with the document it fetched, and admits the client without creating a registration.

### Can a stolen or copied statement be misused?

Not to impersonate the client. A confidential client must prove possession of a key its reviewed document carries. A public client with `https` redirection URIs is bound by them, together with PKCE and a DPoP key, so an authorization code only reaches the reviewed redirect. A statement can be used at registration only if its issuer says so, and an optional audience claim limits which servers accept it.

### What about desktop and native apps that redirect to localhost?

Another application on the same device can listen on a loopback redirect, so no review can be attributed to the application presenting it. RFC 8252 (Section 8.6) describes the same impersonation risk for native apps, and names claimed `https` redirects as one measure that can prove a native client's identity. For such clients a statement is review-only: the authorization server treats the client as unreviewed and does not present the review to users as an assurance. Clients with `https` redirection URIs on a non-loopback host are bound as described above.

### Why does a statement carry no client metadata, when RFC 7591 says a statement asserts metadata?

A statement asserts metadata by reference, through the digest, rather than by value. Statement signing keys are published in a dedicated key set, so an RFC 7591 server that does not implement these drafts cannot verify a statement and register a client with metadata taken from the request instead.

### What do the drafts depend on?

The statement and registration drafts depend on the OAuth working group drafts for Client ID Metadata Documents and the Identity Assertion Authorization Grant (used only for the `aud_tenant` claim), plus published RFCs including RFC 7591, RFC 8414, RFC 9126, and RFC 9449. Token Status List is a dependency of the status draft only, and Deferred Token Response of the issuance draft only.

## Deployment

### Who issues statements?

Any party that reviews client software and that authorization servers are willing to trust: a platform's marketplace or verified-client program, an enterprise security team, or a catalog of client software. The issuer is an authorization server role, so existing authorization server products can take it on. No issuer operates yet.

### What does an authorization server need to implement?

A configured list of trusted issuers, each with its statement key set and the client identifier namespaces it may vouch for; statement validation; retrieval of the client's metadata document and comparison with the statement's digest; presenter binding; and, optionally, a withdrawal mechanism such as Token Status List, and the registration and pull mechanisms.

### What does a client need to do?

Host its Client ID Metadata Document as CIMD already requires, and obtain a statement from an issuer. To use pull, it publishes its statements at the URL its document names and replaces them before they expire. A confidential client authenticates with a key its document carries, as CIMD clients using `private_key_jwt` already do.

### How does this apply to MCP?

MCP identifies clients by Client ID Metadata Document and has deprecated dynamic client registration, so admitting clients at request time is exactly its shape. The [Reviewed Client Software](https://github.com/mcguinness/draft-mcguinness-oauth-software-statement-issuance/blob/main/mcp/reviewed-client-software.mdx) profile applies the statement draft to MCP: authorization servers pull statements, desktop clients with loopback redirects are review-only, access tokens remain Bearer tokens as MCP requires, and the profile composes with Enterprise-Managed Authorization. Client verification has been discussed in MCP before, for example in [SEP-1289](https://github.com/modelcontextprotocol/modelcontextprotocol/issues/1289).

## Getting involved

### How can I give feedback?

Open an issue or pull request in [this repository](https://github.com/mcguinness/draft-mcguinness-oauth-software-statement-issuance/issues). Once the drafts are submitted, discussion will move to the IETF OAuth working group mailing list.
