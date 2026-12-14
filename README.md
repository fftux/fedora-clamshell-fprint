# Fedora Clamshell Fingerprint Bypass (`authselect`)

An idempotent, profile-agnostic Ansible playbook for Fedora/RHEL laptops that automatically bypasses fingerprint authentication (`pam_fprintd.so`) across `sudo`, desktop lock screens, and Polkit prompts whenever the laptop lid is shut in clamshell mode.

## How It Works
1. Detects the hardware's ACPI lid-state path (`/proc/acpi/button/lid/*/state`).
2. Reads the active `authselect` base profile (`sssd`, `local`, `winbind`, etc.) and preserves all enabled feature flags.
3. Creates a custom `authselect` profile (`custom/clamshell-fprint`) and injects `pam_exec.so` directly above `pam_fprintd.so` in `system-auth` to check whether the lid state is `open`.
4. When the lid is closed, PAM immediately skips `pam_fprintd.so` and falls back to password authentication with zero timeout delay.

## Usage

### Apply
```bash
ansible-playbook --ask-become-pass clamshell-fprint.yml
```

### Rollback
```bash
ansible-playbook --ask-become-pass rollback.yml
```
