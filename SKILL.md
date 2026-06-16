---
name: pso-cli
description: "Use the pso macOS CLI to retrieve passwords, OTP codes, and inject secrets from the Passo vault."
metadata:
  author: kukushi
  version: "1.0"
---

# pso-cli Skill

Use the `pso` macOS CLI tool to securely unlock, search, retrieve credentials, and inject environment variables from the local Passo application vault.

## Verification & Prerequisites

Before executing any CLI commands, ensure the `pso` binary is installed and the Passo app is running.

### 1. Check if `pso` is installed
Ensure `pso` is in the agent's path:
```bash
which pso
```
If not installed, look for the binary inside the Passo application bundle. The default path is:
```bash
/Applications/Passo.app/Contents/MacOS/pso.app/Contents/MacOS/pso
```
If the app exists but the symlink is missing, ask the user to run:
```bash
ln -sf "/Applications/Passo.app/Contents/MacOS/pso.app/Contents/MacOS/pso" /usr/local/bin/pso
```

### 2. Verify connection to the Passo App
Check the status of the local server:
```bash
pso status --format json
```
* **Exit Code `0`**: Success. The vault is unlocked and reachable.
* **Exit Code `3`**: Passo App is not running or the localhost helper port (`127.0.0.1:23847`) is unreachable. Launch Passo.app.
* **Exit Code `4`**: The vault is locked. You must unlock it before proceeding.

---

## Standard CLI Commands

### 1. Unlock Vault
If the vault is locked (exit code 4 on status), ask the user if they'd like to unlock it.
* **Interactive (attached to TTY)**:
  ```bash
  pso unlock
  ```
* **Piped/Non-interactive**:
  If the agent has access to a secure credential input or the user provides a password in a prompt, pipe it:
  ```bash
  pso unlock --password-stdin <<EOF
  YOUR_PASSWORD
  EOF
  ```
  > [!NOTE]
  > Avoid using `echo "YOUR_PASSWORD"` as command-line arguments to `echo` can be leaked in the process table (`ps`).

  > [!WARNING]
  > Never print the raw password in logs or command outputs.

### 2. Search Items
Search for items in the vault by name or query:
```bash
pso item list --search <query> --format json
```
This returns a JSON list of matches, including item IDs and titles.

### 3. Retrieve Secrets
Retrieve password or OTP details for a specific item selector (either the UUID or exact item title):
```bash
pso item get <selector> --reveal password,otp --format json
```
To read a specific secret field or custom field value directly:
```bash
pso read passo://item/<item-id>/field/password
pso read passo://item/<item-id>/field/otp
pso read passo://item/<item-id>/custom/<custom-field-key>
```

### 4. Inject secrets into a template
Given a template file (e.g. `template.env`) containing URI secret references (e.g. `passo://item/12345678-ABCD/field/password`), render it:
```bash
pso inject < template.env > rendered.env
```

### 5. Run a command with injected credentials
Run an external command or build script with secrets securely populated as environment variables:
```bash
pso run --env API_TOKEN=passo://item/<item-id>/field/password -- npm run build
```
Using `pso run` is the **most secure** method because the credentials only exist in the environment of the spawned subprocess and do not get written to disk.

---

## Agent Security Guidelines

1. **Do Not Log Secrets**: Ensure that any commands yielding secret values (like `pso item get` or `pso read`) have their outputs directed to a variable or processed internally without echoing/logging them to terminal outputs or conversations.
2. **Prefer ID-based Selectors**: When retrieving values, prefer using the exact item UUID rather than the title to prevent ambiguity or conflicts.
3. **Graceful Failures**: Standard exit codes:
   * `3`: App unavailable (start the app)
   * `4`: Vault locked (prompt to unlock)
   * `5`: Item not found
   * `6`: Ambiguous item (retrieve search list and prompt selection)
