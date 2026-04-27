# FortiManager 7.6 Administrator Study Guide — Citation Map

Reference document: `FortiManager_7.6_Administrator_Study_Guide-Online.pdf`
Pages 74–308. All page numbers below refer to the PDF page numbers printed on each slide.

---

## Lesson 03 — Device Registration (pages 74–110)

- Provisioning templates overview (system, IPsec, BGP, SD-WAN, CLI, etc.): pages 76–77
- System templates (default template, DNS/Alert Email/Admin Settings widgets): page 78
- Copy/export-import system templates between ADOMs (`execute fmprofile`): page 79
- Wizards overview (Add Device, Install Wizard, Import Configuration, Re-install Policy, Quick Install Device DB): page 83
- Two registration methods (Add Device vs. Request from supported device): page 84
- Add Device wizard — model device, HA cluster, CSV import: page 85
- Add Device — selecting correct ADOM before launching wizard: page 86
- Add Device wizard — OAuth and Legacy Login modes: pages 87–88
- Information discovered (IP, hostname, SN, model, firmware, HA, admin), provisioning template + folder/group assignment at registration: page 89
- Import Now vs. Import Later (policy package + ADOM-shared objects): page 90
- Add Model Device — pre-shared key vs. serial number, zero-touch provisioning: page 91
- Model device — FortiGate-side CLI (`config system central-management` / `set fmg`, `execute central-mgmt register-device`): page 92
- Device Blueprints (groups, pre-run templates, policy package, provisioning templates): page 93
- Method 2: request from supported device (FortiGate-initiated registration via Security Fabric > Fabric Connectors > Central Management): page 94
- Unauthorized devices appear in root ADOM, `set allow_register`, can authorize into a different ADOM: page 95
- Add Multiple Devices via More menu (policy package not auto-imported, must run Import Configuration): page 96
- Viewing authorized devices in Device Manager: page 97
- Chassis management for FortiGate 5000 series: page 98
- Device count: HA cluster = 1, each VDOM = 1: page 99
- Considerations for FortiGate HA clusters — `diagnose dvm device list`, sync status, HA config read-only on FMG except Promote, ha-mgmt-interface caveat: page 100
- FGFM management protocol (TCP 541, fgfmd on FortiGate, fgfmsd on FortiManager, FMG-Access, link-local 169.254.0.0/16): page 104
- Device discovery + add process (Discovery via `get system status`, then Adding step retrieves full config): page 105
- CLI commands sent during discovery and add: page 106
- Basic discovery failure checklist (admin profile, offline mode, IP/credentials/SN/PSK, FGFM access on interface, sniffer): page 107

---

## Lesson 04 — Device-Level Configuration and Installation (pages 111–154)

- Device-level settings via Device & Groups > Managed FortiGate (Network/VPN/System tabs, Feature Visibility): page 114
- Managed device statuses (Synchronized, Auto-update, Modified, Out of Sync, Conflict, Unknown) and recommended actions: page 115
- `diagnose dvm device list` flag meanings (OID, SN, HA, IP, ADOM, IPS, FIRMWARE, dev-db, conf, cond, dm, conn, vdom flags, pkg): page 116
- Installation Preview (device-level only, not ADOM-level): page 117
- `diagnose fgfm session-list` and Refresh Device: page 118
- Device Status and Installation Process — Modified flips to Synchronized after Install Wizard: page 122
- Install Device Settings (only) vs. Install Policy Package & Device Settings: page 123
- Install Wizard — Device Selection and Validation, Install Preview, Download TXT: page 124
- Install Wizard — Installation, View Installation Log: page 125
- Quick Install (Device DB) — no preview, cannot cancel: page 126
- Configuration Revision Creation — when revisions are made (add device, install, retrieve, auto-update, scripts run on remote device): page 130
- Revision History repository (Configuration and Installation widget, Total Revision, Last Installation): page 131
- Viewing config / install log / Revision Diff: pages 132–133
- Retrieve Config — creates new revision and updates Comments to "Retrieve": page 134
- Revert (right-click revision > Revert) — reverts only device-level DB, must install reverted changes, must run Import Configuration to sync policy: page 135
- Automatic Update (default enabled) and CLI to disable (`config system admin settings / set auto-update disable`): page 136
- Resolving device-level configuration issues (retrieve, modify locally, install, revert; Import Configuration after retrieve/auto-update/revert): page 137
- Scripts overview — Run script on: Device Database / Policy Package or ADOM Database / Remote FortiGate Directly (via CLI): page 141
- CLI vs. TCL scripts (TCL uses SSH not FGFM, must enable `show_tcl_script`): page 142
- CLI Templates (Provisioning Templates > CLI), Jinja: page 143
- Configuring scripts — Advanced Device Filters, Format CLI script, Validate: page 144
- Running and scheduling scripts (cannot schedule scripts on Policy Package or ADOM Database): page 145
- Advanced use of CLI scripts — `show`/`get` must run on Remote FortiGate Directly; dynamic mappings must run on Policy Package or ADOM Database: page 146
- Best practices — full FortiOS commands, no `#` at start of line (treated as comment), `config system console / set output standard`: page 147
- Common script execution errors (`command parse error`, `unknown action`, `Device <name> failed-1`): page 149
- Troubleshooting scripts via Configuration and Installation Status / Task Monitor / event logs: page 150
- Device groups (run scripts/installs on multiple devices): page 151

---

## Lesson 05 — Policies and Objects (pages 155–206)

- Policy workflow (ADOM layer with policy packages and shared object DB; Device Manager layer): page 158
- Policy packages (per-device or shared, multiple per ADOM): page 159
- Object configurations (firewall objects, security profiles, users, devices in ADOM DB): page 160
- Feature Visibility (Tools menu under Policy & Objects): page 161
- Installation Targets (per policy package, one active package per device/VDOM): page 162
- Per-Policy installation targets (Install On column): page 163
- Dynamic objects — per-device mappings on address/IP pool/VIP, base value used when no per-device mapping exists: page 164
- Interface Mapping — Per-Device vs. Per-Platform; Per-Device has higher priority: page 165
- Example zone vs. interface (zone with port2/port3 = "Outside"; "Inside" mapped to port4 on a specific FortiGate): page 166
- Used Objects / Where Used (warning before delete if referenced): page 167
- Find Unused Objects / Find Duplicate Objects: page 168
- Policy Check (consistency: duplication, shadowing, overlap, orphaning): page 169
- Meta Fields (System Settings > Advanced > Meta Fields, required vs. optional, comments not configuration): page 170
- ADOM-Level Metadata Variables — invoked with `$` character; available in scripts, templates, firewall address objects, IP pools, VIPs: pages 171–172
- Policy Package Status — Imported / Synchronized / Never Installed / Modified / Out-of-sync / Conflict / Unknown: pages 176–177
- Import Configuration Wizard: page 178
- Import Configuration — Interface Mapping & Policy (Per-Device vs Per-Platform; Import All vs Select Policies; Import all objects vs Import only policy-dependent objects): page 179
- Policy view from FortiManager vs. FortiGate (normalized interface translation on install): page 180
- Import Configuration Summary (DUPLICATE skipped, "update previous object", "new object" markers in import report): page 181
- Install Wizard launch points; status flags Modified after edit: page 182
- Install Wizard — What to Install (Install Policy Package & Device Settings, Create ADOM Revision option, Schedule Install): page 183
- Install Wizard — Validation, install preview, deleting unused objects: page 184
- Re-install Policy (skips wizard, requires first installation already done; not available when status is Never Installed): page 185
- ADOM Revisions (snapshot of policy packages + objects, lock to prevent auto-deletion, increases backup size): page 189
- Considerations before moving devices to a new ADOM (policies/objects don't move, VPN manager config doesn't move, recommended to upgrade ADOM rather than move): page 190
- Recommended upgrade sequence: upgrade FortiGates first, then upgrade ADOM; ADOM version should match FortiGate firmware version (knowledge check): page 191
- Policy Lock (workspace-mode normal or per-adom; lock single policy package): page 194
- Device Lock (right-click > Lock; locking ADOM removes individual locks): page 195
- Per-Policy Lock (lock individual policy within a package; auto-released on timeout/graceful close): page 196
- Workflow Mode — approval pipeline; sessions; ADOM lock to create session; `set workspace-mode workflow`: page 197
- Workflow Mode Process (Admin A locks, edits, submits; Admin B approves): page 198
- Workflow Permissions / Approval Matrix: page 199
- Creating a new workflow session (lock ADOM > Sessions > Session List > Create New Session): page 200
- Submitting workflow sessions (Save then Submit, ADOM returns to unlocked): page 201
- Approving / Rejecting / Repairing / Discarding / Reverting / View Diff: page 202
- Closing sessions with locked ADOMs (`diagnose sys admin-session list` / `kill <id>`): page 203

---

## Lesson 06 — Global Database ADOM and Central Management (pages 207–224)

- Shared global policies and objects across all ADOMs: page 210
- Global Database ADOM contains global objects + header and footer policies: page 211
- Global Database ADOM — Policy Types (Header at top, Footer at bottom of ADOM policy package): page 212
- Example header policy (block Telnet) — only effective after assignment + install: page 213
- Assigning a global policy package to an ADOM — Add ADOMs as targets; Assign options (All Policy Packages / Specify Policy Packages To Assign / Assign USED Objects only / Assign ALL Objects / Automatically Install Policies to ADOM Devices): page 214
- Viewing assigned global policy — global objects start with "g" prefix; never create local objects starting with "g"; only one global policy package per individual ADOM policy package; global header installed at top on FortiGate: page 215
- Fabric View pane (Physical Topology, Logical Topology, Security Rating, Fabric Connectors, External Connectors, Cloud Orchestration; AWS ASG): page 219
- Security Fabric Rating — Security Posture, Fabric Coverage, Optimization scorecards: page 220
- Fabric Topology View: page 221

---

## Lesson 07 — Diagnostics and Troubleshooting (pages 225–268)

- FortiManager behind a NAT device — only FMG can discover, configure FMG NATed IP on FortiGate via `set fmg <FMG_NATed IP>` under `config system central-management`; recommended to set `system admin setting / set mgmt-addr` on FMG so it pushes the NATed IP to FortiGates during discovery: page 228
- FortiGate behind a NAT device — FMG discovers via FortiGate NATed IP, only FortiGate tries to reestablish FGFM if torn down; Refresh Device for one-time connection attempt from FMG: page 229
- Both devices behind NAT — FMG discovers via FortiGate NATed IP; if FMG NATed IP configured on FortiGate, FortiGate will try to reestablish: page 230
- FGFM Keepalive Messages — `fgfm-sock-timeout` and `fgfm_keepalive_itvl` under `config system dm`: page 231
- Keepalive contents — FortiGate sends checksum and IPS version: page 232
- Recovery Logic — set then test, unset after 15 min if FGFM down; `rollback-allow-reboot` for FortiGate to reboot and restore previous config: page 233
- Replace a managed standalone device — verify SN, manually change SN with `execute device replace sn`, redeploy config, optionally reclaim with `execute fgfm reclaim-dev-tunnel`: pages 234–235
- Basic troubleshooting commands (`get system status`, `get system performance`, `execute top`, `execute iotop`, `diagnose debug crashlog read`, `diagnose sniffer packet`, `diagnose fgfm session-list`, `diagnose dvm device list`, `diagnose system print df`, `diagnose debug klog read`): page 239
- System resource usage (`get system performance` for CPU/memory/hard disk/flash disk): page 240
- High CPU/memory troubleshooting via `execute top`: page 241
- High disk usage via `execute iotop`: page 242
- File system (`diagnose system print df -h`; /var, /drive0, /Storage, /tmp, /data): page 243
- Process status — `diagnose dvm proc list` for stuck tasks; `diagnose dvm task repair` / `reset`; `diagnose dvm lock`: page 244
- Debug commands (`diagnose debug application dmapi 255`, `diagnose dvm debug enable all`, `diagnose debug application securityconsole 255`, `diagnose debug application depmanager 255`): page 245
- File system integrity after power failure — `diagnose sys fsck harddisk`, UPS recommended: page 247
- Best practices — graceful shutdown via `execute shutdown`, follow upgrade path, ADOM locking before upgrades, run integrity checks before firmware upgrade, factory reset + restore as last resort: page 248
- Database integrity checks (`diagnose dvm check-integrity`, `diagnose cdb check adom-integrity`, `diagnose cdb check adom-revision`, `diagnose cdb check policy-packages`, `diagnose cdb check update-devinfo`): pages 249–250
- Example database integrity output: page 251
- Provisioning Templates verification (Device Manager > Provisioning Templates / Configuration and Installation widget): page 255
- View FortiGate full configuration (`execute fmpolicy print-device-database <ADOM> <device>`, `execute fmpolicy upload-print-log` for FTP/SFTP/SCP): page 256
- Commands for ADOM databases (`execute fmpolicy print-adom-database`, `print-adom-package`, `print-adom-object`): page 257
- Comparing device DB vs ADOM DB; Policy Package Diff (right-click device): page 258
- Failed Reload — `diagnose test deploymanager reloadconf <devid>`; common with model devices that don't yet have a real config to retrieve, and with corrupt/inconsistent FortiGate configs: page 262
- Import Issues — Failed Import (interface binding failure: same address-object name but different interface; FAIL message in Download Import Report): page 263
- Failed Import — impact (failed objects deleted on subsequent installs) and resolution (remove interface binding, or rename the address object via Remote FortiGate Directly): page 264
- Copy Failed Issues (operation between ADOM DB and device DB; missing/incorrect dependencies, ADOM/FortiGate version mismatch, ADOM upgrade corruption; check View Install Log): page 265

---

## Lesson 08 — Additional Configuration (pages 269–308)

- High Availability — up to 5 devices (1 primary + 4 secondaries), TCP 5199 heartbeat, same model + firmware, geographic redundancy supported, firmware upgrade reboots all members: page 272
- HA Synchronization — what is and is not synchronized (FortiGuard databases, interfaces/routes, HA/SNMP/log settings, FortiAnalyzer features, antivirus/IPS packages, web filter/antispam DB are NOT synced): page 273
- Failover Modes — Manual vs. VRRP (Automatic). VRRP requires VIP, VRRP interface, priority, monitored IP; secondary with highest priority becomes primary automatically. Manual requires admin to promote a secondary; new primary keeps its IP: page 274
- Update on managed FortiGate — primary FMG updates FortiGate's `central-management` with serial numbers of all cluster members; removing a secondary updates FortiGate immediately: page 275
- Local FortiGuard server — download AV/IPS packages, web filter/email filter DB on FMG, redistribute to managed devices: page 279
- Local FortiGuard cache — periodic FDN connection, license status download, FortiGuard package sync, each HA member is independent FortiGuard server, resource intensive: page 280
- FortiGuard terminology (FDS = AV/IPS, FGD = web/email filter, FDN = public network): page 281
- FortiGuard License Status (FortiGuard > Device Licenses): page 282
- Package Management — Service Status (Up to Date / Never Updated / Pending / Problem / Unknown), Push Pending: page 283
- Query Server Management (Receive Status, Query Status): page 284
- Receive Status — package received, latest version, Update History, Change Version: page 285
- Firmware Cache (FortiGuard > Firmware Images, Local Images upload): page 286
- FortiGate firmware update from FortiManager (per device System Information widget, per ADOM Firmware tab, group, scheduled via Firmware Templates): page 287
- Enabling built-in FDS Step 1 — service access settings on interface (FortiGate Updates, Web Filtering); Bind to IP Address; TCP port 443: page 288
- Enabling built-in FDS Step 2 — FortiGuard > Settings, Global Servers vs. Servers Located in US Only, enable AV/IPS, Web Filter, Email Filter services per FortiGate firmware version: page 289
- Antivirus and IPS Service — initial connection to fds1.fortinet.com:443 to download list of secondary FDS servers; `set system-support-fgt`: page 290
- Server Override Mode — Loose (default, fallback to public FDN allowed) vs. Strict (only configured override server): page 291
- Override Server Address — useful when downstream FMG must connect to upstream FMG: page 292
- Push Updates — `Allow Push Update` lets FDN notify FMG of new updates; UDP 9443; if FMG behind NAT, configure NAT VIP for push updates: page 293
- Schedule Updates for AV/IPS (default every 10 minutes): page 294
- Configuring Web Filter and Email Filter via FortiGuard settings — initial connection to guard.fortinet.net:443 for secondary FGD servers: pages 295, 297
- FortiGate/FortiMail Server Override — Strict vs. Loose mode behavior with the override server list: page 296
- Troubleshooting FortiGuard connectivity — `diagnose fmupdate view-serverlist [fds|fgd]` shows only the primary server entry when FMG can't reach FDN: page 298
- FortiGuard connection status — `diagnose fmupdate update-status [fds|fct|fgd]`; UpullStat = Connected/Syncing/Synced/Out-of-sync; UpullServer indicates secondary FortiGuard server used: page 299
- Web Filter and Email Filter processes — fgdlinkd (downloads), fgdupd (merges), fgdsvr (serves FGT/FCT URL lookups): page 300
- Unmanaged FortiGate uses FMG as FDS — `config system central-management / config server-list / set server-type update rating / set server-address <FMG>`; `set include-default-servers`: page 301
- Managed FortiGate to use FMG as FDS — by default uses public FDN; configure via system template's FortiGuard widget (override servers + Fall Back To Public FortiGuard Servers) or by installing a script with `include-default-servers enable`: page 302
- Verifying configuration to troubleshoot FortiGuard issues — `execute ping fds1.fortinet.com`, `get fmupdate publicnetwork`, `get fmupdate service`: page 303
- Verifying FortiGate contract on FMG — `diagnose fmupdate dbcontract`; AVEN-1-99-/NIDS-1-99- = trial/expired (99 in second field): page 304
- FortiGate troubleshooting commands (`get system fortiguard-service status`, `diagnose debug application update -1` + `execute update-now`): page 305

---

## Question → Citation Map

(One line per quiz question — referencing `quiz.html` order. Quoted topics here paraphrase the question stem.)

- Q1 — Workspace mode for concurrent admins in same ADOM → Lesson 05, p. 197 (workflow vs workspace) and p. 194–196 (locks).
- Q2 — VRRP HA transparent failover → Lesson 08, p. 274.
- Q3 — Per-device mapping VDOM scope (mapping listed for `Remote-Firewall [root]`, VDOM1 inherits base) → Lesson 05, p. 164.
- Q4 — Configuration Revision History revert and `diag dvm device list` flag interpretation → Lesson 04, pp. 116, 135.
- Q5 — Workflow mode + ADOM lock for approval-pipeline before installs → Lesson 05, pp. 197–199.
- Q6 — When FMG creates a new revision (install on managed device, auto-update from FortiGate) → Lesson 04, p. 130.
- Q7 — Global policy package automatically assigned to new packages in an ADOM → Lesson 06, p. 214 (Automatically Install Policies to ADOM Devices / "All Policy Packages" assignment).
- Q8 — Local FDS, IPS DB version mismatch causing unrecognized signature → Lesson 08, p. 290 (system-support-fgt) and p. 289 (per-firmware AV/IPS service enablement).
- Q9 — Manage high log volume — use FortiAnalyzer → not in pages 74–308 (FortiAnalyzer integration discussion is outside this range; only mentioned at p. 286 firmware filter). Mark as "not in pages 74–308".
- Q10 — NetFlow CLI script `config sys interface` failing on policy-package DB → run on Device Database → Lesson 04, pp. 141, 146.
- Q11 — Mass provisioning via templates → Lesson 03, pp. 76–77.
- Q12 — ADOM revisions — save state of ADOM policy packages and objects → Lesson 05, p. 189.
- Q13 — Install preview shows `set server-type update rating` and `vpn certificate ca root_CA3` → server-type rating = FMG as rating/update server (Lesson 08, p. 301); CA cert authenticates FGFM tunnel (Lesson 03, p. 104 FGFM context).
- Q14 — Meta Fields invoked with `$` → Lesson 05, pp. 170–171 (meta fields are not variables; variables = ADOM metadata variables, invoked with `$`).
- Q15 — Push updates failing with FortiGate behind NAT → Lesson 07, p. 229 (FortiGate behind NAT, VIP + ports on NAT device).
- Q16 — IPsec VPN script via Remote FortiGate Directly missing `end` after phase1 → Lesson 04, pp. 146–147 (best practices, complete commands; remote-CLI script section).
- Q17 — Move VDOM HR to a different ADOM in normal ADOM mode fails → Lesson 03, p. 99 (each VDOM = 1 device, advanced ADOM mode required to split VDOMs across ADOMs — confirmation also in Lesson 05, p. 190).
- Q18 — FortiManager behind NAT + `set mgmt-addr` pushes only NATed IP → Lesson 07, p. 228.
- Q19 — BGP changes not pushed because BGP provisioning template is assigned → Lesson 03, p. 76 (provisioning templates) and p. 89 (template applied at registration); concept reinforced Lesson 04, p. 122/130.
- Q20 — Avoid slow ADOM 7.4 → 7.6 upgrade by limiting ADOM revisions → Lesson 05, p. 189 (ADOM revisions increase backup size + resource use).
- Q21 — Import wizard normalized-interface mapping (Per-Device vs Per-Platform) → Lesson 05, pp. 165, 179.
- Q22 — `diagnose dvm device list` showing fmgfaz-model with `pkg:[never-installed]` and `reloadconf` failing on a model device → Lesson 07, p. 262; model device concept Lesson 03, p. 91.
- Q23 — Backup-mode ADOM — install via FortiManager script → Lesson 04, p. 141 (script targets); Lesson 03 backup-mode discussion (mentioned as ADOM mode at p. 98 in chassis context — backup mode itself outside this range; mark as "not in pages 74–308" for the backup-mode rule itself, but script-target mechanism is Lesson 04, p. 141).
- Q24 — FortiToken assignment failing because token isn't on the device → not in pages 74–308 (FortiToken/local user content lives outside this range — covered in earlier lessons). Mark as "not in pages 74–308".
- Q25 — `diag dvm device list` flags `dev-db: not modified; conf: in sync; cond: pending; dm: installed; conn: up; template:[modified]; pkg:[imported]` → Lesson 04, p. 116; template behavior Lesson 03, pp. 76–77.
- Q26 — Install error `Dynamic interface "LAN" mapping undefined` → create per-device mapping → Lesson 05, pp. 164–165.
- Q27 — Same dynamic-interface error on FortiGateRugged-70F → same fix → Lesson 05, pp. 164–165.
- Q28 — Reinstall central policy on a device with a different package assigned — use Install Wizard → Lesson 05, pp. 162, 182–184.
- Q29 — Prevent admins from repeating policy-package config mistakes — workflow approval → Lesson 05, pp. 197–202.
- Q30 — Customer admin scoped to My_ADOM cannot edit global header policy → Lesson 06, pp. 211, 215.
- Q31 — Import report DUPLICATE for `firewall address all`, FAIL for REMOTE_SUBNET binding, FAIL for policy 1 → policy package created in ADOM → Lesson 05, p. 181 (import summary creates new package); failure semantics Lesson 07, pp. 263–264.
- Q32 — TCL install log "Attribute ldap-server MUST be set" / "value parse error before student" → atomic per-command; policy ID 2 not installed → Lesson 04, p. 149 (common script execution errors); TCL on p. 142.
- Q33 — Reverting from revision history modifies the device-level database only → Lesson 04, p. 135.
- Q34 — After moving a FortiGate to a new ADOM, missing policies — re-import via Import Configuration → Lesson 05, p. 190.
- Q35 — Policy package status "Never Installed" → Lesson 05, p. 177.
- Q36 — FMG firmware upgrade does not auto-upgrade ADOM versions → Lesson 05, p. 191.
- Q37 — Both FMG and FortiGate behind NAT — FMG discovers via FortiGate NATed IP; FMG retries FGFM tunnel → Lesson 07, p. 230; FortiGate-behind-NAT details Lesson 07, p. 229.
- Q38 — Global policy with header + footer deployed to ADOM2: scope to all/selected packages, install from ADOM layer → Lesson 06, p. 214.
- Q39 — Database integrity statements: fix issues before scripts; wrong upgrade path causes inconsistencies → Lesson 07, pp. 248–250.
- Q40 — ADOM revisions outcomes: save state of policy packages + objects, appear in Install Wizard option to Create ADOM Revision → Lesson 05, pp. 183, 189.
- Q41 — ADOM-level database settings — security profiles → Lesson 05, p. 160 (firewall objects + security profiles in ADOM DB); Routing/SNMP/NSX-T are device-level (Lesson 04, p. 114).
- Q42 — Script Run script on = Device Database, prefix-list change → Config Status = Modified, must use Install Wizard, no revision created at this stage → Lesson 04, pp. 141, 130.
- Q43 — Shared_Package installation targets including ISFW root and Trainer VDOMs → Lesson 05, pp. 162–163.
- Q44 — Reinstall — no install comment on policy ID 1 because there was no actual change → Lesson 04, pp. 132–133 (Revision Diff / install log behavior).
- Q45 — FGFM tunnel allows FortiManager to run CLI scripts without re-auth per session → Lesson 03, p. 104.
- Q46 — Sync Training global package to a new package "Remotes" — assign global package directly to Remotes → Lesson 06, p. 214.
- Q47 — Profile-protocol-options "default" DUPLICATE — FMG leaves its DB value unchanged → Lesson 05, p. 181.
- Q48 — Locked package icon implies workspace (or workflow) mode is enabled, and any unlocked package can be locked → Lesson 05, pp. 194, 196.
- Q49 — CLI scripts failing across mixed FortiOS versions — separate ADOMs per version + version-specific script groups → Lesson 04, p. 144 (Advanced Device Filters) and Lesson 05, p. 191 (ADOM version match recommendation).
- Q50 — Manual HA — secondary FortiManager failed — remove its peer IP from primary's HA config → Lesson 08, pp. 274–275.
- Q51 — FDS server-list with Server Override Mode = Strict, override server 10.0.1.50:8890 → only that server is used → Lesson 08, pp. 291–292.
- Q52 — Object conflicts on default profiles during import — FortiOS version on FortiGate doesn't match ADOM firmware → Lesson 05, pp. 178–181, 191; Lesson 07, p. 265 (mismatch causes copy failures).
- Q53 — `set workspace-mode normal` outcomes: multiple admins lock different ADOMs in parallel; no concurrent read/write to a single ADOM → Lesson 05, pp. 194–196.
- Q54 — Script Run on = Remote FortiGate Directly (via CLI) — FMG auto-retrieves config (creating new revision) → Lesson 04, pp. 141, 146; revision-on-remote-script p. 130.
- Q55 — Adding root FortiGate of a Security Fabric — downstream devices appear unauthorized → Lesson 06, p. 219.
