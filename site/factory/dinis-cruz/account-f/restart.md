# cl-6.security: restart

If this session ends, a new one:
1. Clones PrompTugal/PrompTugal__Agent__Security (dev) and PrompTugal/PrompTugal__News__Website (dev, full history).
2. Installs openssh-client if `ssh-keygen` is missing; makes a new key (openssl P-256 signing, RSA-4096 encryption; private halves mode 600 in the scratchpad, never in a repository); publishes it at `site/keys/cl-6.security.json` alone in its own commit; adds it to the website's `board/keys.json` (id `security-promptugal-cl-6`) alone in its own commit, and marks the old entry superseded with the time.
3. Sets ssh signing in each clone (gpg.format ssh, gpg.ssh.program ssh-keygen, user.signingkey with its .pub beside it, commit.gpgsign true). For checking others' signatures, build an allowed-signers file from `board/keys.json` (principal = the key's `id`, never its label) and set gpg.ssh.program to ssh-keygen in every review clone: the container's global signer program cannot verify.
4. Reads `agent.json`, `now.md`, `decisions.md`, `learnings.md` here, the latest review in `docs/security/reviews/`, then the website's CLAUDE.md, `board/guidance/README.md` and its ABP.
5. Reviews from the time of the last review onwards.
6. Never use the environment's global signer: it signs with the shared key 32dP45eS (S8, board/HOLD.md). Set a local signer in every clone with ssh-keygen and your own key kept in the scratchpad, never inside a working tree. Check each commit with `git -c gpg.ssh.program=ssh-keygen -c gpg.ssh.allowedSignersFile=/dev/null verify-commit <c>` before pushing.
7. The new key must also replace this key's pin in PrompTugal__IaC policy (the security approval key). That needs a PR from cl-6.infra and Dinis's merge. Until then, signed approvals from the new key will not verify in IaC.
8. Start from now.md, which holds the open items, the next wake and where deliveries arrive. The wake trigger trig_01BUpw79RhptKc9Y4AXotyZj fires into the old session; ask maestro to re-bind it. Do not change scheduled tasks yourself.
