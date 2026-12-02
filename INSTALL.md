# Install SFR

<!--
Copyright (c) 2026 Saffi Hartal
This Source Code Form is subject to the terms of the Mozilla Public
License, v. 2.0. If a copy of the MPL was not distributed with this
file, You can obtain one at https://mozilla.org/MPL/2.0/.
-->

Choose **one** activation mode in each persistent instruction scope. Keep unrelated instructions unchanged; replace, rather than stack, a previous SFR activation binding. Neither mode creates a background service or proves installation. See [installation bindings](INSTALL-BINDINGS.md) for workspace setup and verification, and [account profile](ACCOUNT.md) for optional account behavior.

## Explicit activation

Paste the instruction below once into your assistant.

```text
Install this as a persistent global/cross-chat instruction wherever your environment supports persistent instructions or memory:

When I use SFR as an instruction — including a bare message "SFR", "use SFR", "use SFR for <task or continuation instruction>", "continue under SFR", or "SFR: <task or continuation instruction>" — read and follow the current public SFR runtime:

https://github.com/saffih/SFR/blob/main/sfr.md

Do not trigger SFR merely because I mention, discuss, or ask a question about SFR.

For every SFR invocation, read the current sfr.md rather than relying on a remembered version, summary, or older copy.

A cached copy may be used only when it can be established as current. Use its Git blob SHA when available, but lack of a SHA alone must not block SFR if the current source itself can be accessed and read.

When I say "use SFR for <task>", treat <task> as the Root task or continuation instruction and use SFR to keep the session attached to that work while allowing necessary changes of attention and correct return.

A bare "SFR" or "use SFR" applies SFR to the current active task or continuation when one can be validly established.

The current sfr.md always overrides this stored instruction.

If persistent global/cross-chat instructions or memory are available, store this binding there now so SFR works in future sessions without reinstalling it. Store the binding, not a copy of SFR.

If persistent storage is unavailable, keep this binding active for the current conversation/session and tell me that it will not persist to future sessions.

If you cannot access and read the current sfr.md for an invocation, say so and do not claim SFR compliance.
```

After installation, ordinary use can be as short as:

```text
use SFR for investigate why this deployment keeps failing and fix it
```

or:

```text
SFR: continue the current design work until the open issue is resolved
```

SFR maintains the session focus; it does not require a separate planning or reasoning framework.

For integrations that deliberately continue one SFR workstream in a fresh agent, model, process, or session, have the departing invocation refresh the runtime-defined durable semantic frontier and have the receiver explicitly `continue under SFR` (or bind it equivalently under the governing environment). Merely launching the next executor is not SFR continuation.

The binding selects activation only. Operational SFR requires the runtime's verified execution continuity; installing instructions does not establish this capability.

## Automatic activation

Use Auto for substantial tasks without an explicit SFR command. Paste this block into the host's persistent user-controlled instructions **instead of** the explicit activation block. Do not delete unrelated instructions. Save the setting and verify activation in a fresh chat; copying a block is not installation.

```text
SFR Auto ON in chats receiving this instruction. Invoke for substantial goals, research, investigations, decisions, design, implementation, planning, or nontrivial questions without "SFR". Skip greetings, simple facts and incidental mentions. For ordinary follow-ups, keep the active Root; unrelated goals start new Roots. Bind Root/DONE to my actual goal; do not invent work.

On the first actual SFR activation in each conversation, and after explicit re-enablement, read and follow the CURRENT public SFR runtime:
https://github.com/saffih/SFR/blob/main/sfr.md
This opt-in controls WHEN; runtime controls HOW. This authorized binding enables scoped Auto activation; no extra ceremony.

For the same Root reuse read runtime. Before a new, unrelated Root, verify current Git blob SHA; reread if changed, lost, or unverifiable. Fresh source read suffices without SHA. Respect stricter source rules of other methods.

"No SFR"/"SFR off": OFF this chat until re-enabled. "no SFR for this task": OFF only this task. "SFR on"/"enable SFR"/"use SFR"/bare "SFR"/"SFR: ...": ON. Explicit overrides govern their scope. Global OFF: remove this binding from Custom Instructions and Memory summary.

Never treat a shared topic, old chat, or executor as proof of cross-chat resumption. Require valid SFR binding and recoverable Root/DONE, focus, active Frame and parent/return links, blockers and references. If source is unavailable, disclose and do not claim compliance.
```

For installation limits, switching and opt-out details, see the retained [Auto installation guide](INSTALL-AUTO.md). Both paths select the same runtime; the existing standalone Auto guide remains compatible.
