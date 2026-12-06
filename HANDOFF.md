# LAKAZ thread handoff

Updated 6 December 2026 (Mauritius time). This records the November hackathon conversation and targeted repository checks made today. Verify the checked-out revision and deployment before continuing implementation.

## Start here

Read AGENTS.md and this file, then inspect the files relevant to the next request. The repository is https://github.com/flamingdemon1/lakaz. Main at verification was `9502b81922ce6065fe36ce95402d90ccdbf0276f`, merging PR #46 with the demo video. This handoff is being proposed through a documentation branch.

Check branch, status and local edits before switching or pulling. Preserve teammates' edits, particularly mobile/app.json and each firmware folder's local secrets.h. Use a separate worktree for isolated work when appropriate. Public repository access can supply these documents even when a new thread has no local clone. Being in the same ChatGPT project alone does not ensure access to a checked-out repository.

docs/handoff.md is the older device/app interface contract. It still requests 10-second heartbeats. The current main firmware explicitly sends real events without a continuous heartbeat. README also has older pending-test labels and sample-feature descriptions. Use current code and fresh runtime evidence to resolve these differences.

## Team and intended use

Team Commitment Issues built LAKAZ for the Life Powered by Tech hackathon at Middlesex University Mauritius, 13–14 November 2026.

- Shihad and Inshiraah own backend/database work.
- Kavish owns ESP32 hardware and firmware.
- Zuhayr and Fahim own frontend and design.
- Shihad recorded the demo voice-over.
- In the recording, Zuhayr operates the carer app and Kavish wears the band.

The first use case is a family caring for an older relative who may wander or struggle to use a phone. Children were discussed as a potential future use case. Pitch only observed prototype behaviour and distinguish planned capabilities.

Fixed stack is Expo, React Native and TypeScript, Supabase/PostgreSQL and Edge Functions, ESP32/Arduino C++. Ask Shihad before stack changes or dependencies. Current package.json declares Expo 58, React Native 0.88.1 and React 19.3.0. Consult the lockfile for installed versions.

## Working flow and backend

The wearable listens to a home Bluetooth beacon and sends authenticated events to Supabase. The carer app displays the incident, saves acknowledgement and supports marking the wearer safe. Help alerts are under /help-alert. Signup is /signup in the web app.

Device contract is POST /functions/v1/device-event over HTTPS, JSON with event_id (fresh UUID) and kind, using Authorization Bearer with the raw per-device token. Reuse event_id on retries. Backend accepts help_requested, heartbeat, left_home and back_home. Current firmware sends SOS, departure and return. Heartbeat support in the endpoint does not establish continuous online monitoring.

Relevant entities and functions include devices, carer_links, alerts, profiles, acknowledge_alert, resolve_alert, claim_device and claim_device_for_person. Read current migrations for exact signatures. Alerts have acknowledgement identity/time, open/acknowledged/resolved state and resolution fields. The first acknowledgement and resolution are preserved on retries. RLS restricts band alerts to linked carers. Pairing uses a claim code/alias. Device token hashes and claim codes must remain inaccessible through app column grants.

Migration history discussed in this chat includes:
- 20261114010000_create_carer_profiles.sql
- 20261114013000_ack_by_band_label_claim.sql
- 20261114020000_alert_status_resolve.sql
- 20261114021000_wearer_heartbeat.sql
- 20261114030000_home_away_events.sql
- 20261114040000_assign_band_to_person.sql

Historical requests reported shared-project migrations/deployment, but this turn did not inspect Supabase migration history. Check applied state before running SQL. Keep applied migrations immutable and add a follow-up migration for changes.

The one-band judge flow assigns wearer details using a short code and starts a fresh visible history. It closes older open incidents and changes devices.assigned_at. Old alert rows remain stored, with the alerts read policy filtering pre-assignment history. Existing links are not automatically revoked by assignment. The demo code was intentionally short and reusable; production pairing needs expiry and access management.

Email/password signup, verification and recovery use Supabase Auth and SMTP. The sender was changed during setup toward a dedicated LAKAZ Gmail account; current saved SMTP configuration was not inspected today. Gmail SMTP uses an app password for the sender. People creating LAKAZ accounts do not create Gmail app passwords. The verification UI was corrected during the session because the received code had eight digits. Account profile and security features were integrated historically; verify their current behaviour before claiming a new test passed.

## Firmware and connectivity

Use firmware/band/band.ino for the wearable and firmware/anchor/anchor.ino for the separate beacon. Keep the boards and serial ports distinct. Copy each secrets.example.h to local secrets.h and fill values privately.

At the verified main revision:
- Double-click requests SOS; a single click stops the buzzer.
- Beacon name is LAKAZ-ANCHOR.
- Home threshold is -70 dBm for roughly 3 seconds.
- Away threshold is below -80 dBm for roughly 8 seconds.
- Departure detection starts after the beacon has been heard.
- Wi-Fi retries every 10 seconds and the RAM event queue has five slots.
- The firmware skips TLS certificate verification with setInsecure(), a prototype limitation.
- Lost beacon power can resemble departure after initial detection.
- Queued events can arrive late and a reboot loses the RAM queue.

For the demo, use the travelling phone's hotspot as WIFI_SSID/WIFI_PASS and carry the phone beside the band. Earlier pasted code defined a second network without ever using it. The older sketch posted legacy type/device_id events to the laptop /api/events endpoint and used a demo-key. That path did not populate the live Supabase alerts.

HELP_URL points to the project's device-event function, DEVICE_TOKEN is the raw band credential, and LAPTOP_URL can be empty. The old local mock server is optional. Serial at 115200 should show WiFi connected, followed by an HTTP 200 for accepted events. A 401 needs device authentication investigation. A 200 plus no visible alert needs account linkage and data-query investigation. The anchor only requires suitable power for Bluetooth advertising.

A diagnostic branch test/band-sos-baseline was created at commit 68d63e2ebc637c934600ca9c50cd435976fa9cd8. That version sends SOS to Supabase, with home/away still going to the optional laptop feed. This chat never verified a physical flash or successful runtime test of that branch.

## Location, privacy and roadmap

Band GPS is absent in this prototype. The demo uses GPS from a phone carried alongside it and labels it PHONE GPS (stand-in). simulator/phone-gps.js receives phone positions and serves them to the app through an HTTPS ngrok tunnel.

Start the GPS service from simulator with PHONE_KEY supplied locally. Start the agreed ngrok domain separately only when needed. Coordinate with the teammate hosting it because the same endpoint was shared. A local EXPO_PUBLIC_API_URL pointing to an old LAN address can override the intended GPS service. Current secrets, keys and tunnel availability must be verified privately.

The GPS reader in the current service checks for a signed-in Supabase user. It needs stronger per-band/per-session authorisation for real deployments. Do not imply that alert-table RLS automatically secures this separate GPS service.

Implemented integration includes alert acknowledgement/receipt, resolution, band labels/linking, wearer details, home/away and facility lookup. Continuous heartbeat-based online status, background push, automatic timed escalation and community responders require careful distinction from the live event flow. The escalation ladder is a labelled sample. Call shortcuts require a human to initiate the call. Battery, skin/removal detection, heart rate, voice AI and standalone cellular/GPS hardware are future ideas.

The facility lookup uses 169 records across nine districts from Open Data Mauritius. The app supports English, French and Mauritian Kreol. The source CSV does not establish current opening hours or treatment availability.

## APK issue still unresolved

User reported having no working APK, but provided no exact phone install/startup/login error. Uploaded artifact was application-b7b729f5-2619-4598-ae00-eeeaaf1664da.apk. It was approximately 103 MiB, package com.lakaz.app, version 1.0.0/code 1, min SDK 24, target 36, with four ABIs. Session checks verified ZIP integrity and APK v2 cryptographic signature/content digest. Hermes JS and expected Supabase URL were bundled. These checks do not prove successful installation, launch or sign-in.

An emulator was attempted in the cloud using software CPU emulation. ADB eventually saw a device but Android's package service did not become available within the time box. The APK was never successfully installed or launched here. Do not report that the app itself crashed from that attempt. Prior scratch emulator downloads and artifacts may have been pruned.

mobile/eas.json defines preview internal distribution with Android buildType apk. Reuse an existing EAS project and signing credentials when verified available. Current mobile/app.json includes package com.lakaz.app but no EAS project ID was present in the file inspected today; earlier local EAS setup may have changed a developer's local config.

Historical Expo build link is https://expo.dev/accounts/flamingdemon/projects/lakaz/builds/9682dd1f-b908-40c1-a59c-89ac6121f256 . It is an earlier build, and equivalence to the uploaded artifact is unverified. The laptop error spawn adb ENOENT happened after downloading an earlier successful cloud build while trying to start an emulator.

Best next step is get the exact symptom from the Android tester. Distinguish install refusal, crash/splash hang and sign-in/backend failure. Use actual installation output or crash logs before changing code or rebuilding. Preserve existing app data when investigating signing conflicts.

## Demo, submission and communication

Verified main contains docs/submission/LAKAZ.pptx and docs/submission/lakaz-demo.mp4. Inshiraah pushed video commit 1f4c2c7 on docs/demo-video; PR #46 is merged into main. Shihad's narration covers login, at home, beacon/band explanation, SOS, acknowledgement, leaving, phone location, SOS away, receipt and return.

Surprise card is Prove It Works, asking for a record the user can verify later. Describe the receipt as an adaptation after receiving the card. It records acknowledgement, not confirmation that assistance arrived. Server receive time can differ from physical trigger time after delayed delivery.

Final speaker plan had Fahim introducing, Kavish explaining hardware, Shihad presenting only slide 3, Inshiraah explaining Mauritius data/languages and Zuhayr demonstrating. Shihad wanted slide 3 around 25 seconds to leave demo time. Proposed pricing was an unvalidated target of about MUR 2,500 for a Wi-Fi band/beacon kit, excluding a supplied phone and cellular/GPS redesign; no final unit economics or subscription price.

For LinkedIn, Shihad wants natural British English focused on the wandering/help problem, backend contribution and voice-over, with appreciation for the team. Do not invent awards, validation, deployment success, competition preparation history or user research.

## Safe continuation and verification

Keep device credentials, SMTP app passwords, Wi-Fi passwords and tunnel tokens out of Git, logs and this handoff. Credentials were pasted in the old chat; consult Shihad privately about rotation when working on those integrations. Record public configuration names only in examples. Use synthetic wearer data.

Common Windows checkout was C:\\Users\\shiha\\lakaz-combined-test; Inshiraah used C:\\Users\\inshu\\lakaz. Verify paths. PowerShell uses Set-Location or cd with a path. CMD accepts cd /d. Avoid copying prompt prefixes or error output as commands.

For a local web run, enter mobile, run npm ci, then npm run web. npx expo start --web --clear clears Metro cache. Inspect existing scripts before choosing lint/type checks. Run the smallest verification matching the requested change.

For the next thread: read AGENTS.md and HANDOFF.md, verify current Git state, state the requested next outcome, and distinguish repository implementation, historical test reports and fresh tests. Update this handoff when a material state changes. Documentation-only handoffs go through their own branch and PR; review before merging.
