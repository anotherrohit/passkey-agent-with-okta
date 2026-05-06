# Windows Hello WebAuthn Integration for Passkey Registration

## Windows Hello as FIDO2 Platform Authenticator

Windows Hello acts as a built-in FIDO2 authenticator on Windows 10 (1903+) and Windows 11. It uses the device's TPM (Trusted Platform Module) to generate and store cryptographic keys, accessible via biometric (face, fingerprint) or PIN.

**Key characteristics:**
- **Platform authenticator**: Built into the device (vs. cross-platform like USB security keys)
- **User verification**: Always includes biometric or PIN (satisfies FIDO2 user verification requirement)
- **Device-bound**: Private keys stored in TPM, cannot be exported
- **Windows 11 enhancements**: Passkey manager UI (Settings > Accounts > Passkeys), plugin API for third-party passkey managers

## WebAuthn Registration Flow

### Server-Side: Generate Creation Options

```javascript
// Example creation options for Windows Hello
const creationOptions = {
  challenge: crypto.randomBytes(32), // 32-byte random challenge
  rp: {
    name: "Acme Corp",
    id: "acme.com" // Relying Party ID (domain)
  },
  user: {
    id: Buffer.from(userId), // Unique user identifier
    name: "user@acme.com",
    displayName: "Jane Doe"
  },
  pubKeyCredParams: [
    { alg: -7, type: "public-key" },  // ES256 (ECDSA P-256)
    { alg: -257, type: "public-key" } // RS256 (RSA PKCS#1)
  ],
  authenticatorSelection: {
    authenticatorAttachment: "platform", // Prefer Windows Hello (not USB keys)
    userVerification: "required",        // Force biometric/PIN
    residentKey: "required"              // Discoverable credential (no username needed at login)
  },
  attestation: "direct", // Request attestation (device model verification)
  timeout: 60000 // 60 seconds
};
```

### Client-Side: Invoke WebAuthn API

```javascript
try {
  // Check if platform authenticator available
  const available = await PublicKeyCredential.isUserVerifyingPlatformAuthenticatorAvailable();
  if (!available) {
    throw new Error("Windows Hello not available. Please set up Windows Hello in Settings.");
  }

  // Trigger registration
  const credential = await navigator.credentials.create({
    publicKey: creationOptions
  });

  // credential contains:
  // - id: credential ID (base64url)
  // - rawId: credential ID (ArrayBuffer)
  // - response.attestationObject: CBOR-encoded attestation
  // - response.clientDataJSON: JSON with challenge, origin, type

  // Send to server for validation and storage
  await fetch('/register-passkey', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      credentialId: credential.id,
      attestationObject: arrayBufferToBase64(credential.response.attestationObject),
      clientDataJSON: arrayBufferToBase64(credential.response.clientDataJSON)
    })
  });
} catch (error) {
  // Handle errors: user canceled, timeout, device not supported
  console.error('Passkey registration failed:', error);
}
```

### User Experience on Windows 11

1. User clicks "Register Passkey" button in web app
2. Windows Hello prompt appears:
   - **Face recognition**: Camera activates, user looks at screen
   - **Fingerprint**: Prompt to touch fingerprint reader
   - **PIN**: Prompt to enter Windows Hello PIN
3. User completes verification
4. Windows generates FIDO2 credential in TPM
5. Success message: "Passkey registered for acme.com"
6. Credential visible in Settings > Accounts > Passkeys

## Windows 11 Passkey Storage and Management

**Storage location:**
- Private key: TPM (Trusted Platform Module) or software-based secure storage
- Metadata: Windows Credential Manager
- Accessible via: Settings > Accounts > Passkeys

**User management:**
- View all registered passkeys (grouped by RP ID)
- See last used date, device type
- Delete passkeys (removes from Windows, invalidates for that RP)
- No export option (device-bound by design)

**Advanced options (Settings > Accounts > Passkeys > Advanced options):**
- Enable/disable plugin passkey managers (third-party like 1Password)
- View registered plugin authenticators
- Manage sync settings (if Microsoft account sync enabled)

## Attestation and Device Verification

**Attestation types:**
- **None**: No device verification (privacy-preserving, most common)
- **Indirect**: Anonymized attestation (device model without serial number)
- **Direct**: Full attestation (device model + AAGUID for verification)

**When to enforce attestation:**
- Regulated industries (finance, healthcare) requiring approved device lists
- Enterprise policies mandating TPM-backed credentials
- Compliance requirements (NIST AAL2/AAL3)

**Validation server-side:**
1. Parse attestation object (CBOR format)
2. Extract AAGUID (Authenticator Attestation GUID)—identifies device model
3. Query FIDO Metadata Service (MDS) for AAGUID
4. Verify device is certified, not revoked
5. Check attestation signature with manufacturer's root certificate
6. Accept or reject credential based on policy

## Troubleshooting Windows Hello Registration

**"Windows Hello is not available":**
- Windows Hello not set up: Settings > Accounts > Sign-in options > Set up Windows Hello
- TPM disabled in BIOS/UEFI (enterprise devices may have this restricted)
- Device doesn't have compatible biometric hardware (no camera, no fingerprint reader)
- Windows 10 version too old (need 1903+)

**Registration succeeds but passkey doesn't appear in Settings:**
- Windows 11 21H2 or earlier (passkey UI added in 22H2)
- Credential is non-discoverable (`residentKey: "discouraged"`—won't show in UI)
- Credential registered for different user profile (Windows multi-user)

**"This site is not allowed to use Windows Hello":**
- RP ID mismatch (e.g., registering for `app.acme.com` but RP ID is `acme.com`—must match or be parent domain)
- HTTPS required (WebAuthn doesn't work on http:// except localhost)
- Browser doesn't support WebAuthn (Edge, Chrome, Firefox support; IE does not)

**Attestation validation fails:**
- AAGUID not in FIDO Metadata Service (new device model not yet certified)
- Attestation format unsupported (Windows Hello uses "packed" or "tpm" format)
- Clock skew (attestation timestamp outside allowed window)

## Best Practices

**Registration UX:**
- Check `isUserVerifyingPlatformAuthenticatorAvailable()` before showing "Register Passkey" button
- Show preview: "You'll use your face, fingerprint, or PIN" (set expectations)
- Handle errors gracefully: offer fallback (email magic link) if Windows Hello fails
- Encourage multi-device: "Register on your phone too to avoid lockout"

**Security:**
- Always set `userVerification: "required"` for enterprise apps (ensures biometric/PIN)
- Use `residentKey: "required"` for true passwordless (no username needed at login)
- Enforce attestation for high-security apps (validate TPM-backed credentials)
- Set short timeout (30-60s) to prevent lingering prompts

**Compatibility:**
- Feature-detect WebAuthn: `if ('credentials' in navigator && 'PublicKeyCredential' in window)`
- Provide fallback for unsupported browsers (email OTP, SMS)
- Test on Windows 10 (1903+) and Windows 11 (22H2+ for full passkey UI)
- Consider cross-platform: offer QR code for mobile registration alongside Windows Hello

## Windows 11 Plugin Passkey Manager API

Windows 11 24H2+ supports third-party passkey managers (1Password, Dashlane, etc.) via WebAuthN Plugin APIs.

**Registration flow with plugin:**
1. Third-party app registers as plugin authenticator via `WebAuthNPluginAddAuthenticator`
2. User enables plugin in Settings > Accounts > Passkeys > Advanced options
3. During WebAuthn registration, Windows shows both Windows Hello and plugin options
4. User selects plugin → plugin app handles credential creation
5. Plugin stores passkey (synced to cloud or device-bound per plugin policy)
6. Plugin reports credential metadata to Windows via `WebAuthNPluginAuthenticatorAddCredentials`

**For app developers:**
- No code changes needed—Windows handles plugin selection
- Users see unified prompt: "Save passkey to Windows Hello or [Plugin Name]"
- Credential works identically regardless of storage location

## Testing Checklist

- [ ] `isUserVerifyingPlatformAuthenticatorAvailable()` returns true on Windows 11
- [ ] WebAuthn registration completes with Windows Hello (face/fingerprint/PIN)
- [ ] Credential visible in Settings > Accounts > Passkeys
- [ ] Credential scoped to correct RP ID (check in passkey UI)
- [ ] Attestation validation succeeds (if enforced)
- [ ] Registration fails gracefully on unsupported devices (show fallback)
- [ ] Multi-device registration works (register on laptop, then phone)
- [ ] User can delete passkey from Windows settings (and re-register)
- [ ] RP ID change invalidates old passkeys (test domain migration scenario)
- [ ] Timeout works (user doesn't complete Hello prompt within timeout period)
