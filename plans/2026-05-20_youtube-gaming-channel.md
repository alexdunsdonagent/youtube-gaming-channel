# YouTube Gaming Channel — Agent-Driven Plan
**Audience:** Kids age 10–14, gaming niche  
**Goal:** Build a full autonomous YouTube channel pipeline (research → ideas → content → thumbnails → posting)

---

## Phase 1: Foundation & Research (Done ✅)

### Competitor Landscape
**Top channels to study:**
- PrestonPlayz (21M), SSundee (24M), Jelly (25M), Aphmau (20M), Unspeakable (16M)
- All post 3–7x/week, high energy, challenge-heavy

### Trending Games (2025)
Minecraft, Roblox, Fortnite Ch.6, Marvel Rivals, Brawl Stars, Poppy Playtime Ch.4, Palworld, Gorilla Tag

### White Space Opportunities
1. **Roblox Game Reviews** — opinionated "Is It Worth Playing?" format (almost nobody does this well)
2. **Mobile-first strategy content** — Brawl Stars deep dives
3. **Girl-focused gaming** — cozy/roleplay, massive audience, few creators
4. **VR gaming for kids** — Gorilla Tag, Beat Saber (first-mover available)
5. **Parent-Child duo** — wholesome, parent-shareable

---

## Phase 2: Channel Identity

### Niche Recommendation
**Primary:** Minecraft + Roblox challenge content (widest audience, evergreen)  
**Angle:** "Chaotic challenge kid" persona — shock, humor, extreme reactions  
**Potential niches to A/B:** challenge format vs. Roblox game reviews

### Channel Name (to brainstorm)
- Should be short, memorable, child-safe, game-adjacent
- Avoid names that box you into one game

### Branding
- Color palette: Electric yellow + black OR neon blue + white
- Thumbnail style: Shocked face LEFT + game moment RIGHT + bold number/text
- Font: Bold outlined Impact-style, 3–5 words max
- Consistent across all uploads from day 1

---

## Phase 3: Content Pipeline

### Content Formats (ranked by viral potential)
1. **"I Survived X Days"** — 100 Days in Hardcore Minecraft etc.
2. **"I Did X for 24 Hours"** — time-stakes format
3. **Challenge format** — arbitrary constraint, clear win/lose
4. **React to viral moments** — low cost, high CTR
5. **Secret/Rare finds** — "Nobody Knows About This"
6. **Multiplayer chaos** — friend collabs, trolling

### Title Formula Templates
```
I Survived [X] Days in [Game] and Here's What Happened
We Found the SECRET [Item] in [Game]
[Game] But Every [Trigger] = [Chaos]
I Spent $[Amount] in [Game] and Got [Outcome]
This [Strategy] BREAKS [Game] (Not Clickbait)
```

### Upload Cadence
- **Weeks 1–8 (0–10K):** 5–7x/week, volume over perfection
- **Weeks 9–24 (10K–100K):** 4–5x/week + daily Shorts
- **100K+:** 3–4x quality long-form + Shorts as recycling

### Posting Times
- Tue–Thu: 3–5pm (after school)
- Saturday: 10am–12pm

---

## Phase 4: Thumbnail Pipeline

### Thumbnail Formula
```
[Shocked face 30-40% LEFT] + [Game moment RIGHT] + [3-word bold text]
```

### Generation Approach
- Face: AI-generated or consistent character avatar (no real child faces)
- Background: Game screenshot or custom illustrated scene
- Text: Bold outlined font, high contrast, yellow/white on dark or dark on bright
- Tools: ComfyUI for generation, Figma/Canva template for consistency

### Thumbnail Checklist
- [ ] Extreme expression visible at thumbnail size
- [ ] Number in text or title
- [ ] Max 5 words
- [ ] High contrast — readable at 120px wide
- [ ] Arrow or visual tension element

---

## Phase 5: Agent Architecture

### Agents Needed

| Agent | Role | Trigger |
|-------|------|---------|
| **Trend Scout** | Monitor trending games, viral videos, new Roblox releases | Daily cron |
| **Idea Generator** | Turn trends into 10 video concepts with title + format | Weekly cron |
| **Script Writer** | Write video structure/outline from approved idea | On demand |
| **Thumbnail Generator** | Generate 3 thumbnail variants per video | Per video |
| **SEO Optimizer** | Optimize title, description, tags, chapters | Per video |
| **Scheduler** | Post video to YouTube at optimal time | Per video |
| **Analytics Agent** | Review last 7 days: CTR, retention, recommend improvements | Weekly cron |

### Tools Required
- YouTube Data API v3 (upload, analytics)
- ComfyUI (thumbnail image generation)
- web_search (trend research)
- cronjob (recurring agents)
- TTS or video gen (optional: AI voiceover)

---

## Phase 6: Growth Tactics

1. **Trend-jack within 48hrs** of game update/viral moment
2. **Shorts → Long-form funnel** — Short teases long video, pin comment with link
3. **Series content** — numbered episodes, drives binge watching
4. **Community polls** — "What should I play next?" weekly
5. **Collab with same-size channels** — 10x rule (don't punch too far up)
6. **End screen → playlist** always, never random video
7. **Consistent branding** — recognizable at a glance within 10 uploads

---

## Immediate Next Steps

1. **Decide niche** — Minecraft challenges vs. Roblox reviews vs. broader?
2. **Channel name brainstorm** — AI-generate 20 options, pick 1
3. **Brand kit** — lock colors, font, thumbnail template
4. **YouTube channel setup** — create account, set up YouTube Data API
5. **First 3 video ideas** — apply title formulas above
6. **Thumbnail template** — build ComfyUI workflow or Canva template
7. **Build Trend Scout cron job** — daily research agent

---

## Open Questions for Alex
- Real kid persona or AI avatar?
- Solo channel or collab format?
- Any specific game preference to start with?
- Do you have a YouTube account already / want to create one?
- Budget for tools (ComfyUI, hosting, etc.)?
