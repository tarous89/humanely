# Humanely

Humanely helps people meet other people for friendship, mentorship or romance, without the transaction. Your AI assistant notices when you want more people in your life, keeps a private memo of what you're looking for, and suggests at most one person a day. If you both say yes, you're introduced. That's it.

Humanely is **one web app**. The same app opens on the web and inside ChatGPT and Claude as a plugin.

> Status: product spec and design mock-up. Nothing is built yet.

---

## Principles

1. **Offer, never push.** The assistant offers Humanely when someone says they want to meet people, never because of one sad message, and never twice after "not now".
2. **Two layers of data, both visible.**
   - A **public profile** the person edits: first name (required), photo, short bio and links (optional).
   - A **matching memo** that only the assistant writes: personal facts and every matching preference, romance included. The person can always read all of it and changes it by asking the assistant.
3. **Summaries, never transcripts.** Assistants send Humanely a short memo. Chat history never leaves the assistant.
4. **Matching is invisible.** A suggestion shows photo, first name, city and the kind of connection. No reasons, no scores, no compatibility percentages.
5. **One a day, at most.** Suggestions are stored on Humanely and announced by push or email. Some days there is none.
6. **Double opt-in.** The other person hears nothing unless both say yes. Bio and links are revealed only after that.
7. **Leaving is one sentence or one tap.** "Pause Humanely" or "delete my Humanely profile" in chat, or one tap on the web. Delete is immediate.

---

## The flow

| # | Step | Where | What happens |
|---|------|-------|--------------|
| 1 | Intent | Chat | The person says something like "I moved here and don't know anyone". The assistant helps first, then offers Humanely once. |
| 2 | Public profile | App | First name, plus optional photo, short bio and links. 18+ confirmation. |
| 3 | Matching memo | App | The assistant shows the memo it wrote from the conversation. "Looks right, start matching" is the person's explicit consent. |
| 4 | Daily notification | Push / email | At most one a day, around a time the person chooses, only when there is a good fit. |
| 5 | Today's suggestion | App / chat | Photo, first name, city, connection type. "Yes, introduce us" or "Not this time". |
| 6 | Waiting | App | If the person says yes, the other person gets the same suggestion. If they never say yes, nobody learns anything. |
| 7 | Introduction | App / chat / email | Both said yes: a short intro note, each other's bio and links, first-meet tips. |
| 8 | Pause / delete | Chat / app | Pause hides you from everyone and stops suggestions. Delete removes profile, memo and intros at once. |

---

## Surfaces: one app, two places

- **Web:** `humanely.app` (working domain). Views: **Today**, **Intros**, **You** (public profile, memo, notifications and controls), and a first-time **Welcome**.
- **Inside ChatGPT and Claude:** the same app, served as an [MCP Apps](https://modelcontextprotocol.io/seps/1865-mcp-apps-interactive-user-interfaces-for-mcp) UI resource (`ui://humanely/app`), which both hosts render in a sandboxed iframe.
  - **Inline:** the Today card (suggestion, waiting or intro), as a compact version of the same component.
  - **Fullscreen:** the whole app, for setup and the You view. The chat composer stays available, so "change my memo" works mid-flow.
- **Notifications:** assistants cannot message first, so the daily alert comes from Humanely itself (web push and email). The same suggestion also waits in the person's next chat.

Every view must work from 360 px (phone, inline card) up to desktop.

---

## Data model

### Public profile (edited by the person)

| Field | Required | Shown to others |
|-------|----------|-----------------|
| First name | Yes | In suggestions and intros |
| Photo | No | In suggestions and intros |
| City | Derived from the memo | In suggestions and intros |
| Short bio | No | Only after a mutual yes |
| Links | No | Only after a mutual yes |

### Matching memo (written only by the assistant, visible to the person)

| Section | Example |
|---------|---------|
| About you | Lives in Lisbon since Nov 2026 · product designer · into bouldering, film photography · prefers mornings and small groups |
| Open to | Friendship, Mentorship, Romance (each on or off) |
| Friendship | People who'd rather be outdoors, any age |
| Mentorship | Wants a mentor in climate-tech design · happy to mentor junior designers |
| Romance | Women, 28–38 · something unhurried |
| Never suggest | People from my workplace |

Rules:
- Only an assistant acting for that person can write the memo. Every change is stored with a timestamp and the assistant that made it.
- The person sees the full memo and its change history on the You page and can download it.
- The memo holds no chat excerpts, no third parties' details and no health data unless the person asked for it to be used.

### Suggestion

`id, person_a, person_b, kind (friendship | mentorship | romance), created_at, a_response, b_response, a_responded_at, b_responded_at, status (open | mutual | declined | expired)`

- At most one open suggestion is shown to a person per calendar day in their time zone.
- A suggestion expires after 7 days with no mutual yes. A "not this time" is never revealed to the other person.

### Intro

Created when both say yes: `suggestion_id, intro_note, created_at, removed_by`. Either person can remove an intro; the other is not told why.

### Settings

`push_enabled, email_enabled, notify_time, paused, deleted_at`

---

## MCP server (draft)

One MCP server serves both hosts. Tool descriptions tell the model **when** to call; the UI resource does the rest.

| Tool | Who calls it | Purpose |
|------|--------------|---------|
| `humanely_offer` | Model | Show the inline offer card. Only after a clear wish to meet people, and never again after "not now". |
| `humanely_open` | Model | Open the app fullscreen at a view: `welcome`, `today`, `intros`, `you`. |
| `humanely_update_memo` | Model | Create or update the memo from the conversation. Takes structured fields, never raw transcript. Returns the memo for the person to see. |
| `humanely_today` | Model / UI | Get today's suggestion, waiting state or new intro, rendered as the inline card. |
| `humanely_respond` | UI | `yes` or `skip` on a suggestion. |
| `humanely_intros` | Model / UI | List intros. |
| `humanely_set_public_profile` | UI (and model on request) | Update name, photo, bio, links. |
| `humanely_pause` / `humanely_resume` | Model / UI | Pause or resume. |
| `humanely_delete` | Model / UI | Delete everything after a confirmation in the UI. |

Sign-in: OAuth through the host. One Humanely account can be linked to both a ChatGPT and a Claude identity; the memo has one owner, whichever assistant wrote it last.

---

## When the assistant should offer Humanely

Offer when the person clearly wants new people in their life:
- "I just moved and don't know anyone here."
- "I wish I had someone to learn product design from."
- "I'd like to start dating again."

Don't offer when:
- The person is in distress or crisis. Help them, and point to real support first.
- The wish is transactional: hiring, buying, selling, networking for leads.
- The person is, or may be, under 18.
- They already said "not now" or opted out.

---

## Safety and trust

- **18+ only:** self-declared at setup, plus a selfie liveness check before the first intro.
- **Nothing public:** no browsing, no search, no profiles anyone can look up.
- **Report and block** on every suggestion and intro. A report pauses the reported account for review.
- **Scam signals:** romance-scam losses reported to the FTC rose 22% in 2025, and most began on social media. Watch for accounts that ask for money, move people to other apps fast, or reuse photos.
- **No exact locations:** city only. Intros suggest public places for a first meeting.
- **First-meet tips** with every intro.

---

## Privacy and compliance

- **Explicit consent:** romance preferences can reveal sexual orientation, which EU law (GDPR Art. 9) treats as special-category data. "Looks right, start matching" on the memo screen is recorded as explicit consent.
- **Right of access:** the full memo, change history, suggestions and intros are visible and downloadable.
- **Data minimisation:** summaries only, no transcripts. Photos are stored separately and deleted with the account.
- **Deletion:** immediate removal from matching. Backups are purged within 30 days.
- **Automated decisions:** matching only proposes an introduction, and both people decide. Document this in the privacy notice.

---

## Matching (server side, first version)

1. **Eligibility:** both adults, both active, same metro area (or remote for mentorship), each fits the other's memo, and neither is on the other's "never suggest" list.
2. **Fit:** complementary knowledge (mentor and mentee), shared interests and rhythms (friendship), mutual preferences (romance). Score from memo embeddings plus hard filters.
3. **Fairness:** cap how often any one person is suggested; rotate so no one is shown to everyone.
4. **Daily batch:** pick at most one candidate per person per day. Show nothing if no one clears the bar.
5. **Learning:** use only yes, skip and intro outcomes. Never use chat content beyond the memo.

---

## Design

The mock-up is a web app in a cut-paper collage style, warm and artistic rather than "dating app".

- **Palette:** cobalt `#2340D3` (main fields), coral `#FF6A4D` (main action, with dark text), sun `#FFC93C`, leaf `#1E9E6A`, blush `#FFD3DA`, ink `#15130F` on white. Dark mode uses the same colours on night blue `#0E1022`.
- **Type:** Gloock for headlines, Figtree for everything else.
- **Illustration:** faceless cut-paper figures with a hand-cut shadow, leaves and suns, on a light paper grain. Real photos replace the figures in the product.
- **Components:** large rounded posters (36 px radius), pill buttons, soft panels. Today's suggestion is a full poster: portrait on the left, the name huge on the right.

Mock-up: [Humanely web app](https://claude.ai/artifact/TjTgvc1rpCAJMwvLQi9F62) (private until shared by the owner).

---

## Open questions

- Pricing: free, paid intros (as Sitch does), or a subscription.
- Group intros (three to six people, as Timeleft does) for friendship.
- How many memo edits per day an assistant may make before asking the person to confirm.
- Whether people may choose the daily notification time, or only turn it on or off.

---

## Research notes

- **Platform.** MCP Apps became the first official MCP extension on 26 Jan 2026. It merges OpenAI's Apps SDK with MCP-UI, so one server can render in ChatGPT and Claude. A May 2026 bug report says UI resources weren't rendering in Claude, so test Claude early. ([MCP Apps](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/), [bug report](https://github.com/modelcontextprotocol/ext-apps/issues/671))
- **Host guidance.** OpenAI recommends inline cards for small actions and fullscreen for richer flows, and warns against showing sensitive details in cards. ([UI guidelines](https://developers.openai.com/apps-sdk/concepts/ui-guidelines))
- **Policies.** No explicit ban on dating apps found in OpenAI's or Anthropic's directory rules; OpenAI's ad policy treats dating as sensitive. Re-check the full submission guidelines before listing. ([OpenAI submission guidelines](https://developers.openai.com/apps-sdk/app-submission-guidelines), [Anthropic Software Directory Policy](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy))
- **Market.** AI matchmaking with curated, double-opt-in intros is the 2026 trend: Sitch, Overtone (from a Hinge co-founder), Three Day Rule, Amata, Keeper, Known. Timeleft runs friendship dinners in 250+ cities but struggles with no-shows. None of them lives inside the assistant where the wish is first said. ([TechCrunch on Sitch](https://techcrunch.com/2025/06/25/sitch-wants-to-fuse-human-personality-and-ai-for-matchmaking), [PitchBook](https://pitchbook.com/news/articles/ai-takes-a-swipe-at-the-online-dating-scene))
- **Need.** Pew (2024): 18% of Americans have no close friends. AARP (2025): 40% of adults over 45 are lonely, up from 35%. ([AARP](https://www.aarp.org/pri/topics/social-leisure/relationships/loneliness-social-connections-2025/))
- **Safety.** Reported romance-scam losses rose 22% in 2025, and about 60% started on social media. ([FTC](https://consumer.ftc.gov/consumer-alerts/2026/05/new-trends-reports-imposter-scams))
