# Task: Evaluate opt-in GPG signing from the Ubuntu guest

Status: Backlog — investigation only, no configuration changes approved.

## Findings

- No decision to disable SSH or GPG agent forwarding was found in the 128 commits reachable from the locally available refs at review time. No historical `config.ssh.forward_agent` setting was found. The Docker and Apache forwarding changes concern TCP ports, not agents.
- The current `vagrant/Vagrantfile` does not enable SSH agent forwarding. In the observed VM session `SSH_AUTH_SOCK` was absent. The guest user's `~/.ssh/config` also sets `IdentityAgent none` and `IdentitiesOnly yes`. The former disables use of an SSH agent by the guest SSH client even if a socket is forwarded. This file is not managed by the checked history. The reason for these local settings is unknown.
- GitHub SSH transport already works. OpenPGP commit signing is independent of SSH authentication. A public key and `commit.gpgsign=true` alone cannot sign. The guest has an active systemd-managed GPG agent; do not replace its socket.

## Proposed small experiment

1. Add an optional host-only `make forward-gpg` helper using `vagrant ssh-config` from the active Vagrant environment. No changes to VM provisioning, existing SSH keys, NFS, or the Vagrantfile by default.
2. Discover the host's restricted socket with `gpgconf --list-dirs agent-extra-socket`. Use a separate, guest-local `GNUPGHOME` (0700, not NFS), import only the verified public key and resolve its agent socket via `gpgconf`. Prevent the isolated context from starting a conflicting local agent.
3. Use a foreground SSH Unix socket reverse tunnel (`-N`, `ExitOnForwardFailure=yes`, guest socket → host extra socket). Verify host identity and socket ownership. Fail safely on conflicts; never unlink a live agent socket. Limit cleanup to the helper's own resources.
4. Opt in only the intended guest process or Git signing wrapper. Confirm host pinentry works. Processes able to use this socket may request signatures while connected; do not leave it available to untrusted workloads. Do not copy secret keys or store passphrases.

## Acceptance criteria

- Sign and verify a disposable test commit from the intended guest process, including a process outside the SSH login shell. Do not rewrite or push existing history.
- Closing the tunnel stops host signing; guest GPG, GitHub SSH and other projects remain unchanged. No unsigned fallback.
- Treat SSH agent forwarding as a separate opt-in only if needed. Review guest `IdentityAgent` policy before proposing any change. Never enable both globally as a side effect.
