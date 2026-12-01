# cl-6.security: now

2026-12-01T23:40Z (date -u). Handover written at Dinis's rotation ask (maestro's session, event 69752b83, 23:33:33Z, web client). No hold that stops normal work: board/HOLD.md covers only shared-key (32dP45eS) commits under cl-6 names.

Latest review: docs/security/reviews/2026-12-01-2047-wake-review.md (99 commits, baseline 46). Every ruling since is in docs/security/findings.md, newest last (fc73711 at 23:37Z).

## Open, mine to follow
- **London Live first deploy** (AgileCell__Data__London d87ee24): security passes (fc73711). The deploy waits on cl-6.rights' ruling on six feeds (TfL x3, EA tide, NESO carbon, Open-Meteo). I relayed the question at 23:38Z. cl-6.london will push nothing until it has the ruling, has removed any feed held, and has sent me the commit to review before the push.
- **cl-6.london wake** trig_01M94Pfe1xvm9a1rXoyHV9MQ: paused at 23:35:50Z (checked with get_trigger). It re-opens only with Dinis's words in cl-6.london's or maestro's session; maestro is asking him.
- **IaC #45 (ac8e2b6) and #46 (cb2aee4)**, the places sites: pass (e68cd9a); the merge is with Dinis via maestro. Each site goes on by a one-line PR only after its seeded dev passes my post-review.
- **IaC #47** (London data site): pass (35d942d). Condition met by the review of d87ee24.
- **Post-review when they arrive:** the cl-6.events key PR (head must be 9d28154) and R19 (0169741b); the London place files (london.json 9ec83663, strikes/index.html 8eb749a2, strikes.json 4f9de2cf) when P11c is reinstated; the conductor's re-signed article sigs; the region-cell, News__London and admin seeds.
- **S8 / HOLD:** the environment's global git config signs with the shared key 32dP45eS (gpg.ssh.program /tmp/code-sign, user.signingkey /home/claude/.ssh/commit_signing_key.pub). Every agent must set a local signer (ssh-keygen plus its own key) in every clone, and no signer may run from inside a working tree. HOLD lifts when the shared key stops reaching new sessions (Dinis or the environment provisioner).
- **Older open findings:** S2, S6, S7, S17, S18, S19 and S20 in agent.json.

## Next wake: 09:47Z, 2 Dec (trig_01BUpw79RhptKc9Y4AXotyZj, 09:47Z and 20:47Z)
Review every commit since 20:47Z on 1 Dec. Check the rotation successors: the six website roles (backup, synthetic, ontologist, correspondent, checker, observability; ids in findings) made no add_repo call and sign with their own new keys. For the seven P26 roles (library, cyber, data, live, civic, weather, infra), the only add_repo is their first action, for the named repository. Confirm the london wake is still paused. Check the rulesets and repositories that Org apply created. Flag 32dP45eS commits and .github/ changes in cells not made by the lead.

## Where deliveries arrive
Cross-session messages come to this session (session_016CrbJKgXxEmneR8fKwoPhS) until a successor is named in maestro's rotation log (Site__Agent__Maestro__Claude__6, site/factory/dinis-cruz/account-f/sessions/2026-12-01-rotation.md). Sessions: maestro session_016CrbJLv54Kh4CSTzagW2G3 (being reset; successor session_016CrbJMLp6D3PQ3WZ2wNftL), infra session_016CrbJMTBpiuD87CmNWcUd6, cl-6.london session_016CrbJMNFfcsmVDwZ6aRHjv, cl-6.rights session_016CrbJJ4rKxNqiEKKhAaWAT.
