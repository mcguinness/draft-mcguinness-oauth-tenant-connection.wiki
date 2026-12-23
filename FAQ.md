# FAQ

Questions about the Tenant Connection Authorization drafts. The drafts are
normative; if this page and a draft differ, the draft is right. Read
the [editor's copies](https://mcguinness.github.io/draft-mcguinness-oauth-tenant-connection/).

* [What problem do the drafts solve?](#what-problem-do-the-drafts-solve)
* [How does setup work?](#how-does-setup-work)
* [Which services are defined, and when does the application install?](#which-services-are-defined-and-when-does-the-application-install)
* [How do the providers use a connection after setup?](#how-do-the-providers-use-a-connection-after-setup)
* [Why not client credentials or a refresh token?](#why-not-client-credentials-or-a-refresh-token)
* [What is OIDC advance approval?](#what-is-oidc-advance-approval)
* [Can a provider reuse evidence?](#can-a-provider-reuse-evidence)
* [Which redirect URIs can OIDC sign-in use?](#which-redirect-uris-can-oidc-sign-in-use)
* [What happens if a provider changes its metadata?](#what-happens-if-a-provider-changes-its-metadata)
* [Why is SSO in the core and workload trust separate?](#why-is-sso-in-the-core-and-workload-trust-separate)
* [What metadata and client registration does the example use?](#what-metadata-and-client-registration-does-the-example-use)
* [How are the drafts tested?](#how-are-the-drafts-tested)

## What problem do the drafts solve?

Acme wants employees from tenant `A17` at its identity provider to
sign in to Payroll tenant `P42`. Both providers check that the tenants
belong to Acme. Each approves one service. Approval of single sign-on
(SSO) gives Acme's build platform no access to Payroll.

| Draft | What to implement |
| --- | --- |
| [Tenant Connection Authorization](https://github.com/mcguinness/draft-mcguinness-oauth-tenant-connection/blob/main/draft-mcguinness-oauth-tenant-connection.md) | The OAuth exchange and [single sign-on](https://github.com/mcguinness/draft-mcguinness-oauth-tenant-connection/blob/main/draft-mcguinness-oauth-tenant-connection.md#single-sign-on-sso) using SAML 2.0 or OpenID Connect (OIDC) |
| [Workload Issuer Trust](https://github.com/mcguinness/draft-mcguinness-oauth-tenant-connection/blob/main/draft-mcguinness-oauth-tenant-connection-workload.md) | Register a workload issuer and check the source and recipient tenants on each grant |

## How does setup work?

1. Verify the tenants and obtain local approval. Send a pushed
   authorization request (PAR) with one `authorization_details` object
   in an array.
2. Redirect the administrator to the publisher for approval. Redeem
   the authorization code for an access token. The publisher commits
   its configuration at this step.
3. Send an authenticated GET for the configuration. Check `application`,
   `aud_tenant`, `issuer`, and `tenant` against the request and the
   verified providers. Validate any service-specific fields.
4. Obtain the administrator's confirmation if the service needs it,
   then install.

## Which services are defined, and when does the application install?

| Service | Proposed `type` | When the application installs |
| --- | --- | --- |
| SSO using SAML | `urn:ietf:params:oauth:tenant-connection:saml` | After confirmation |
| SSO using OIDC | `urn:ietf:params:oauth:tenant-connection:oidc` | While handling the GET response, or after confirmation |
| Workload trust | `urn:ietf:params:oauth:tenant-connection:workload` | After confirmation and a second GET |

If the access token expires before the application installs, the
application gets another one with a connection assertion and repeats
the GET. Workload setup always repeats the GET after confirmation, so
that the application does not install trust in an issuer the publisher
has just withdrawn.

The proposed URNs await registration in the
[OAuth URI registry](https://www.iana.org/assignments/oauth-parameters/oauth-parameters.xhtml#uri)
under [RFC 6755](https://www.rfc-editor.org/rfc/rfc6755.html#section-2).

## How do the providers use a connection after setup?

Either provider can get a new access token when it needs one, without
an administrator. It signs a short-lived JWT for its own tenant, called
a connection assertion, and redeems it at the other provider's
authorization server with the `jwt-pop` grant type from
[Key-Bound JWT Authorization Grants](https://datatracker.ietf.org/doc/draft-mcguinness-oauth-jwt-grant-pop/).
See [Connection Assertions](https://github.com/mcguinness/draft-mcguinness-oauth-tenant-connection/blob/main/draft-mcguinness-oauth-tenant-connection.md#connection-assertions-access).

* **What it allows:** by default, reading the other provider's
  configuration for that connection. A service definition can list more.
* **What it cannot do:** create, change or restore a connection, or give
  access to another service. Those need an administrator.
* **Which way it works:** the application can always call the publisher.
  The publisher can call the application only if the approved request
  named the application's `authorization_server`. To read the
  application's configuration, that server must also publish a
  `tenant_configuration_endpoint`.
* **When it stops:** disabling the connection at either provider makes
  that provider reject assertions and invalidate the tokens it issued.

In the assertion, `tenant` is the caller's tenant and `aud_tenant` is
the other provider's. When Payroll calls, these are the reverse of the
values in the setup request.

## Why not client credentials or a refresh token?

One client can serve many Payroll tenants. A client credentials request
identifies the client but not the tenant it is acting for. A connection assertion carries the tenant in a signed claim,
and works the same way in both directions.

A refresh token would have to be stored and protected for every
connection. An assertion is signed when needed and expires within 300
seconds.

## What is OIDC advance approval?

Before PAR, Payroll's administrator approves the issuer, client ID,
both tenants, and any `authorization_server`. If Payroll approves in advance, the identity provider's administrator
can sign in at Payroll and complete setup without permission to
configure Payroll. In that case, Payroll installs while handling the
first GET response or installs nothing.

## Can a provider reuse evidence?

It depends on what the evidence shows.

| Evidence | What it shows | Reuse |
| --- | --- | --- |
| Ownership evidence, such as onboarding records or an independent directory that is authoritative for tenant ownership | Which customer owns a tenant | The services and purposes it was verified for, while it is valid |
| Setup check, such as asking a customer contact | That these two tenants correspond, for one setup | The same four identity values, service and purpose only |

Setup that relies on a setup check is called first contact. Workload
trust does not allow it. Workload trust also requires authority for the
specific tenant pair, and local policy can require evidence of the
assignment.

A customer contact cannot be an administrator who approves or completes
the setup. That applies each time the check is used. If Lee confirmed the
tenants for one attempt, the check cannot be reused for a later attempt
in which Lee is the administrator.

A contact check can take longer than the browser waits. The publisher
can then deny the request with `access_denied`, finish the check, and
reuse the result when an administrator starts again.

## Which redirect URIs can OIDC sign-in use?

Any redirect URI in the client's registration. The setup request does
not limit which one sign-in uses, and the registration can change
without a new setup. The same redirect URI can also serve setup, as long as the client
tracks which transaction each response belongs to.

Every registered redirect URI is therefore trusted for every tenant the
client represents. A deployment that needs to separate them can use a
different client for each tenant.

SAML is stricter. The configuration lists the exact `acs_locations`, and
the identity provider sends assertions nowhere else.

## What happens if a provider changes its metadata?

| Change | Result |
| --- | --- |
| Rotates a verified key | The connection continues |
| Moves `jwks_uri` or an OAuth or OpenID Connect endpoint, for the same issuer | The connection continues. A URL outside the provider's origin needs independent verification |
| Changes an issuer, entity identifier, SAML endpoint, tenant assignment or selector | Needs a new authorization |

These rules apply once a connection exists. If an approved value other
than a verified key changes during setup, setup stops.

## Why is SSO in the core and workload trust separate?

[FastFed Core §7.2](https://openid.net/specs/fastfed-core-1_0.html#section-7.2)
provides a design precedent. The [OpenID Foundation closed the FastFed working group in 2025](https://openid.net/wg/fastfed/).
The core includes SSO because the same two providers can verify tenant
correspondence and configure SSO in one exchange. Each SSO method is optional and has its own advertised type.
Migration and account continuity remain out of scope.

The [WIMSE shared-issuer question](https://mailarchive.ietf.org/arch/msg/wimse/BZOqvedlzsc1tWx9kGMT3_TM4nc/)
motivates a separate workload profile. Registering build tenant `B9` for `P42`
cannot authorize the same workload grant for Payroll tenant `P99`.
The workload profile requires a signed `aud_tenant` in every grant,
a stricter rule than [WAG §6.3](https://datatracker.ietf.org/doc/html/draft-carleton-workload-authz-grant-02#section-6.3).

## What metadata and client registration does the example use?

[The protocol overview](https://github.com/mcguinness/draft-mcguinness-oauth-tenant-connection/blob/main/draft-mcguinness-oauth-tenant-connection.md#protocol-overview-overview)
shows the request and configuration for SSO using SAML.
[Appendix A](https://github.com/mcguinness/draft-mcguinness-oauth-tenant-connection/blob/main/draft-mcguinness-oauth-tenant-connection.md#example-of-single-sign-on-setup-using-saml-example)
shows the HTTP requests and responses, including later access with a
connection assertion and a client permission error.
The authorization server metadata in
[authorization-server-metadata.json](https://github.com/mcguinness/draft-mcguinness-oauth-tenant-connection/blob/main/examples/authorization-server-metadata.json)
and the client registration in
[client-registration.json](https://github.com/mcguinness/draft-mcguinness-oauth-tenant-connection/blob/main/examples/client-registration.json)
supply the endpoints and client permissions for that exchange. The
repository tests check both files against the drafts.

The server advertises support in `authorization_details_types_supported`.
The client registration uses a different field, `authorization_details_types`
([RFC 9396 §10](https://www.rfc-editor.org/rfc/rfc9396.html#section-10)).
Here the publisher has registered that client metadata and verified
the client's signing key separately.

The identity provider has independently verified that the client
may represent tenant `P42`. Both providers have verified that `P42`
and `A17` belong to Acme.

This client identifier and the service provider values are specific
to `P42`. A client shared by all of Payroll's tenants needs the
publisher to record each permitted tenant, or a designation by
Payroll's operator obtained independently of the client, such as
through partner onboarding.

## How are the drafts tested?

The repository's offline tests check the drafts' examples and model
the authorization decisions; see
[Checks](https://github.com/mcguinness/draft-mcguinness-oauth-tenant-connection#checks).
Independent implementations still need to exercise the wire flows.
The [interoperability cases](Interoperability-Cases) list the
scenarios to run.
