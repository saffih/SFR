# SFR observation compatibility

<!--
Copyright (c) 2026 Saffi Hartal
This Source Code Form is subject to the terms of the Mozilla Public
License, v. 2.0. If a copy of the MPL was not distributed with this
file, You can obtain one at https://mozilla.org/MPL/2.0/.
-->

SFR operates through [sfr.md](sfr.md) without an observation companion. This legacy entry point is retained for existing integrations; it provides no diagnostic profile, sampling or tracking instructions. If a host explicitly requests diagnostics and no separately authorized diagnostic source is available, report that limitation without blocking ordinary SFR work. Required verification, ordinary user communication and owner decisions remain governed by the runtime.
