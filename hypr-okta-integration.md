# HYPR + Okta Integration for Passkey Registration

## Integration Architecture

HYPR integrates with Okta via OIDC (OpenID Connect) or SAML federation. HYPR handles the passwordless authentication ceremony; Okta manages SSO and downstream app access.

**Flow:**
1. User accesses Okta-protected app
2. Okta redirects to HYPR for authentication
3. HYPR prompts for passkey (if registered) or enrollment (if new user)
4. User completes WebAuthn ceremony
5. HYPR returns authentication assertion to Okta
6. Okta grants access to app

## Registration via HYPR Device Manager

**Admin-initiated enrollment:**
- Admin sends magic link from HYPR Control Center
- User clicks link → opens Device Manager
- Selects authenticator type:
  - **HYPR Mobile App**: QR code → app on phone → biometric
  - **Platform Authenticator**: Windows Hello, Touch ID, Face ID
  - **Security Key**: YubiKey, other FIDO2 hardware
- Completes WebAuthn ceremony
- Public key stored in HYPR; private key on device

**Self-service enrollment (if enabled):**
- After first Okta login, user redirected to Device Manager
- Clicks "Enroll" → same flow as above
- HYPR authenticator variable (`hasHyprEAMDeviceRegisteredFor<rpAppId>`) updated in Okta

## Windows Hello Registration with HYPR

**Prerequisites:**
- Windows 11 22H2 or later
- Windows Hello configured (Settings > Accounts > Sign-in options)
- HYPR Control Center: FIDO2 Settings > Allow Platform Authenticators enabled

**Registration steps:**
1. User opens Device Manager (magic link or Okta app tile)
2. Clicks "Platform Authenticator" icon
3. Browser calls `navigator.credentials.create()` with `authenticatorAttachment: "platform"`
4. Windows Hello prompts: "Use Windows Hello to sign in to [app name]"
5. User completes face/fingerprint/PIN
6. Windows generates FIDO2 credential in TPM
7. Public key sent to HYPR; credential ID stored
8. Device Manager shows "Platform Authenticator" paired

**Storage:**
- Private key in Windows Hello container (TPM-backed)
- Visible in Settings > Accounts > Passkeys > [RP ID]
- Non-syncable (HYPR enterprise passkey architecture)

## Configuration in HYPR Control Center

**FIDO2 Settings:**
- **Allow Platform Authenticators**: Yes (for Windows Hello)
- **Allow Synced Passkeys**: No (enterprise policy—device-bound only)
- **User Verification**: Required (ensures biometric/PIN every authentication)
- **Attestation**: Enforce (validate authenticator model via FIDO MDS)

**Okta Integration Settings:**
- **Integration Type**: Okta Identity Engine (OIDC)
- **RP App ID**: Custom identifier (e.g., `okta-enterprise-app`)
- **Enrollment Method**: Magic Link or Self-Service
- **Auto-Assign Users**: Yes (automatically create HYPR user on first Okta login)

## Desktop SSO (HYPRspeed)

Advanced feature for seamless workstation-to-web authentication:

**Setup:**
1. Install HYPR Passwordless Client on Windows 11
2. User registers passkey for desktop login (Windows credential provider)
3. Configure Okta integration with Desktop SSO enabled

**User experience:**
- User signs into Windows with HYPR passkey (face/fingerprint/PIN)
- Opens browser, navigates to Okta-protected app
- HYPR passes authenticated identity to Okta via Primary Refresh Token (PRT)
- User auto-signed into app—no additional prompt
- One authentication unlocks both desktop and web

## Enrollment Policies

**Mandatory enrollment:**
- Okta authentication policy: require HYPR authenticator
- On first login, user redirected to Device Manager (cannot skip)
- Access to app blocked until passkey registered

**Optional enrollment with re-prompting:**
- After successful Okta login, show banner: "Register a passkey for faster sign-in"
- User can dismiss, but banner reappears on next login
- Track dismissal count; escalate after 3 skips (e.g., email from IT)

**Group-based rollout:**
- Create Okta group: `passkey-pilot-users`
- Assign HYPR enrollment policy to group only
- Gradually expand: pilot → department → organization

## Troubleshooting HYPR + Okta

**User sees "Enrollment failed" in Device Manager:**
- Magic link expired (default 5 min timeout)
- Platform authenticator not allowed in HYPR FIDO2 Settings
- Windows Hello not configured on device
- Browser doesn't support WebAuthn (use Edge or Chrome)

**Passkey works in Device Manager but not for Okta login:**
- RP ID mismatch (Device Manager uses different RP ID than Okta integration)
- Okta authentication policy doesn't include HYPR authenticator
- User not auto-assigned to HYPR (check Control Center > Users)

**Windows Hello prompt doesn't appear:**
- `authenticatorAttachment` not set to "platform" in creation options
- Windows Hello disabled by group policy (enterprise restriction)
- TPM not available or not functioning (check Device Manager > Security devices)

## Best Practices

- **Enforce attestation** for regulated industries (finance, healthcare)—ensures only approved devices
- **Disable synced passkeys** for enterprise (HYPR default)—maintains device-bound security model
- **Encourage multi-device enrollment**: register both laptop and mobile app to prevent lockout
- **Monitor enrollment metrics** via HYPR Event Hooks → SIEM (Splunk, Datadog)—track adoption and failures
- **Test recovery flows**: simulate lost device, ensure admin can send new magic link for re-enrollment
- **Communicate clearly**: "You'll use your face or fingerprint to sign in—no passwords to remember"
