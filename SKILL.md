---
name: 'mobile-design-skill'
description: 'Mobile app design for thumb-friendly flows, clear navigation, and polished small-screen layouts'
---

# Thumb-First Screens for AkunHub on Phones

Design phone screens that work one-handed on a moving bus: big targets,
readable type, and navigation a thumb can reach without stretching.
This is an original rewrite for Muse work; the source that inspired
it is credited in `CREDITS.md`, and renaming does not erase that origin.

## Small Screen, One Hand, No Squinting

- Reach for this skill when a desktop layout is being squeezed onto a phone.
- Reach for it when onboarding, login, posting, or checkout loses people.
- Reach for it when a sidebar of dozens of menus must survive a narrow width.
- Reach for it when logos, names, or buttons turn unreadable at tile size.
- Skip it for pure desktop windows; density rules there are different.
- The phone is not a small monitor. It is a different posture and grip.
- Every decision below serves one test: can a thumb finish the job alone?

## Reading the Phone in the User's Hand

- Confirm the narrowest width you must support before drawing anything.
- Confirm whether the surface is a native app, a web view, or a browser tab.
- Confirm the interface language; for this user, app UI stays in Bahasa
  Indonesia while GitHub documentation stays in English.
- Ask which single action each screen exists to complete.
- Ask what must never be hidden: account identity, status, and back path.
- Note the real content volume: thirty accounts is not three accounts.
- Write these answers down; designing from guesses is how names get cut off.

## Navigation That Survives a Busy Sidebar

- Group destinations the way the user already thinks, not by code modules.
- Keep the top level short; push depth into collapsible sections.
- Put the five daily destinations where the thumb rests, not at the top.
- Make the current location obvious without relying on colour alone.
- Preserve scroll position and open sections when returning from a detail.
- Never let a long account or menu name truncate into ambiguity.
- If two labels could be confused when shortened, rename one of them.
- Test navigation with the longest real names, not tidy placeholder text.

## Touch Targets, Type, and Contrast at Arm's Length

- Give every tappable element a generous target with clear separation.
- Keep body text large enough to read without pinch-zooming.
- Pair text with backgrounds that stay legible in bright daylight.
- Use the true original logo for each service, sharp at the rendered size.
- A blurry or wrong-product logo is a defect, not a style choice.
- Keep logo tiles consistent so a grid scans as one family.
- Prefer cheap, smooth polish over heavy animation that drains battery.
- If beauty and lightness conflict, lightness wins on a phone.

## Flows That Ask Less: Login, Post, Publish

- One primary action per screen; secondary actions step back visually.
- Ask for input only when the next step truly needs it.
- Show honest status: a login is connected only after real verification.
- Never fake progress, quotas, or success states to look finished.
- Keep destructive actions behind a clear confirmation naming the target.
- Get approval before publishing, sending, paying, or deleting anything.
- Make the way back visible at every step of a multi-screen flow.
- End each flow with proof of what happened, not just a spinner stopping.

## Worked Example: Shrinking AkunHub's Account Wall

AkunHub holds many separate AI accounts, each with its own login session.
On desktop they sit in a wide grid; on a phone that grid collapses badly.

- First, list what a phone user actually does: pick an account, check its
  status, open it, switch to another. Rare admin actions move deeper.
- Replace the wide grid with a single column of full-width account rows.
- Each row shows the original service logo, the full account name, and an
  honest status chip: connected only if that session was really verified.
- The account name wraps to a second line instead of truncating, because
  "Muse 1" and "Muse 10" must never look identical.
- The open action fills the row's right edge, reachable by either thumb.
- Group the seventy-menu sidebar into collapsible sections with the daily
  menus first, mirroring how the desktop groups already work.
- Keep background tabs asleep on the phone to protect battery and memory.
- Verify at the narrowest width with the longest account names loaded.
- Only then polish colour and spacing; layout truth comes before decoration.

## Traps That Make a Phone Layout Feel Cheap

- Shrinking a desktop table until text is decorative rather than readable.
- Hiding the primary action behind a menu to save space.
- Icon-only buttons whose meaning only the designer knows.
- Grey text on grey cards that vanish outdoors.
- Sticky headers and footers eating half the visible screen.
- Hover-dependent controls on a device with no hover.
- Modals that cannot be dismissed with one thumb.
- Designing with three sample accounts when the real list holds thirty.
- Claiming a screen works after checking code, without rendering it.

## The Pocket Test Before You Call It Done

- Render every screen at the real narrow width, not a resized guess.
- Read every label aloud at arm's length; if you squint, enlarge it.
- Tap every target with a thumb, including the corners of the screen.
- Scroll the longest list to the end and back without losing your place.
- Check each logo is the correct product mark and sharp at tile size.
- Confirm statuses match reality; nothing says connected without proof.
- Confirm the interface language matches what the user asked for.
- Confirm nothing essential sits under a notch, keyboard, or home bar.
- A screen passes only when all of these hold at once, not most of them.

## Handing Over Screens the Builder Can Actually Ship

- Deliver each screen with its purpose, primary action, and empty state.
- State the supported widths and what changes between them.
- Name the exact assets used, especially logos, so they are not redrawn.
- Flag anything mocked or unverified in plain words.
- Note what still needs the user's approval before it ships or publishes.
- Keep the handover short enough that the next session can act on it.
- The goal is a phone layout the user trusts at a glance, every day.

## Interruptions, Offline Moments, and Resume

- Assume a call, notification, or tunnel will interrupt any flow.
- Save drafts and form state before the app can be backgrounded.
- On return, restore scroll, open section, and half-typed text.
- Show cached account status honestly labelled as last-known, never live.
- Queue safe actions offline and say what will happen on reconnect.
- Never let a resumed session silently switch to another account.
- Resume should feel like picking the phone back up, not starting over.
