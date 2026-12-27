# JARVIS Command Center

## Current baseline

The existing `jarvis-dahsboard` repository is a static HTML/CSS/JavaScript assistant interface deployed on Vercel. It contains a single-page assistant UI and a Vercel serverless research endpoint. It is not currently a multi-page IoT dashboard or an installable PWA.

The separate `SmartPlant` repository is a Next.js application and contains the existing ESP8266/Supabase plant-monitoring work. Keep that implementation as the source of truth for SmartPlant rather than copying or re-creating its logic here.

## Product direction

Turn the existing JARVIS dashboard into one responsive application for phone, laptop, tablet, and Android TV/STB browsers. Visual direction follows the supplied analytics-dashboard reference: dark navy/charcoal surfaces, restrained violet and pink accents, a left navigation rail, and a deliberate bento-card layout. Avoid decorative fake metrics, fake device states, placeholder charts presented as live data, and gratuitous animation.

## Architecture boundaries

- **Frontend:** preserve the current static/Vercel deployment initially; do not introduce a framework migration without a concrete need.
- **Existing assistant features:** preserve current assistant, search/research, and voice behavior while refactoring.
- **IoT data:** integrate the existing SmartPlant Supabase project and schema only after inspecting its current implementation and environment variable names.
- **ESP8266:** connect through an authenticated device-ingestion/command path. Never expose Supabase service-role keys, provider secrets, or device credentials in browser code or public firmware.
- **Arduino Uno:** treat as an optional peripheral controller connected to the ESP8266; do not assume it has network access.
- **Remote access:** use hosted HTTPS services. Do not depend on the user's laptop as a permanent server.
- **Offline/local automation:** safety-critical or timed pump behavior must remain on the microcontroller; cloud loss must not cause uncontrolled actuation.
- **CCTV:** out of scope for the first milestone. Revisit only after the core app and IoT path are stable.

## Delivery milestones

1. **Baseline audit:** map current UI behavior, Vercel routes, SmartPlant schema, and firmware protocol. Record existing behavior before changing it.
2. **Application shell:** responsive navigation and dashboard layout, with truthful connection states and no fabricated telemetry.
3. **IoT integration:** read-only SmartPlant telemetry first; verify timestamps, units, stale/offline behavior, and access control.
4. **Controls:** add authenticated commands with explicit acknowledgement, timeouts, and an activity log. Keep local automation on-device.
5. **PWA:** add manifest, icons, install behavior, and service worker after core navigation is stable. Cache only the application shell; do not cache private telemetry or commands.
6. **Device onboarding:** document ESP8266 provisioning and secure credentials without hardcoding secrets.

## Quality gates

- Preserve existing assistant features and deployment behavior.
- No secret keys in client bundles or committed files.
- No fake live values. Missing data must be shown as unavailable.
- Responsive layout must work at mobile, desktop, and 16:9 TV sizes.
- Verify every new route and interaction before calling a milestone complete.
