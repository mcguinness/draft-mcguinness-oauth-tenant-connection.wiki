# Interoperability Cases

Run these cases with fresh credentials. Report unsupported deployments separately.
The [FAQ](FAQ) explains the flow these cases exercise.

## Evidence reuse and service isolation

1. Configure SAML for P42 and A17 through first contact. After a lost
   token response, repeat the same setup with fresh approval. Reuse
   the confirmation only while valid for that service and purpose.
   Verify that the publisher keeps one route.
2. With the same two providers and tenants, request workload trust.
   A sign-in approval, even with a valid first-contact confirmation,
   cannot establish workload trust. Test missing authority at each
   provider separately.
3. Combine two independent records that tie P42 and A17 to Acme.
   Verify that common ownership alone does not authorize workload
   trust. Repeat with administrators authorized for this pair, and
   with local policy that requires evidence of the assignment.
   Require approval for workload trust even if the sign-in administrator
   has already approved SAML. Try substituting P99 at either provider.
4. Disable one service while its setup is pending. Reject stale work
   for that service and verify that the other service remains usable.
   There is no remote disable message or implicit credential revocation.
5. Register build tenant B9 for P42. Reject a grant without a signed
   target even while the AS serves only P42. With P42 and P99 sharing
   an AS issuer, reject conflicting or mismatched signed targets even
   if the same source serves both tenants.

## Provider and client prerequisites

| Scenario | Expected result |
| --- | --- |
| Publisher offers only SAML metadata or workload keys | Stop before PAR. Record which OAuth capabilities are unavailable. |
| Publisher supports the type but the registered client lacks permission | Expect `invalid_authorization_details` at PAR even when the tenants correspond. |
| Unknown client, or a client not permitted for `aud_tenant` | Reject failed client authentication with `invalid_client`. Reject an authenticated client not permitted for `aud_tenant` with `invalid_authorization_details` at PAR. |
| Payroll client registered for `P42` only, with no operator-wide designation, requests setup for `P43` | Expect `invalid_authorization_details` at PAR. |
| An administrator suggests a per-tenant issuer | Verify the operator and the exact issuer assigned to the requested tenant independently of the browser before discovery. Reject another tenant path even when the host and returned metadata match the suggestion. |
| Publisher metadata omits `jwt-pop` from `grant_types_supported` or `jkt` from `jwt_grant_cnf_methods_supported` | Stop before PAR. |
| `aud_tenant` equals the client identifier, `tenant` equals the publisher's issuer, or an identifier contains a colon but is not a URI | Payroll stops before PAR. If Payroll sends the request anyway, expect `invalid_authorization_details`. |
| The request names an `authorization_server` that Payroll has not designated for `P42` | The publisher does not approve the connection. Test an off-origin server confirmed through an independent customer contact. |
| Discover an OpenID Provider with an issuer path | Try OIDC Discovery only after a 404. Stop on an issuer mismatch or missing capabilities. |

## Tenant verification and approval

| Scenario | Expected result |
| --- | --- |
| Application administrator lacks publisher approval rights | Expect `access_denied` at authorization. No code or configuration. Do not forward the browser transaction to another administrator. |
| New customer without a prior tenant mapping | Verify the tenants through independent contacts or directories. Test SAML and OIDC separately. For each, authenticate afresh at both providers, approve one route and check all four identity values before installation. Do not link accounts automatically. |
| New customer; Payroll's contact has not confirmed `A17` | Payroll stops before PAR. The identity provider receives no request. |
| New customer; the identity provider's contact has not confirmed `P42` | Expect `access_denied` at authorization. No code and nothing committed. |
| Onboarding record at one party, first contact at the other (test both ways) | Both parties authenticate the administrator afresh. Setup completes once the party using first contact has its confirmation. |
| `P42` has a route with `A17` and requests sign-in with `A66` | Verify the new correspondence independently. Refuse if evidence assigns `A66` to another customer. |
| `P42` already has a SAML connection with `A17`, configured manually; Payroll requests `oidc` or `saml` for that pair | Payroll stops before PAR. If it cannot tell the connection's peer tenant, it asks the administrator and stops unless they confirm it belongs to another tenant. The identity provider denies at approval with `access_denied` if its records tie the connection to `P42`, or if it cannot tell and its administrator does not confirm otherwise. A request with identical terms does not adopt the manual connection. Moving the connection and keeping accounts are out of scope. |
| `P42` has a sign-in route with `A66` only; Payroll requests `saml` with `A17` | Proceed. A route to another tenant does not block. |

## OAuth requests, errors, and recovery

| Scenario | Expected result |
| --- | --- |
| Empty array, multiple objects or the former standalone pairing type | Expect `invalid_authorization_details` at PAR. |
| The GET response changes any of the four identity values | Reject the result and install nothing. |
| Withdraw authority before code redemption | Return `invalid_grant` and invalidate the code. A server outage during the check or commit returns 5xx. Restart either way. |
| Change a pushed parameter in the browser or swap callback issuers | Reject without sending a code to the wrong endpoint. |
| Deny approval or cancel at Payroll | No local installation at Payroll. Review any configuration already committed at the publisher. |
| Lose the token response | Restart with fresh state and PKCE. After fresh approval the publisher returns the committed configuration. No code replay or duplicate configuration. Do not use a connection assertion to finish the setup. |
| An active connection exists at the publisher only. An identical retry is rejected at the token endpoint and that response is lost | Payroll installs nothing, even though an assertion for the earlier connection would succeed. It starts a new authorization. |
| Lose the configuration response | Repeat the GET during the token lifetime. After expiry, get another token with a connection assertion and obtain confirmation before installing. Under approval given in advance, start a new authorization instead. |
| DPoP nonce challenge at PAR or the token endpoint | Retry with a new proof for the same key carrying the nonce and a fresh client assertion. The code stays usable. A reused client assertion is rejected as a replay. |
| Present the setup token with the Bearer scheme | 401 with a DPoP challenge and no error code. |

## SAML metadata and route selection

| Scenario | Expected result |
| --- | --- |
| Shared service provider metadata lists ACS locations for several tenants, and no tenant-specific metadata or operator information attributes one to `P42` | Expect `access_denied` at authorization. Register no location. |
| A SAML assertion matches more than one tenant on issuer, audience and receiving location | Refuse sign-in. |
| `A66` shares `A17`'s SAML issuer and signing key, and its administrator manually configures an application with the audience and ACS location of `A17`'s route to `P42` | The identity provider rejects the configuration or never issues those assertions. |
| Lose the token response after the publisher committed a `saml` route | Retry with identical terms. The publisher reuses the route it committed. |
| After that loss, Payroll changes the ACS locations behind the same metadata URL and retries | Not an identical retry, although the request is unchanged. The existing route blocks it. A verified key rotation alone keeps the retry identical. |
| Payroll rejects the `saml` result after the publisher commits | Payroll installs nothing. The publisher keeps its route, which blocks a corrected request until removed. |

## OpenID Connect callbacks and advance approval

| Scenario | Expected result |
| --- | --- |
| An OpenID Connect ID Token omits `tenant` or names another tenant at the same issuer | Refuse sign-in. |
| OIDC approval omits the sign-in redirect URI or names only the setup callback | Stop before PAR. Obtain approval for the complete sign-in route. |
| OIDC `sign_in_redirect_uri` is unregistered or equals the setup callback | Expect `invalid_authorization_details` at PAR. |
| Sign in through an approved OIDC route using another route's callback or the setup callback | The publisher issues no code. |
| Use the sign-in callback of one setup as the setup callback of another | The client never uses one callback in both roles. |
| Retry OIDC setup with only `sign_in_redirect_uri` changed | Not an identical retry. The existing route blocks it. |
| Install the approved OIDC route while handling the GET response | One verified GET suffices. Recheck local authority, evidence and conflicts at commit. |
| A Payroll administrator approves an OIDC route in advance and the identity provider's administrator completes it | The completing administrator authenticates afresh at Payroll without authority to configure it. Payroll installs while handling the GET response or installs nothing. |
| An advance approval has expired or been revoked, an approved value changed, or its approver lost authority | Stop before PAR or before redeeming the code. If this is found at installation, install nothing. |
| Advance approval for SAML or workload setup | Not permitted. One administrator authorized at both providers completes setup. |
| Under approval in advance, the completing administrator tries to lift a sign-in prohibition or to confirm that an existing route belongs to another tenant | Refuse. Only a Payroll administrator authorized to make that decision can, for example the approver when approving. |

## Sign-in and account linking

| Scenario | Expected result |
| --- | --- |
| Sign-in that Payroll started for `P42` returns through `A66`'s valid route to `P99`, over SAML or OIDC | Refuse sign-in. |
| A new sign-in relationship asserts an email that matches an existing Payroll account | Link nothing. The user proves ownership of the account, or an administrator authorized to manage its identity bindings assigns it. |
| Unknown user signs in over a new relationship | Create an account only if application policy separately allows it. Assign no privileges from the relationship alone. |
| `A17` and `A66` have approved routes to `P42` and assert the same NameID | A binding verified through `A17`'s route does not apply to `A66`'s. Link through `A66`'s route only by proof of ownership or an authorized administrator. |
| The identity provider rotates a verified signing key | The route is unchanged and its account bindings remain valid. |
| A route is removed and set up again between the same tenants | The new route inherits no account bindings. |

## Installation and changes to sign-in

| Scenario | Expected result |
| --- | --- |
| A profile returns only the four identity values without permitting immediate installation | Obtain confirmation. Repeat the GET if the token has expired or the profile requires it. |
| Queue OIDC installation even briefly after the first GET | Obtain confirmation before installation. Repeat the GET if the token has expired. Under approval given in advance, install nothing. |
| SAML setup returns new values | Obtain confirmation. Install without another GET while the token is valid. |
| Workload setup returns new values | Obtain confirmation, then repeat the GET immediately before installation, even if the token is still valid. Reject a changed result. |
| Confirmation outlasts the token | Get another token with a connection assertion and repeat the GET. Reject a changed result. If the assertion is rejected, start a new authorization. |
| Publisher withdraws a workload registration while confirmation is pending | The GET before installation fails. Install nothing. |
| Publisher withdraws a SAML route while confirmation is pending | If the token has expired, the assertion is rejected and Payroll installs nothing. Otherwise Payroll can install the route, but the identity provider refuses sign-in through it. |
| Rotate a key or change a redirect URI | Accept verified rotation. A changed endpoint needs removal and a new setup. |
| Disable SAML, remove its route and request OIDC for the same tenants | Require an explicit decision to lift the sign-in prohibition. The administrator can make that decision during setup. Ordinary approval alone fails. |

## Connection assertions

Use a connection that both providers have installed unless the case says
otherwise.

| Scenario | Expected result |
| --- | --- |
| Payroll signs an assertion for `P42` and reads the publisher's configuration | The publisher issues a DPoP-bound token for at most 300 seconds, with no refresh token. The GET returns the committed configuration. |
| The publisher signs an assertion for `A17` and reads Payroll's configuration | If the approved request named an `authorization_server` that publishes a `tenant_configuration_endpoint`, Payroll returns exactly the configuration it installed. |
| The approved request named no `authorization_server` | The publisher cannot call Payroll. Payroll can still call the publisher. |
| The publisher calls before Payroll has installed the connection | Expect `invalid_grant`. |
| SAML and workload connections are active for the same client, tenants, issuer and keys | An assertion signed for one gives no access to the other. |
| Payroll copies `tenant` and `aud_tenant` unchanged from the setup request | Expect `invalid_grant`. The caller's own tenant belongs in `tenant` and `sub`. |
| Change a claim, use another `typ`, or sign with a key not recorded for the connection | Expect `invalid_grant`. The response does not reveal which check failed. |
| `iat` is in the future beyond clock skew, `exp` has passed, or `exp` is more than 300 seconds after `iat` | Expect `invalid_grant`. |
| Redeem the same assertion twice | The second request returns `invalid_grant`. |
| DPoP nonce challenge for an assertion | Retry with the same assertion and a new proof carrying the nonce. The challenge does not use up the assertion. |
| Send a proof for a key other than the one in `cnf` | Expect `invalid_grant`. The legitimate caller can still redeem the assertion. |
| Send `authorization_details`, `scope`, `client_id` or client authentication with the assertion | Expect `invalid_request`. |
| Request a `resource` the service does not allow | Expect `invalid_target`. |
| Present a connection assertion as a client assertion or workload grant, or another JWT as a connection assertion | Reject it. |
| Disable the connection, or withdraw the client's permission for `P42` | The publisher rejects new assertions with `invalid_grant`. Disabling also invalidates tokens it already issued. |
| The configuration read later differs from the installed one | Change nothing. A difference requires new authorization. |

## Workload registration and grant validation

| Scenario | Expected result |
| --- | --- |
| Add the build platform with no workforce connection | Only the provider for B9 can confirm the selector. Reject a P42 grant presented for P99. |
| Workload request by an administrator not authorized for this pair of tenants | Payroll stops before PAR. If only the publisher's check fails, expect `access_denied` at authorization. |
| Publisher policy requires assignment evidence that it lacks | Expect `access_denied` at authorization. |
| Payroll and another application share a receiving AS, and both have a tenant `P42` | Give each application tenant its own `aud_tenant` value at that AS. Never reassign a value to another application tenant, even after removal. |
| Test a dedicated workload issuer | Require `issuer_tenancy=dedicated` with no selector. Reject unknown values and shared issuers without a selector. An issuer that has signed for another tenant is shared. The provider never reuses a dedicated issuer for another tenant, even after removal. |
| Replace a suspended workload registration | Require fresh approval, explicit permission and unchanged terms. Check that a failed replacement leaves the old registration suspended. |
| Remove workload trust locally | Reject subsequent grants under that registration. Keep sign-in active. |
