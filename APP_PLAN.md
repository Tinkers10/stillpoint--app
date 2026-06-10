# Stillpoint: 3am Reality Check — App Improvement & Verification Plan

This plan covers the app source repo (`Tinkers10/rork-stillpoint--3am-reality-check`).
It was written from the Claude session connected to the support-site repo, which can't
read the app code — so it's organized as a checklist for a session (or developer) working
in the app repo. Items marked **[verify]** must be confirmed against the actual code.

## Public commitments the app must honor

The published support site (this repo) makes claims App Review and users will hold the
app to. The audit below must confirm each one is true in the code:

1. All data (journal entries, worry shelf, session history, preferences) is stored
   **locally only** — no servers, no accounts, no transmission.
2. There are **no analytics SDKs, tracking, or advertising identifiers**. [verify: Rork
   templates sometimes bundle analytics or crash reporting — remove or update the
   privacy policy and App Privacy labels if any exist]
3. Voice input uses **Apple on-device speech recognition**; audio is never recorded,
   stored, or uploaded. [verify: `requiresOnDeviceRecognition = true` or equivalent]
4. **Settings → Restore Purchases** exists and works.
5. Subscriptions are **Monthly and Yearly**, auto-renewable, with a free trial whose
   unused portion is forfeited on purchase.
6. The app presents itself as a wellness tool, **not** therapy/medical care, and
   surfaces the **988 lifeline** for crisis moments.

---

## Phase 1 — Feature audit and bug fixing (highest priority)

Goal: every feature works 100%. Do this before any redesign so fixes aren't tangled
with visual changes.

### 1.1 Build a feature inventory
Walk the navigation tree and list every screen and interaction. Expected features based
on public materials: night-time check-in / guided reflection session, breathing
exercises, thought journal, worry shelf (park a worry for the morning), session history,
voice input, settings (subscription management, restore purchases), paywall.

### 1.2 For each feature, test and fix
- **Happy path** — does it complete end to end?
- **Persistence** — kill and relaunch the app: is the data still there? Is the
  in-progress state handled (e.g., app backgrounded mid-session)?
- **Empty states** — first launch with zero entries: does every list/history screen
  show something intentional rather than a blank view?
- **Edge inputs** — very long journal text, emoji, rapid taps, rotating device,
  Dynamic Type at largest size, VoiceOver focus order.
- **Permissions** — microphone/speech denied: does voice input fail gracefully with a
  path to Settings? Notifications denied: do reminder features degrade cleanly?
- **Time edge cases** — the app's whole premise is 3am use: test across midnight
  boundaries, timezone changes, and date rollover for streaks/history grouping.
- **Offline** — airplane mode: every feature except purchases must work fully
  (local-only is the brand promise). The paywall must fail gracefully offline.

### 1.3 Code health pass
- Remove dead code, unused Rork scaffolding, placeholder copy ("Lorem", "TODO",
  default Rork strings), and console logging of user content (journal text must never
  be logged).
- Make sure error paths show a human message, never a raw error or silent failure.

---

## Phase 2 — RevenueCat paywall verification

Goal: the paywall is configured correctly end to end, and every Pro feature is actually
gated.

### 2.1 Dashboard / App Store Connect configuration
- [ ] App Store Connect: Monthly + Yearly auto-renewable subscriptions exist in the
      same subscription group, in "Ready to Submit"/approved state, with the free
      trial configured as an introductory offer.
- [ ] RevenueCat: both products are attached to an **Offering** (the `current`
      offering), and to a single **Entitlement** (e.g., `pro`).
- [ ] The app uses the **public Apple API key** from RevenueCat (`appl_...`) — not a
      secret key — and it's not pointing at a sandbox/test project. [verify in code]
- [ ] In-App Purchase capability is enabled on the app target; StoreKit config file
      used for local testing matches the real product IDs.

### 2.2 Code-level checks [verify each]
- [ ] `Purchases.configure` runs once at launch, before any paywall can appear.
- [ ] Paywall fetches offerings from RevenueCat (no hardcoded product IDs that can
      drift from the dashboard) and handles the fetch failing (offline, ASC outage)
      with a retry state — not a blank screen or a paywall that silently unlocks.
- [ ] Entitlement check is the **single source of truth**: one helper like
      `customerInfo.entitlements["pro"]?.isActive == true`, used everywhere. Grep for
      any `isPro`/`isPremium` flags set from UserDefaults or local state that could
      bypass it.
- [ ] Purchase flow: success unlocks immediately (listen to `customerInfo` updates,
      don't require relaunch); user cancellation is silent (no error alert);
      `pending`/`purchasing` states disable the buy button to prevent double-purchase.
- [ ] **Restore Purchases** button exists in Settings AND on the paywall (App Review
      guideline 3.1.1 expects it to be findable), calls `restorePurchases`, and shows
      a clear result message for both "restored" and "nothing to restore".
- [ ] Entitlement state is cached by the RevenueCat SDK so Pro keeps working offline.
- [ ] Free-trial eligibility: the paywall should show "X days free, then $Y" only when
      the user is actually eligible (use RevenueCat's intro-eligibility check), and
      plain pricing otherwise — showing a trial to ineligible users is a common
      rejection/complaint source.

### 2.3 Paywall screen compliance (App Review 3.1)
The paywall UI must show, before purchase:
- [ ] Price AND billing period for each option ("$X.99/month", "$XX.99/year").
- [ ] The auto-renewal disclosure (renews until canceled; cancel in Settings ≥24h
      before period ends; trial converts to paid unless canceled).
- [ ] Working links to **Terms of Use** and **Privacy Policy** — point them at the
      live URLs of this site's `terms.html` and `privacy.html`.
- [ ] A close/dismiss affordance — the paywall must not trap the user if free features
      exist behind it.

### 2.4 Feature gating matrix
Decide and enforce exactly what's free vs Pro. Suggested split that keeps the app
useful (and reviewable) for free users while making Pro compelling:

| Feature | Free | Pro |
|---|---|---|
| Night check-in session | 1 per night | Unlimited |
| Breathing exercises | 1 basic pattern | All patterns |
| Thought journal | Last 7 days visible | Full history + search |
| Worry shelf | Up to 3 active worries | Unlimited |
| Session history / insights | Basic list | Trends & insights |
| Themes / bedside mode | Default | All |

Whatever the actual split is, **[verify]** each Pro feature checks the entitlement at
the point of use (not just hidden buttons — deep links, widgets, and restored state
must also respect the gate), and each free feature never accidentally hits the gate.

### 2.5 Sandbox test script
Run on a real device with a sandbox Apple ID:
1. Fresh install → paywall shows correct localized prices and trial copy.
2. Purchase monthly → Pro unlocks instantly, persists after relaunch and in airplane
   mode.
3. Delete app → reinstall → Restore Purchases → Pro returns.
4. Cancel in sandbox → after expiry, Pro features re-lock gracefully (no crash, data
   preserved, paywall reappears at gates).
5. Start trial → verify trial copy disappears for a second sandbox account that
   already used it.

---

## Phase 3 — Design & usability overhaul ("de-vibe-code")

Goal: a coherent, intentional design system. The 3am context is the design brief:
users are anxious, tired, and in the dark.

### 3.1 Design system
- **Tokens first**: one palette (deep night background, soft lavender/indigo accent,
  warm amber for crisis/important), a 4pt spacing scale, 2–3 corner radii, one
  shadow style. Replace every inline one-off color/spacing with tokens. (The support
  site in this repo now uses this palette — `#0b0c14` bg, `#a3b0ff` accent,
  `#e8c98a` warm — reuse it for brand consistency.)
- **Typography**: a real scale (e.g., 34/28/22/17/15/13) using SF Pro; consider a
  serif (New York) for headlines to give it a calm, editorial feel. Support Dynamic
  Type everywhere.
- **Dark-first, truly dim**: at 3am, even standard dark mode is blinding. Lower
  surface contrast, avoid pure white text, and consider a "bedside" extra-dim mode
  (see Phase 4).
- **Motion**: slow, gentle transitions (300–400ms ease-out); breathing animations at
  actual breathing pace; respect Reduce Motion.

### 3.2 Usability fixes that most often make apps feel vibe-coded
- Inconsistent paddings/alignments between screens — audit every screen against the
  spacing scale.
- Default navigation titles and system-blue buttons mixed with custom styling — pick
  one navigation pattern and apply it everywhere.
- Missing loading/disabled/error states on buttons (especially the purchase button).
- Keyboard handling: journal input must not be covered by the keyboard; add a Done
  button; autosave drafts.
- Haptics: subtle haptic on completing a session/shelving a worry; none on every tap.
- Onboarding: a 2–3 screen intro that sets expectations (what it is, local-only
  privacy, not therapy) — also where the crisis disclaimer naturally lives.
- App icon and launch screen consistent with the in-app palette.

---

## Phase 4 — Differentiating features (App Store-safe)

Only after Phases 1–3 are solid. All of these fit Apple policy and the app's
local-only privacy story:

1. **Bedside mode** — an ultra-dim, red-shifted theme with huge tap targets and
   minimal text, designed for being half-asleep. One tap from the home screen at
   night hours. Strong differentiator that matches the brand exactly.
2. **Morning review of the worry shelf** — a local notification ("You shelved 2
   worries last night — want to look at them with fresh eyes?") that opens a short
   morning triage flow: still true? still mine to solve? next tiny step. This closes
   the loop that makes the worry shelf meaningful.
3. **Apple Health "Mindful Minutes"** — log completed breathing/check-in sessions to
   HealthKit (with permission). Stays fully on-device, deepens iOS integration.
4. **Siri / Shortcuts App Intent** — "I can't sleep" launches straight into a
   check-in. Lock Screen and Home Screen **widgets**: a one-tap "3am check-in" button
   and a tiny "worries shelved" count.
5. **Journal export** — export entries as a text/PDF file via the share sheet.
   Reinforces "your data is yours" and answers the new-phone problem honestly.
6. **Streak-free progress** — instead of guilt-inducing streaks, show "nights you
   found your way back to sleep" as a gentle monthly view. Anxiety apps should not
   punish missed nights.
7. **Review prompt timing** — request an App Store review (SKStoreReviewController)
   only after a completed morning review, never at 3am mid-crisis.

Avoid: anything that sends journal content off-device (would break the privacy policy
and App Privacy labels), AI features that could be construed as therapy/diagnosis
(App Review 1.4.1 health safety), and dark-pattern paywall tricks (3.1 rejections).

---

## Suggested execution order

1. Phase 1 audit + fixes (commit per fix).
2. Phase 2 paywall verification + sandbox script (this gates revenue — do before
   any marketing push).
3. Phase 3 design system, screen by screen.
4. Phase 4 differentiators, one at a time, each behind the entitlement gate where
   appropriate (bedside mode and widgets are good Pro candidates).
5. Full regression pass of the Phase 1 checklist + Phase 2.5 sandbox script before
   submitting to App Review.
