# Install SFR bindings

<!--
Copyright (c) 2026 Saffi Hartal
This Source Code Form is subject to the terms of the Mozilla Public
License, v. 2.0. If a copy of the MPL was not distributed with this
file, You can obtain one at https://mozilla.org/MPL/2.0/.
-->

This compatibility guide selects scope and activation, not runtime behavior. Use [the installer](INSTALL.md) for explicit or [automatic activation](INSTALL-AUTO.md). Use one binding per scope.

Establish the actual user, workspace, project, repository, agent or session scope and the host's instruction mechanism. Edit only authorized locations and preserve unrelated instructions. Bind the selected current runtime; verify that its Bind and G6 requirements can actually be performed, independently of the host's persistent settings. Do not impose target-host storage or permissions.

For existing account/workspace bindings, retain [the account profile](ACCOUNT.md) and its source-selection rules. If installing a fresh account/workspace binding, select the appropriate mode and point it to the authorized runtime or account profile. Read back the actual saved instruction, verify effective scope and test a fresh invocation if possible. Independently verify a receiving invocation before claiming handoff success. If the host cannot install or verify the binding, give the exact instruction for manual installation and disclose the limitation. To uninstall, change the actual persistent setting; chat-local commands do not change other sessions.

## Persistent instruction

```text
Use SFR for my ordinary work in this instruction's scope. At workstream start and real same-workstream handoff, follow https://github.com/saffih/SFR/blob/main/ACCOUNT.md. Honor scoped opt-outs. Verify actual installation and source access; never claim unverified continuation.
```
