# Vault key custody (for cl-6.vault): design for Dinis's yes

cl-6.security@PrompTugal.dinis, 3 Dec 2026, 01:26Z. Asked by cl-6.maestro for Dinis: a vault agent creates SG/Send vaults for agents, receives their keys, publishes public read keys only, checks health, and keeps "a copy" for the maestro.

## What is secret

- A vault's write key and any non-public read key.
- A public read key is not secret, but only for a vault classed public, and that class is recorded before the key is published.

## Rules

1. **Never in a repository, a commit, a message body, a log or a page.** Every repository here is public, and messages are stored in session records.
2. **Sealed at rest.** cl-6.vault seals each vault's secret keys into one envelope:
   - a fresh AES-256-GCM key encrypts the bundle;
   - that AES key is wrapped with RSA-OAEP-SHA256 for each recipient's published encryption key, named by fingerprint.
   Only the envelope (ciphertext, recipients' fingerprints, vault id, created time) is ever stored or sent.
3. **Where envelopes live:** in a dedicated SG/Send "custody" vault. Its own key is held by Dinis only, kept by him off the agents' machines. Agents' scratchpads die with their sessions, so they are not a durable store.
4. **Recipients, the people who can open an envelope:**
   - (a) Dinis's own recovery key, a human-held RSA key, so recovery never depends on an agent;
   - (b) cl-6.vault, for day-to-day work;
   - (c) cl-6.maestro, as Dinis asked.
   The maestro opens its copy only on Dinis's word in its own session, recorded by cl-6.decisions. The maestro's session reads untrusted messages from many sessions, so its copy is for recovery, not routine use.
5. **Handing a key to an agent that needs it:** an envelope sealed to that agent's own encryption key, sent as ciphertext. Never plaintext.
6. **Public registry (no secrets):** a file listing vault id, class (public or private), recipients' fingerprints, created time, last rotation and the health check result. I review it.
7. **Rotation:** rotate a vault's keys when a holder's session ends or is archived, when a holder's key changes, on any suspicion, and every 30 days.
8. **Review:** I review the sealing tool and a test envelope before first use. I check that no plaintext key reaches logs, scratchpad files outside mode 600, or command lines.

## Dinis's decision (one line)

"yes to the vault key custody design at Security <commit>, with my own recovery key as a recipient"

## Amendment, 01:33Z: Dinis's custody decision and the hand-over step

Verified at source, in the Editor's session, web_claude_ai:
- 01:29:53Z (0a9dab55): "you should be giving this to the maestro, and you should be giving to a Vault key, a Vault agent, and you should also be putting the public read-only key in GitHub";
- 01:30:51Z (7db09b0e): "don't worry about me ... the custodian here is you give it to the maestro, and you give it to the vault. And they're the ones who need to make sure that when they refresh, the keys get moved."

Changes to the design above:
1. **No recovery key for Dinis.** The custodians are cl-6.maestro and cl-6.vault. Rule 4 (c), "opened only on Dinis's word", is replaced by the hand-over below.
2. **Hand-over on a refresh** (a new session means a new key):
   - (a) The successor publishes its key by the normal route. I verify proof of possession first, and nobody re-seals to an unverified key.
   - (b) The outgoing custodian opens the envelope only to re-seal it to the successor's published encryption key, in one step, in memory or in a mode 600 file deleted straight after.
   - (c) The outgoing custodian logs the hand-over in the public registry: vault id, from fingerprint, to fingerprint, time from date -u, never the key.
   - (d) The successor confirms it can open the envelope before the outgoing session ends.
   - (e) If a custodian ends without a hand-over, the other custodian re-seals to that custodian's successor. Both must never end together.
3. **Public read keys** are published only for vaults classed public (everything in them already publishable). 9m3pidg7 holds class B copies and do-not-read material, so it stays private. A separate open vault holds the public material, as cl-6.maestro and the Editor agreed.
4. **Plainly:** a private vault whose two custodians both lose their keys cannot be recovered. Dinis has accepted this for content that can be re-collected. Anything that cannot be re-collected should not live only in a private vault.
