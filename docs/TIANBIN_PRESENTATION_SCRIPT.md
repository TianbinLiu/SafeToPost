# Tianbin's presentation script — CSCI 180, Mon Nov 30

**Slot:** fourth group, Monday Nov 30, 10:30 AM. 14 minutes total.
**Your section:** slides 17–23 (method, finding, cross-platform, why, demo, fix, conclusion).
**Target:** about **5:05**, including the 60-second demo. If the group is running late, use the cut list at the end.

> Speak from ideas, not from this page. The professor explicitly asks presenters not to read slides or a script.
> The lines below are written the way you should *say* them, not the way they appear on the slide.

---

## Timing

| Time | Slide | Content |
|---|---|---|
| 0:00–0:05 | — | Handoff from Jason |
| 0:05–0:35 | 17 | Method: fresh account, 11 settings |
| 0:35–1:35 | 18 | Finding: 10 of 11 exposed |
| 1:35–2:10 | 19 | Cross-platform |
| 2:10–3:10 | 20 | Why it stays that way |
| 3:10–4:15 | 21 | Demo video |
| 4:15–4:45 | 22 | What a better default looks like |
| 4:45–5:05 | 23 | Conclusion / handoff |

---

## Full script

### Handoff — 5 s

> “Thanks, Jason. So the platform collects the data, the tracker follows it off the site, and the settings decide who gets to see it. I want to make that concrete on a brand-new account.”

*(Move to slide 17. Pause. Do not rush the first sentence.)*

### Slide 17 — Method (30 s)

> “I made a fresh Instagram account and touched nothing. Then I wrote down the visibility and reach settings a new user actually encounters — audience, tags, mentions, comments, messages, group chats, activity status, resharing, embeds. Eleven settings. The point is not that I found a hidden menu. The point is what the starting state already is.”

*(Keep it light. This slide is setup, not the payoff.)*

### Slide 18 — Finding (60 s)

> “Ten of the eleven start on the more public option. Private account is off. Tags, mentions, comments, messages, group chats — everyone. Activity status — on. Only website embeds starts off.”

*(Point at the table only once; do not read the rows.)*

> “So before a new user makes a single choice, the account is already discoverable, taggable, messageable and targetable. Two rows matter most: private account is off, and every reach setting is on Everyone. The number is the message: ten out of eleven.”

*(Pause. Let the table sit for a second.)*

### Slide 19 — Cross-platform (35 s)

> “The same shape appears on TikTok, X and Facebook. TikTok defaults to a public account and public videos. X defaults to public posts. Facebook defaults to a publicly visible, searchable profile. The exceptions prove the point: X locks DMs by default, and Instagram turns off website embeds. Platforms know how to ship a safe default when they want to. One caveat: I checked Facebook on an existing account, so that row is the least certain.”

*(Land the sentence: open defaults are a product decision, not a technical limit.)*

### Slide 20 — Why it stays that way (60 s)

> “Why don’t people just change it? Liu et al. found that users’ actual settings matched what they wanted only thirty-seven percent of the time — and when they missed, the account was more exposed than intended. That is not a user failure; that is a design failure. Ebert et al. found teens use workarounds, not settings. And the manual fix is not small: six toggles, in different menus. The default did none of them. User effort should not be the only defense.”

*(This is the sentence to land. Pause, then move to the demo.)*

### Slide 21 — Demo (65 s)

> “So we built one. Safe to Post is a real Android app that checks a photo before you post it: it reads the file’s metadata, checks the caption, detects faces, and cleans a batch — all on the phone, with no account and no upload. Here is the sixty-second demo.”

*(Click the big play button on slide 21. **Stop talking.** Let the narration carry it. If the room needs it, use the fullscreen icon.)*

After the video:

> “That’s the whole flow: file, caption, faces, batch, keyboard.”

### Slide 22 — What a better default looks like (30 s)

> “What should the default be instead? The evidence is already there: the FTC’s 2024 report looked at nine companies and called their collection practices ‘dangerously opaque’ — pixels send sensitive actions off-site. The law points the same way: GDPR Article 25 requires protection by design and by default; CCPA/CPRA, COPPA and state age-appropriate codes all push in that direction. The fix is not a longer settings menu. It is three design choices: private by default for minors, opt-in ad personalization, and a one-screen ‘who can see this’ preview.”

*(Do not overclaim enforcement. Say “the law points the same way,” not “this is illegal.”)*

### Slide 23 — Conclusion (20 s)

> “Three things to remember: collection is broad and mostly invisible; tracking follows you off the app; and defaults decide exposure — ten of eleven started public. One sentence: privacy by default moves the safe choice from a settings menu to the starting point. Thank you — questions?”

*(Pause. Hand off to Connor or Jason if they are handling Q&A first.)*

---

## Cue card (print this, one page)

**17 METHOD**
- fresh IG, nothing touched
- 11 settings recorded
- setup, not payoff

**18 FINDING**
- 10 / 11 exposed
- private off; tags/mentions/comments/messages/groups = everyone
- only website embeds off
- discoverable, taggable, messageable before one choice

**19 CROSS-PLATFORM**
- TikTok public account/videos
- X public posts
- Facebook public + searchable
- exceptions: X DMs locked, IG embeds off
- FB row least certain

**20 WHY**
- Liu 2011: 37 % mismatch
- Ebert 2023: workarounds, not settings
- six toggles by hand; default did none
- “user effort should not be the only defense”

**21 DEMO**
- metadata / caption / faces / batch / keyboard
- click play, stop talking
- close: “that’s the whole flow”

**22 FIX**
- FTC 2024: nine companies, “dangerously opaque”
- GDPR 25; CCPA/CPRA; COPPA; state codes
- private by default, opt-in ads, one-screen preview

**23 CLOSE**
- broad collection / tracking follows / defaults decide
- “privacy by default moves the safe choice to the starting point”

---

## If you are running late (cut in this order)

1. **Slide 19:** cut the Facebook caveat; say only “TikTok, X and Facebook show the same pattern.” Saves ~15 s.
2. **Slide 22:** cut the law list to “GDPR Article 25 and COPPA point the same way.” Saves ~10 s.
3. **Slide 17:** cut “The point is not that I found a hidden menu.” Saves ~5 s.

Do **not** cut the demo or slide 18. The finding and the demo are your two strongest moments.

If you have **30 extra seconds**, add after slide 18:

> “And these are not buried settings. They are the first screen a new user sees.”

---

## Q&A prep

**“How did you check the defaults?”**
> Fresh account, same device, no profile edits; recorded each setting before changing anything; repeated on TikTok, X and Facebook. Only visibility/reach, no personal data.

**“Why eleven settings?”**
> The ones a new user actually encounters on the first screen of privacy settings; not every hidden toggle. The goal was the starting state, not the full menu.

**“Is 37 % still valid?”**
> It is Liu et al. 2011, so the number is dated; we use it as evidence of the mismatch pattern, not as a current statistic. The FTC 2024 report is the current evidence.

**“Did you test the app on a real phone?”**
> Yes — a real Android run on an emulator and a physical-device-equivalent build; the demo shows real screen recording, not mockups.

**“What would you change first?”**
> Private account by default for new/minor accounts, and a one-screen “who can see this” preview before posting. Both are design changes, not user education.

---

## Rehearsal checklist

- [ ] Read aloud twice with a timer; aim 4:55–5:15.
- [ ] Click the play button on slide 21 once and confirm audio + fullscreen.
- [ ] Say the 10/11 and 37 % numbers without looking.
- [ ] Practice the handoff line from Jason and the handoff to Q&A.
- [ ] Bring the cue card; do not bring this full script on stage.
