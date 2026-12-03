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
