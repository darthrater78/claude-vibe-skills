# Security Pattern Reference — macOS

Loaded alongside `SECURITY_REFERENCE.md` during Gate 3 and audit mode when
project environment detection (`WORKFLOW_REFERENCE.md`, Step 1) matches a
macOS app. Contains macOS-only security patterns. Cross-platform and language-general
patterns are in `SECURITY_REFERENCE.md`.

---

## Rules — flag on sight during any coding session

**macOS-specific:**
- Signing: release builds carry a Developer ID signature with the Hardened
  Runtime (`--options runtime`) and a secure timestamp (`--timestamp`). Sign
  nested code inside-out. Never sign with `--deep`, and never ship an ad-hoc
  (`--sign -`) or unsigned build as a release
- Notarization: every distributed `.app`, `.dmg` or `.pkg` is notarized
  (`xcrun notarytool`) and stapled (`xcrun stapler staple`). A release that
  skips it is a High finding: users only get past Gatekeeper by turning it off
- Gatekeeper and quarantine: never tell users to run
  `xattr -d com.apple.quarantine`, `spctl --master-disable` or
  "right-click → Open anyway" as the install step. Sign and notarize instead
- Entitlements: least privilege, with the App Sandbox on unless the app cannot
  work inside it (say why). Flag `com.apple.security.get-task-allow` in a
  release build, and the Hardened Runtime exceptions
  `cs.disable-library-validation`, `cs.allow-unsigned-executable-memory`,
  `cs.allow-dyld-environment-variables` and `cs.allow-jit`, unless the reason
  is stated in a comment beside it. Flag any `temporary-exception` entitlement
- Secrets: Keychain (Security framework), never `UserDefaults`, a plist or a
  file in `~/Library`. Use `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` and
  the data protection keychain. Never pass a password as an argument to
  `security` (`-w <pw>`, `-p <pw>`) outside an ephemeral CI runner: it shows in
  `ps`
- Privileged helpers: `SMAppService` (macOS 13+), never
  `AuthorizationExecuteWithPrivileges` or a root daemon the app writes itself.
  An XPC service checks the caller's code signature with
  `setCodeSigningRequirement` (or the audit token), never a PID
- launchd: a LaunchAgent (user) over a LaunchDaemon (root) unless root is
  needed. Daemon plists are `root:wheel 0644` in `/Library/LaunchDaemons`,
  `ProgramArguments` are absolute paths to files that are not user-writable,
  and nothing runs from `/tmp`
- Dylib hijacking: no `@rpath` entry or `DYLD_*` variable that resolves to a
  user-writable directory, and keep library validation on
- AppleScript and `osascript`: never build a script by string concatenation
  with outside input. Pass the input as an argument (`on run argv`)
- Privacy (TCC): request only the permissions the feature uses, with an honest
  `NS…UsageDescription`. Never ask users to grant Full Disk Access to make a
  feature work, and never write to `TCC.db`
- Installers: `.pkg` scripts run as root, so no `curl | sh` and no download in
  `postinstall`. Sign the `.pkg` with a Developer ID Installer certificate
- Updates: an update feed is HTTPS and every update is signed (Sparkle:
  `SUPublicEDKey`, EdDSA). An unsigned update channel is remote code execution
- Filesystem: per-user `$TMPDIR` (`FileManager.temporaryDirectory`,
  `mktemp`), not `/tmp/<fixed name>`. App data goes in
  `~/Library/Application Support/<bundle id>` at `0700`. APFS is
  case-insensitive by default, so compare paths and allow/deny lists without
  case
- Custom URL schemes and Apple Events: treat every `myapp://` URL and incoming
  event as untrusted input, and validate it before acting

---

## macOS — signing, notarization, verification

```bash
# bad — ad-hoc, no Hardened Runtime, --deep, never notarized
codesign --force --deep --sign - MyApp.app

# good — sign nested code first, then the bundle; notarize and staple
codesign --force --options runtime --timestamp \
  --entitlements MyApp.entitlements \
  --sign "Developer ID Application: Example Ltd (TEAMID1234)" MyApp.app
ditto -c -k --keepParent MyApp.app MyApp.zip
xcrun notarytool submit MyApp.zip --key "$KEY_P8" --key-id "$KEY_ID" \
  --issuer "$ISSUER_ID" --wait
xcrun stapler staple MyApp.app

# verify before publishing
codesign --verify --strict --verbose=2 MyApp.app
spctl --assess --type execute --verbose MyApp.app   # "accepted, source=Notarized Developer ID"
codesign -d --entitlements - MyApp.app              # no get-task-allow in a release
```

---

## macOS — entitlements

```xml
<!-- bad — sandbox off, library validation off, debuggable, no reason given -->
<key>com.apple.security.app-sandbox</key><false/>
<key>com.apple.security.cs.disable-library-validation</key><true/>
<key>com.apple.security.get-task-allow</key><true/>

<!-- good — sandboxed, only what the feature uses -->
<key>com.apple.security.app-sandbox</key><true/>
<key>com.apple.security.network.client</key><true/>
<key>com.apple.security.files.user-selected.read-only</key><true/>
```

---

## macOS — secrets in the Keychain

```swift
// bad — readable by anything running as the user, and backed up in plain text
UserDefaults.standard.set(apiToken, forKey: "apiToken")

// good
let query: [String: Any] = [
    kSecClass as String: kSecClassGenericPassword,
    kSecAttrService as String: "com.example.myapp",
    kSecAttrAccount as String: "apiToken",
    kSecValueData as String: Data(apiToken.utf8),
    kSecAttrAccessible as String: kSecAttrAccessibleWhenUnlockedThisDeviceOnly,
    kSecUseDataProtectionKeychain as String: true,
]
let status = SecItemAdd(query as CFDictionary, nil)
guard status == errSecSuccess else { throw KeychainError(status) }
```

---

## macOS — XPC caller validation

```swift
// bad — trusts any process that can reach the Mach service
func listener(_ l: NSXPCListener, shouldAcceptNewConnection c: NSXPCConnection) -> Bool {
    c.exportedObject = Helper(); c.resume(); return true
}

// good (macOS 13+) — only the app signed by this team may talk to the helper
func listener(_ l: NSXPCListener, shouldAcceptNewConnection c: NSXPCConnection) -> Bool {
    c.setCodeSigningRequirement(
        #"identifier "com.example.myapp" and anchor apple generic and certificate leaf[subject.OU] = "TEAMID1234""#)
    c.exportedInterface = NSXPCInterface(with: HelperProtocol.self)
    c.exportedObject = Helper(); c.resume(); return true
}
```

---

## macOS — osascript injection

```bash
# bad — a name containing a quote runs arbitrary AppleScript
osascript -e "display notification \"Saved $name\""

# good — the input arrives as data, never as script text
osascript -e 'on run argv' -e 'display notification ("Saved " & item 1 of argv)' \
  -e 'end run' "$name"
```

---

## macOS — LaunchDaemon plist

```xml
<!-- /Library/LaunchDaemons/com.example.myapp.helper.plist, root:wheel 0644 -->
<key>Label</key><string>com.example.myapp.helper</string>
<key>ProgramArguments</key>
<array><string>/Library/PrivilegedHelperTools/com.example.myapp.helper</string></array>
<key>UserName</key><string>_myapp</string>   <!-- drop root when the job allows -->
<!-- bad: ProgramArguments pointing into ~/ or /tmp, or a group/world-writable binary -->
```
