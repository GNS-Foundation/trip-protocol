# TRIP-OTP: a One-Time-Password Profile of the TRIP Active Verification Protocol

## A Companion Specification to draft-ayerbe-trip-protocol-05

**Authors:** C. Ayerbe Posada (ULISSY s.r.l.)
**Status:** Working Draft (Pre-Draft), version 0.2
**Date:** December 2026
**Companion to:** draft-ayerbe-trip-protocol-05 (TRIP: Trajectory-based Recognition of Identity Proof)

---

## Abstract

This document profiles the TRIP Active Verification Protocol
(draft-ayerbe-trip-protocol-05, Section 12.2) for use as a second
authentication factor, replacing time-based one-time passwords (TOTP,
RFC 6238) in enterprise sign-in and in human-in-the-loop (HITL)
approvals of AI agent actions.

A Relying Party (an identity provider such as Keycloak, or an approval
service such as GRAFOMEM) asks a TRIP Verifier for a fresh
Proof-of-Humanity (PoH) Certificate. The Verifier pushes a Liveness
Challenge to the user's TRIP app; the user sees who is asking and why,
matches a short number, passes a local biometric check, and the app
signs the Liveness Response. The Verifier returns a PoH Certificate
bound to the Relying Party's nonce.

The profile does not change any message of the base protocol. It adds:
(1) a signed **Display Context** from which the nonce is derived, so the
user approves exactly what was shown to them; (2) a **number-matching
code** against push fatigue; (3) an **enrolment** ceremony binding a TRIP
identity to a Relying Party account; (4) a hardware-backed **device key** bound to the identity;
(5) an **HTTPS/JSON transport binding**; and (6) a mapping to OpenID Connect `acr` values.

---

## 1. Conventions and Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in
BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in all
capitals, as shown here.

Terms from draft-ayerbe-trip-protocol-05 (Attester, Verifier, Relying
Party, breadcrumb, chain head, PoH Certificate, VerificationRequest,
LivenessChallenge, LivenessResponse) are used as defined there.

- **TRIP app:** the Attester software on the user's phone (for example
  GCRUMBS).
- **Identity key:** the Attester's Ed25519 key whose public key is the
  TRIP identity (base spec field 0 of the PoH Certificate).
- **Purpose:** why the Relying Party asks: `login`, `stepup`,
  `hitl.approve`, `hitl.stepup` or `enrol`.
- **Display Context:** the information the TRIP app shows the user
  before they approve (Section 3).
- **Match code:** a two-digit number shown by the Relying Party and
  entered by the user in the TRIP app (Section 4).

## 2. Roles and Flow Overview

```
 User's browser          Relying Party            TRIP Verifier            TRIP app
 (or agent queue)        (Keycloak / GRAFOMEM)                             (phone)
      |  1. sign in / action  |                         |                       |
      |---------------------->|                         |                       |
      |                       | 2. POST /v1/otp/requests|                       |
      |                       |   Display Context, key  |                       |
      |                       |------------------------>|                       |
      |                       |   request_id, nonce     | 3. push: request_id   |
      |                       |<------------------------|---------------------->|
      | 4. show match code    |                         | 5. GET request        |
      |<----------------------|                         |<----------------------|
      |                       |                         |   Display Context +   |
      |                       |                         |   LivenessChallenge   |
      |                       |                         |---------------------->|
      |                       |                         |  6. user checks the   |
      |                       |                         |  context, types the   |
      |                       |                         |  code, biometric,     |
      |                       |                         |  signs Response       |
      |                       |                         | 7. POST response      |
      |                       |                         |<----------------------|
      |                       | 8. GET result:          |                       |
      |                       |   PoH Certificate       |                       |
      |                       |<------------------------|                       |
      | 9. session / action   |                         |                       |
      |<----------------------|                         |                       |
```

Steps 2, 3, 7 and 8 carry the base protocol's VerificationRequest,
LivenessChallenge, LivenessResponse and PoH Certificate unchanged
(Section 6 gives their JSON form). The base protocol's 30-second
response deadline applies; a Relying Party MAY ask for up to 120 seconds
to allow for the user reaching their phone.

## 3. Display Context and Nonce Derivation

### 3.1 Display Context

The Relying Party builds a Display Context and sends it to the Verifier
in step 2:

```
display-context = {
  0 => tstr,               ; profile id, "trip-otp/1"
  1 => tstr,               ; purpose: "login" / "stepup" / "hitl.approve"
                           ;          / "hitl.stepup" / "enrol"
  2 => tstr,               ; rp_id (e.g. "https://auth.grafomem.com/realms/rain")
  3 => tstr,               ; rp_display_name (e.g. "RAIN - Acque di Lodi")
  4 => tstr,               ; account hint shown to the user (e.g. username)
  5 => tstr,               ; action text, human readable
                           ; ("Sign in to COREDUIT back office",
                           ;  "Approve refund of EUR 84.20 to customer 1182")
  6 => uint,               ; issued_at (seconds since epoch)
  7 => bstr .size 16,      ; rp_random: 16 bytes from a CSPRNG
  ? 8 => bstr .size 32,    ; context_digest: SHA-256 of the full signed
                           ; context of a HITL request (e.g. GRAFOMEM
                           ; context_bytes); REQUIRED for hitl.* purposes
  ? 9 => tstr,             ; requester network hint (city or country of
                           ; the sign-in request), OPTIONAL
}
```

The Relying Party MUST sign the deterministic CBOR (RFC 8949,
Section 4.2.1) encoding of the Display Context with its own Ed25519 key,
and the Verifier MUST forward both to the TRIP app. The TRIP app MUST
verify the Relying Party signature against the key registered at
enrolment (Section 5) and MUST refuse a request from an unknown Relying
Party.

### 3.2 Nonce Derivation

The 16-byte nonce of the base VerificationRequest is not chosen freely.
It MUST be:

```
nonce = SHA-256( "TRIP-OTP-v1" || 0x1F || dCBOR(display-context) )[0..16]
```

The TRIP app MUST recompute the nonce from the Display Context it
displays, and MUST refuse the LivenessChallenge when the challenge's
nonce differs. Because the Attester signs the nonce in the
LivenessResponse, and the Verifier copies it into field 12 of the PoH
Certificate, the certificate is bound to exactly the context the user
saw (what you see is what you sign).

For `hitl.*` purposes, field 8 binds the certificate to the HITL
request's signed context. A HITL service such as GRAFOMEM MUST check
that field 8 equals SHA-256 of the request's `context_bytes` before
accepting the certificate.

## 4. Match Code (Push-Fatigue Protection)

The Relying Party shows the user a two-digit match code, and the TRIP
app asks the user to type it before it signs:

```
code = uint32_be( SHA-256( "TRIP-OTP-code-v1" || 0x1F || nonce )[0..4] ) mod 100
```

displayed as two decimal digits with a leading zero. The TRIP app
computes the same value from the nonce. On a mismatch, the app MUST NOT
sign and SHOULD tell the user that the request may not be theirs; after
three mismatches the app MUST reject the request, which the Verifier
reports to the Relying Party as `user_rejected`.

For `hitl.*` purposes there is no browser to show a code; the Display
Context (with its action text) takes its place, and the match code is
OPTIONAL.

## 5. Enrolment

Enrolment binds a TRIP identity key to one account at one Relying Party.

1. The signed-in user (first factor plus, where it exists, the current
   second factor such as TOTP) starts enrolment at the Relying Party.
2. The Relying Party shows a QR code holding:
   ```
   enrol-offer = {
     0 => "trip-otp/1",
     1 => tstr,              ; rp_id
     2 => tstr,              ; rp_display_name
     3 => bstr .size 32,     ; rp public key (Ed25519)
     4 => tstr,              ; verifier base URL
     5 => bstr .size 32,     ; verifier public key (Ed25519)
     6 => tstr,              ; account hint
     7 => bstr .size 16,     ; enrol_nonce
     8 => uint,              ; expires_at (RECOMMENDED: 300 s)
   }
   ```
3. The TRIP app stores the Relying Party and Verifier keys, and signs
   with its identity key:
   ```
   enrol-statement = {
     0 => "trip-otp/1",
     1 => tstr,              ; rp_id
     2 => bstr .size 16,     ; enrol_nonce
     3 => bstr .size 32,     ; identity public key
     4 => tstr,              ; device label chosen by the user
     5 => uint,              ; breadcrumb count at enrolment
     6 => device-key-binding, ; see Section 8.3.1
   }
   ```
   and posts it, with the signature, to the Relying Party.
4. The Relying Party verifies the signature and stores the identity
   public key as a credential of the account. It MUST then run one
   Active Verification with purpose `enrol` and accept the enrolment
   only if a PoH Certificate for that key is returned.

**Warm-up.** A new identity has too few breadcrumbs for the Criticality
Engine (base spec Section 7.4.4). Until the PoH Certificate meets the
Relying Party's policy (Section 7), the Relying Party MUST keep the
account's previous second factor and MUST NOT make TRIP the only one.

**Revocation.** The Relying Party MUST let the user and administrators
remove an enrolled identity. A removed identity MUST NOT be accepted,
even with a valid PoH Certificate.

## 6. Transport Binding (HTTPS + JSON)

All calls use HTTPS (TLS 1.3 RECOMMENDED). Binary fields are base64url
without padding. CBOR structures of the base spec are carried as their
deterministic CBOR encoding, base64url-encoded, so signatures are
verified over exactly those bytes.

### 6.1 Relying Party to Verifier

The Relying Party authenticates to the Verifier with OAuth 2.0 client
credentials or mutual TLS.

`POST /v1/otp/requests`

```json
{
  "identity_key": "<base64url, 32 bytes>",
  "display_context": "<base64url dCBOR>",
  "display_context_sig": "<base64url, 64 bytes>",
  "freshness_window": 60,
  "device_key": "<base64url SEC1 P-256 point, optional, Section 8.3.2>"
}
```

Response `201`:

```json
{
  "request_id": "<opaque, 128-bit random>",
  "nonce": "<base64url, 16 bytes>",
  "match_code": "07",
  "expires_at": 1765400000
}
```

The Verifier MUST recompute the nonce (Section 3.2) and MUST refuse the
request (`400 invalid_display_context`) if the Relying Party signature
does not verify.

`GET /v1/otp/requests/{request_id}`

Response `200` with `"status"` one of `pending`, `verified`,
`user_rejected`, `expired`, `failed`; when `verified`, the field
`"poh_certificate"` holds the base64url dCBOR PoH Certificate. Relying
Parties poll with a minimum interval of 1 second, or MAY receive the
result through a callback URL registered out of band.

### 6.2 Verifier to TRIP app

The Verifier sends a push notification (APNs or FCM) that carries only
the `request_id` and the Verifier base URL. Push payloads MUST NOT carry
the Display Context, account names or any personal data.

`GET /v1/otp/requests/{request_id}/challenge`, authenticated by a
request signature of the identity key over
`"trip-otp.fetch.v1:" || request_id || ":" || timestamp`:

```json
{
  "display_context": "<base64url dCBOR>",
  "display_context_sig": "<base64url>",
  "liveness_challenge": "<base64url dCBOR LivenessChallenge>"
}
```

`POST /v1/otp/requests/{request_id}/response`:

```json
{
  "decision": "approve",
  "liveness_response": "<base64url dCBOR LivenessResponse>",
  "device_sig": "<base64url, Section 8.3.2>"
}
```

or `{"decision": "reject"}`. A rejection is not signed, so that a user
can always refuse; a Relying Party MUST treat `user_rejected` as a
failed attempt, never as a reason to retry automatically.

## 7. Relying Party Policy and OpenID Connect Mapping

The Relying Party accepts the second factor when all of these hold:

1. The PoH Certificate verifies under base spec Section 10 (Verifier
   signature, expiry, nonce in field 12, chain head in field 13, the
   calibration reference in field 15).
2. Field 0 is an identity key enrolled for this account (Section 5).
3. Field 12 equals the nonce derived from the Display Context the
   Relying Party issued for this attempt, and the attempt has not been
   used before.
4. Field 7 (criticality confidence) and field 8 (trust score) meet the
   Relying Party's thresholds. Thresholds are deployment policy; they
   MUST NOT exclude users with low mobility (base spec Section 15.5),
   and a Relying Party SHOULD offer such users another factor rather
   than lower the threshold for everyone.

An OpenID Provider that uses this profile SHOULD express the result in
the `acr` claim with these values:

| `acr` value | Meaning |
| --- | --- |
| `urn:trip:otp:1` | First factor plus a TRIP-OTP second factor meeting the provider's thresholds |
| `urn:trip:otp:presence:1` | As above, with a certificate also meeting the provider's higher trust-score threshold for step-up |

Relying Parties request them with `acr_values` (OpenID Connect Core 1.0,
Section 3.1.2.1). Providers MAY map them to numeric levels of assurance
in their own configuration.

## 8. Security Considerations

### 8.1 Phishing and Real-Time Relay

A phishing site that relays the user's password in real time can also
trigger a TRIP-OTP request. The Display Context mitigates this: it names
the Relying Party (field 2, field 3) and MAY carry the requester's
network hint (field 9), and the match code shows on the attacker's page
only if the attacker relays it too. TRIP-OTP is therefore phishing
resistant only to the degree that users read the Display Context; it is
not origin-bound like WebAuthn. Deployments that need phishing
resistance SHOULD combine it with a WebAuthn first factor.

### 8.2 Push Fatigue

The match code (Section 4) and the three-mismatch rejection limit
repeated-prompt attacks. Relying Parties SHOULD rate-limit TRIP-OTP
requests per account (RECOMMENDED: 5 per 10 minutes).

### 8.3 Key Custody and the Device Key

The identity key signs every LivenessResponse. A key that synchronises
to a cloud account (for example iCloud Keychain) can be used from any
device on that account, so on its own it is not a possession factor of
one phone. Platform hardware keystores (Apple Secure Enclave, Android
StrongBox or TEE) do not hold Ed25519 keys.

A TRIP app used for TRIP-OTP therefore MUST create a **device key**:
an ECDSA P-256 key generated in the hardware keystore, not exportable,
and usable only after local user verification (biometric or device
passcode). The identity key is unchanged and keeps its role as the TRIP
identity; the device key proves that the approval came from the one
enrolled phone. Section 8.3.1 defines how it is bound at enrolment and
Section 8.3.2 how it is used.

#### 8.3.1 Binding at Enrolment

Field 6 of the enrol-statement carries:

```
device-key-binding = {
  0 => bstr,              ; device public key, SEC1 uncompressed P-256
                          ; point (65 bytes)
  1 => tstr,              ; attestation format: "apple-appattest",
                          ; "android-key", or "none"
  ? 2 => bstr,            ; platform attestation object, format per 1,
                          ; whose challenge is
                          ; SHA-256("TRIP-OTP-dev-v1" || 0x1F || enrol_nonce)
  3 => bstr .size 64,     ; device signature (ECDSA P-256 with SHA-256,
                          ; raw r||s, 64 bytes) over
                          ; "TRIP-OTP-dev-v1" || 0x1F || enrol_nonce
                          ; || identity public key
}
```

The identity key's signature over the whole enrol-statement binds the
device key to the identity; field 3 proves possession of the device
key. The Relying Party MUST verify both, and SHOULD verify the platform
attestation when present. A Relying Party policy MAY refuse format
`"none"`. The Relying Party stores the device public key with the
enrolled identity.

#### 8.3.2 Use at Approval

When the TRIP app posts a LivenessResponse (Section 6.2) it MUST add:

```json
"device_sig": "<base64url raw r||s ECDSA P-256 signature over
               'TRIP-OTP-dev-v1' || 0x1F || dCBOR(LivenessResponse)>"
```

The Verifier MUST check `device_sig` against the device public key
registered for this identity and Relying Party, and MUST refuse the
response (`failed`) when it does not verify. The Verifier learns the
device public key from the Relying Party at the first request for an
identity (an optional `"device_key"` member of `POST /v1/otp/requests`).

The base-protocol LivenessResponse and PoH Certificate are unchanged;
the device signature is a property of this profile's transport.

### 8.4 Replay

Each request has a fresh `rp_random`, so each nonce is unique; the
Relying Party MUST reject a certificate whose nonce it has already
accepted. The chain head in field 13 and the breadcrumb index checks of
the base protocol prevent replay of old LivenessResponses.

### 8.5 Verifier Trust

The Relying Party trusts the Verifier's statement about the trajectory.
It MUST pin the Verifier public key (received at enrolment and
configured out of band) and SHOULD accept certificates from one
configured Verifier per deployment.

## 9. Privacy Considerations

The Relying Party receives only the PoH Certificate, which by base spec
Section 10 holds no location data. The Verifier holds trajectory state
and MUST apply base spec Section 14. Push payloads carry no personal
data (Section 6.2).

When the users are employees of the deploying organisation, trajectory
collection on their phones can be workplace monitoring under the
applicable labour and data-protection law (in Italy, Article 4 of Law
300/1970 and the GDPR). Deployments in that setting need a documented
legal basis, an agreement or authorisation where the law requires one,
a data-protection impact assessment, and an alternative factor for
staff who decline TRIP. Collection SHOULD be limited to what the
Criticality Engine needs, and the Verifier SHOULD NOT expose any
per-user trajectory data to the employer.

## 10. Relation to Other Work

- **TOTP (RFC 6238):** TRIP-OTP replaces the shared secret with a
  signature by the user's identity key and adds proof of a human
  trajectory; there is no code to type from the phone into the browser.
- **CIBA (OpenID Connect Client-Initiated Backchannel Authentication):**
  the `hitl.*` purposes fit a CIBA authentication channel, where an
  agent backend asks the OpenID Provider to authenticate a human out of
  band. A CIBA binding is future work.
- **WebAuthn / passkeys:** origin-bound and phishing resistant, but
  prove possession of a key, not that a human carries the device.
  The two combine well (Section 8.1).

## 11. Open Issues

1. A CIBA binding for `hitl.*` purposes.
2. Whether the Relying Party's Display Context signature should use a
   COSE_Sign1 structure instead of a bare Ed25519 signature.
3. Registration of the `acr` values and an `application/trip-otp+json`
   media type.

## 12. References

- draft-ayerbe-trip-protocol-05, TRIP: Trajectory-based Recognition of
  Identity Proof.
- RFC 2119, RFC 8174: requirement levels.
- RFC 6238: TOTP.
- RFC 8949: CBOR, Section 4.2.1 deterministic encoding.
- RFC 9334: Remote ATtestation procedureS (RATS) Architecture.
- OpenID Connect Core 1.0 (`acr`, `acr_values`).
- OpenID Connect Client-Initiated Backchannel Authentication Flow,
  Core 1.0.
