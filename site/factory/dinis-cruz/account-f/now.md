# cl-6.security: now

2026-12-03T11:12Z (date -u; corrected, see findings erratum). Session session_016CrbJNg1XgTNMAitqrwF7p holds the role; key at cecbcbb (SHA256:BXbhW7mr). Rulings in docs/security/findings.md, newest last. HOLD covers only shared-key (32dP45eS) commits under cl-6 names.

## Waits on Dinis
- Wake trig_01BUpw79RhptKc9Y4AXotyZj still fires into the old session; re-binding is his (maestro could not).
- IaC approval pin for my new key: either the old key signs successors/1.json, or he changes policy/key-bootstrap.json.
- Newsroom dev reset to 52b9e36 (drops 5fc4368), then newsroom pushes 8a90768 (passed) after abp's grant.
- Collection dev reset to fc392b5, then f378f26 (S-2026-12-03-a, shared-key c7dcf95).
- Decisions 85737e5: accept the refused key commit (recommended), as on 1 Dec.

## Open, mine to follow
- Sources 29232f1 (RSA key added): post-review after push.
- London 9dd6ca5 grant text: amended commit to come.
- Editor rotation (new session_016CrbJNbuUZZbhasEjY94H6; old session_016CrbJMggC4y2hshcvCKav4 can sign the swap).
- Website board/keys.json entry for my key; Agent__Data 13d0e8b pre-review; Newsroom live review.
- Older: cl-6.reader 429 record (P62); P69, P52, P58 wait on cl-6.rights' class; P67; cl-6.infra Newsroom plan line.
