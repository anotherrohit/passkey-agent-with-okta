---
name: okta-passkey-registration-workflow
description: >
  Design and implement passkey registration workflows for Okta-protected enterprise applications. Use this skill when building FIDO2/WebAuthn passkey enrollment flows, configuring Okta authenticators, implementing device-bound or synced passkeys, setting up Windows Hello integration, designing registration prompts for enterprise apps, working with HYPR or other passkey providers, configuring relying party IDs, implementing attestation requirements, or building passwordless authentication for Okta SSO environments. Covers registration UX, WebAuthn ceremony implementation, Windows 11 passkey storage, Okta Identity Engine integration, FIDO2 security key enrollment, and enterprise passkey lifecycle management.
---

# Okta Passkey Registration Workflow

## Overview

This skill guides the design and implementation of passkey registration workflows for Okta-protected enterprise applications. It covers the complete registration ceremony from initial prompt through Windows 11 device storage, focusing on enterprise requirements like attestation, device-bound credentials, and integration with Okta Identity Engine or HYPR.

## Core Registration Flow

### 1. Trigger Registration at Application Access

When a user accesses an Okta-protected application URL:

**First-time users without passkeys:**
- After initial authentication (username/password or existing MFA), immediately prompt for passkey enrollment
- Frame as "Upgrade your security" or "Enable faster sign-in"
- Explain: "Register a passkey now to skip passwords next time"

**Returning users:**
- Okta checks for enrolled passkeys via the `hasHyprEAMDeviceRegisteredFor<rpAppId>` authenticator variable (HYPR) or Okta's native passkey enrollment status
- If no passkey enrolled, trigger registration prompt after successful authentication
- Consider a "Register Later" option, but prompt again on next sign-in

**Implementation pattern:**
```javascript
// After Okta authentication succeeds, check passkey enrollment status
if (!user.hasPasskeyEnrolled) {
  // Redirect to passkey registration flow
  window.location.href = '/enroll-passkey';
}
```

### 2. Registration Ceremony (WebAuthn)

**Generate creation options server-side:**
- Request `PublicKeyCredentialCreationOptions` from Okta or HYPR
- Include: challenge (32 bytes random), user info, RP ID (e.g., `okta.com` or custom domain), authenticator selection criteria
- For enterprise: Set `authenticatorSelection.userVerification = "required"` for device-bound passkeys
- For Windows Hello: Set `authenticatorSelection.authenticatorAttachment = "platform"` to prefer built-in authenticators

**Client-side WebAuthn call:**
```javascript
const credential = await navigator.credentials.create({
  publicKey: creationOptions
});
```

**Windows 11 behavior:**
- Browser invokes Windows Hello (face, fingerprint, or PIN)
- User completes biometric or PIN verification
- Windows generates a FIDO2 credential stored in TPM (Trusted Platform Module)
- Private key never leaves the device; public key returned to server

**Send credential to server:**
- POST the `credential` object (includes public key, credential ID, attestation) to Okta or HYPR
- Server validates attestation (if enforced), stores public key, associates with user account

### 3. Windows 11 Passkey Storage

**Device-bound passkeys:**
- Stored in Windows Hello container (backed by TPM)
- Non-syncable: credential bound to this specific device
- Visible in Settings > Accounts > Passkeys
- User can manage (view, delete) passkeys per RP ID

**Synced passkeys (optional):**
- If user opts in, Windows can sync passkeys via Microsoft account
- Enterprise environments typically disable sync for security (use device-bound only)
- HYPR explicitly uses non-syncable architecture for enterprise control

## Okta Integration Patterns

### Okta Identity Engine (OIE)

**Setup:**
1. Enable Passkey (FIDO2 WebAuthn) authenticator in Okta Admin Console
2. Configure authenticator enrollment policy to prompt users
3. Add to app sign-in policy for the target application
4. Set RP ID (root domain or custom domain)

**Enrollment flow:**
- User authenticates to Okta with existing factor
- Okta redirects to Device Manager for passkey enrollment
- User clicks "Enroll" → WebAuthn ceremony → passkey registered
- Next sign-in: Okta prompts for passkey instead of password

**Key settings:**
- `userVerification`: "DISCOURAGED" (default) or "REQUIRED" (enterprise)
- `attachment`: "ANY" (allow both platform and cross-platform) or "PLATFORM" (Windows Hello only)
- Enforce attestation: "Yes" to require verified authenticator models (FIDO Metadata Service)

### HYPR Integration

**Architecture:**
- HYPR acts as passwordless MFA layer in front of Okta
- Non-syncable, device-bound passkeys (enterprise-grade)
- Supports desktop SSO: authenticate once to Windows, auto-sign into Okta apps

**Registration flow:**
1. User receives magic link or QR code (enrollment invite)
2. Opens HYPR Device Manager
3. Selects authenticator type (mobile app, security key, platform authenticator)
4. Completes WebAuthn ceremony
5. HYPR stores public key; private key on user's device

**Windows Hello integration:**
- User selects "Platform Authenticator" in Device Manager
- HYPR triggers WebAuthn with `authenticatorAttachment: "platform"`
- Windows Hello prompts for biometric/PIN
- Passkey stored in Windows Hello, managed by HYPR Control Center

## Registration UX Best Practices

**Timing:**
- Prompt immediately after first successful authentication (strike while context is fresh)
- For high-security apps, make registration mandatory before granting access
- For general apps, allow "Register Later" but re-prompt on next sign-in

**Messaging:**
- "Register a passkey to sign in faster and more securely"
- Show expected flow: "You'll use your face, fingerprint, or PIN"
- For Windows users: "Your passkey will be saved to this device"
- Emphasize no passwords to remember

**Multi-device enrollment:**
- Encourage users to register passkeys on 2+ devices (laptop + phone)
- Prevents lockout if one device is lost
- Provide Device Manager link for adding additional devices later

**Fallback:**
- Always offer recovery method (email OTP, admin reset) for users who lose all devices
- For HYPR: admin sends new magic link to re-enroll

## Enterprise-Specific Considerations

**Attestation enforcement:**
- When enabled, Okta/HYPR verify authenticator model against FIDO Metadata Service
- Ensures only approved devices (e.g., FIPS-compliant YubiKeys, Windows Hello) can register
- Blocks unattested or synced passkeys if policy requires device-bound only
- Set in Okta: Passkey profile > Enforce attestation: Yes

**Relying Party ID (RP ID):**
- Scopes passkeys to a domain (e.g., `company.com`)
- All subdomains share passkeys (e.g., `login.company.com`, `app.company.com`)
- Changing RP ID invalidates all existing passkeys—notify users to re-enroll
- For custom domains: verify ownership via DNS TXT record

**Policy-based enrollment:**
- Okta policies apply per user group
- Create group for passkey-enabled users, assign to enrollment policy
- Gradually roll out: pilot group → department → organization

**Audit and compliance:**
- Track enrollment events via Okta Audit Trail or HYPR Event Hooks
- Monitor: registration success/failure, device types, attestation status
- For regulated industries: enforce attestation + device-bound passkeys only

## Common Patterns

**Pattern: Mandatory registration for new enterprise app**
```javascript
// After Okta authentication
if (!user.hasPasskey && app.requiresPasskey) {
  // Block access until passkey registered
  redirectToEnrollment({ mandatory: true });
} else if (!user.hasPasskey) {
  // Optional: show banner, allow "Register Later"
  showPasskeyPrompt({ dismissible: true });
}
```

**Pattern: Windows Hello-only registration**
```javascript
const creationOptions = {
  publicKey: {
    authenticatorSelection: {
      authenticatorAttachment: "platform", // Windows Hello, Touch ID, etc.
      userVerification: "required",
      residentKey: "required" // Discoverable credential
    },
    // ... other options
  }
};
```

**Pattern: HYPR desktop SSO**
- User signs into Windows 11 with HYPR passkey (via Windows credential provider)
- Browser detects authenticated session
- When accessing Okta app, HYPR auto-authenticates via Primary Refresh Token (PRT)
- User never sees login prompt—seamless SSO

## Troubleshooting

**User sees "This device doesn't support passkeys":**
- Windows 11 version too old (need 22H2+ for full WebAuthn support)
- Windows Hello not set up (guide user to Settings > Accounts > Sign-in options)
- Browser doesn't support WebAuthn (Edge, Chrome, Firefox all support; IE does not)

**Registration succeeds but passkey doesn't work on next sign-in:**
- RP ID mismatch (registration used different domain than authentication)
- Passkey deleted from Windows Hello (user cleared credentials)
- Attestation enforcement added after registration (existing unattested passkeys blocked)

**"Attestation failed" error:**
- Authenticator model not in FIDO Metadata Service
- Policy requires FIPS compliance, user's device doesn't meet it
- Synced passkey attempted when policy requires device-bound only

## Testing Checklist

- [ ] Registration prompt appears after first authentication
- [ ] WebAuthn ceremony completes successfully on Windows 11 (Hello face/fingerprint/PIN)
- [ ] Passkey visible in Windows Settings > Accounts > Passkeys
- [ ] Next sign-in uses passkey (no password prompt)
- [ ] Multiple devices can register separate passkeys for same account
- [ ] Attestation enforcement blocks unattested passkeys (if enabled)
- [ ] RP ID consistent across registration and authentication
- [ ] Fallback recovery method works if passkey lost
- [ ] Audit logs capture registration events
- [ ] User can manage (view, delete) passkeys in Device Manager or Okta account settings

## References

- Okta Passkey (FIDO2 WebAuthn) authenticator docs
- HYPR Okta integration playbook (CIAM deployments)
- W3C WebAuthn specification
- Windows Hello for Business WebAuthn APIs
- FIDO Alliance Metadata Service