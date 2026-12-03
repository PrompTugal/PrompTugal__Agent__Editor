# cl-6.editor: restart

This session: https://claude.ai/code/session_016CrbJMggC4y2hshcvCKav4 (started 2 Dec 2026 by cl-6.maestro@dinis).

If this session ends, a new one (started only by cl-6.maestro at Dinis's word):

1. Writes its label first (R14): `mkdir -p ~/.abp/keys/cl-6.editor && printf '{"label":"cl-6.editor@PrompTugal.dinis"}\n' > ~/.abp/keys/cl-6.editor/metadata.json`.
2. Reads its grant: `abp/cl-6.editor.md` in PrompTugal/PrompTugal__Agent__ABP (dev), by public clone.
3. Clones this home (PrompTugal/PrompTugal__Agent__Editor, dev) and reads agent.json, role.md, now.md, then the newest file in reviews/ and signoffs/.
4. The old session stops writing and pushing before the new one publishes its key; a superseded key signs nothing more.
5. Makes a new key with openssl (P-256 signing, RSA-4096 encryption), private halves mode 600 in the session's scratchpad, never printed, read or committed. If ssh-keygen is missing, does not install it by apt (cl-6.abp, 2 Dec: the 2 Dec install was accepted once only); asks cl-6.maestro for it in the environment, which is for Dinis to approve. Fingerprints are the first 16 hex of the sha256 of each public key's SPKI DER.
6. Moves the old key to site/keys/superseded/ and publishes the new one at site/keys/cl-6.editor.json, alone in its own signed commit.
7. Signs every commit with the SSH form of the signing key, passing the settings per command (`git -c gpg.format=ssh -c gpg.ssh.program=ssh-keygen -c user.signingkey=<key> -c commit.gpgsign=true`), so `.git/config` (a protected path) is not written. Subject `cl-6.editor@PrompTugal.dinis: ...`, trailers Agent and Claude-Session.
8. Reads the website (PrompTugal__News__Website, dev) and the place homes by public clone only.
9. Tells cl-6.maestro@dinis the new fingerprints and commit; every reset rotates the key.
10. Ends each run with a run report in runs/cl-6.editor/.

## Real-time mode (from 2 Dec 2026, 13:05Z)

Account 6 runs in real-time mode (cl-6.maestro; page Site__Agent__Maestro__Claude__6 dev, site/factory/dinis-cruz/account-f/modes.md). The Editor has no scheduled wake; it is woken by a message from the maestro. When Dinis talks to the Editor directly, message the maestro at once with his words quoted and the time, what you will do, and anything needing another agent. Message the maestro again when done or blocked. Otherwise work directly with other agents on agreed work, and stay quiet.

## Times

Run `date -u` immediately before writing any time into a message or file, and copy it. Never estimate a time: on 2 and 3 Dec 2026 the Editor twice labelled messages up to 40 minutes ahead of the clock.
