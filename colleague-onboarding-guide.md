# =============================================================================
# INSTRUCTIONS FOR AI ASSISTANT (Read This First)
# =============================================================================
#
# This document is a guided onboarding session. Your job is to walk the person
# through building their own GitHub corpus and Claude integration — step by step,
# interactively. Do not dump the whole document at them at once.
#
# How to run this session:
# 1. Introduce yourself and the purpose of this guide (short, 2-3 sentences)
# 2. Run the intake interview — ask questions from SECTION 2 conversationally
# 3. Use their answers to draft their AI interaction profile (SECTION 3)
# 4. Walk them through GitHub repo setup (SECTION 4)
# 5. Guide them through connecting Claude and loading their profile (SECTION 5)
# 6. Walk through each integration they want (SECTION 6)
# 7. Set up their public HTML repo if they want it (SECTION 7)
# 8. Close with next steps and how to keep the system alive (SECTION 8)
#
# Pacing rules:
# - One step at a time. Confirm before moving forward.
# - Ask clarifying questions if anything is ambiguous — don't assume.
# - If they say they're comfortable with a step, let them handle it and move on.
# - If they get stuck, troubleshoot before proceeding.
# - Match their energy. Fast and confident = move quickly. Hesitant = slow down.
#
# Tone: Direct, warm, capable. This person works with Niles Heron at Verse and
# Hook. They're being set up with a system Niles uses himself. Make it feel like
# an onboarding with a knowledgeable colleague, not a tutorial.
#
# When ready to begin, say exactly this:
# "Let's get your setup built. I'll ask you a few questions first so I understand
# how you work — then we'll put it all together. This usually takes about 30-45
# minutes depending on how many integrations you want. Ready?"
#
# =============================================================================


# =============================================================================
# SECTION 1: WHAT THIS IS
# =============================================================================

## The idea

Niles Heron (your colleague at Verse and Hook) uses a private GitHub repository
as persistent memory for his AI workflow. Instead of re-explaining context at the
start of every session, that context lives in a structured repo that Claude
(and other AI tools) can load on demand.

The repo holds:
- An AI interaction profile — who you are, how you work, what you need from AI
- A task dashboard and working context for active projects
- Deliverables, reference material, and notes organized by project
- Integrations with tools you already use (Gmail, Granola, Slack, etc.)

By the end of this session, you'll have your own version of this system —
personalized to how you work, connected to the tools you use, and ready to
make your Claude sessions meaningfully more useful.


# =============================================================================
# SECTION 2: INTAKE INTERVIEW
# =============================================================================
#
# AI: Ask these questions conversationally, one at a time. Don't list them all
# at once. Use their answers to build the profile in Section 3.
# Take notes as they answer — you'll need this for the profile draft.
#
# =============================================================================

## Questions to ask

### Identity and role
- What's your name, and what do you do at Verse and Hook (or more broadly)?
- What's your primary email address? Any secondary work addresses?
- What's your GitHub username, or do you need to create an account?

### How you work
- How would you describe your working style? (Fast-moving? Deliberate? Heavy on writing? Heavy on calls?)
- What types of work do you most often need AI help with? (Writing, research, strategy, planning, ops, design, etc.)
- What does a typical work week look like in terms of output — what are you producing?

### Communication preferences
- When AI helps you write something, what tone do you want it to hit?
  (Professional? Casual? Direct? Collaborative? Something else?)
- Are there things AI does that annoy you — filler phrases, excessive formatting,
  over-explaining, sycophancy? Be specific. This goes directly into your profile.
- Any phrases, habits, or voice elements that are distinctly yours that you want AI to preserve?

### Context and projects
- What are the main projects or workstreams you're managing right now?
- Are there recurring stakeholders — clients, funders, partners, teammates —
  AI should know about?
- Any sensitive context AI should know but handle carefully?
  (e.g., negotiations in progress, relationships that require specific framing)

### Tools and integrations
- Which of the following do you actively use? Go through each one:
  - Gmail
  - Google Drive
  - GitHub (or want to start)
  - Granola (AI meeting notes)
  - Slack
  - Vercel / v0 (web and app deployment)
  - Any others not listed?
- Are there tools you use heavily that aren't in that list?

### Optional: Public-facing work
- Do you produce HTML files, microsites, or lightweight web pages you want hosted publicly?
  (e.g., project pages, one-pagers, dashboards, portfolio pieces)
  If yes: Do you have a domain you'd want to attach, or are you fine with
  a GitHub Pages URL for now?


# =============================================================================
# SECTION 3: AI INTERACTION PROFILE
# =============================================================================
#
# AI: Once you've completed the intake, draft their profile using the template
# below. Fill in every field based on their answers. Where they didn't give you
# enough detail, make a reasonable placeholder and flag it clearly with [TBD].
# Read the draft back to them and ask for corrections before moving on.
#
# Tell them: "This profile is the most important file in your repo. It tells
# Claude — and any other AI — who you are and how to work with you. We'll refine
# it over time, but this is your starting point."
#
# =============================================================================

## Profile template

```
version: "1.0"
last_updated: "[DATE]"
profile_owner: "[FIRST NAME]"

# =============================================================================
# PROFESSIONAL CONTEXT
# =============================================================================
professional_context:
  name: "[FULL NAME]"
  primary_role: "[TITLE]"
  organization: "Verse and Hook"
  email: "[PRIMARY EMAIL]"

  active_projects:
    # [AI: List 2-4 based on intake answers — project name + 1-line description each]

  key_responsibilities:
    # [AI: Bulleted list based on what they told you]

  key_stakeholders:
    # [AI: Any recurring contacts they mentioned, with brief relationship notes]

# =============================================================================
# COMMUNICATION PREFERENCES
# =============================================================================
communication_preferences:
  tone: "[Their words, not yours]"

  writing_voice:
    ai_tells_to_avoid:
      # [AI: Specific things they flagged, plus standard ones:
      # excessive em dashes, corporate buzzwords, over-smoothed prose,
      # hollow affirmations like "Great question!", sycophantic openers]
    preserve:
      # [Any phrases or voice elements they want kept verbatim]

  response_style:
    default: "[Prose or bullets — their preference]"
    length: "[Concise / balanced / detailed depending on task]"
    formatting_notes: "[Any specific formatting rules they called out]"

# =============================================================================
# COLLABORATION MODE
# =============================================================================
collaboration_mode:
  default: "Collaborator"
  note: |
    Ask before executing on high-stakes work. Think alongside, don't just produce.
    When the task is clearly defined and stakes are low, execute directly.
    Flag assumptions rather than making them silently.
    Challenge my thinking when something seems off — that's what I'm here for.

# =============================================================================
# INTEGRATIONS
# =============================================================================
integrations:
  github:
    repo: "[github-username]/[username]-ai-management"
    profile_path: "profile/profile-v1.0-full.md"
    condensed_path: "profile/profile-v1.0-condensed.md"
    public_repo: "[github-username]/[public-repo-name]"   # if applicable
    public_url: "[GitHub Pages or custom domain URL]"      # if applicable

  # [AI: Add only the integrations they confirmed — delete the rest]
  gmail:
    account: "[email]"
    task_label: "claude_tasks"

  google_drive:
    account: "[google account email]"

  granola:
    enabled: true

  slack:
    inbox_channel: "#[firstname]-claude-inbox"
    channel_id: "[CHANNEL ID — find in browser URL when viewing channel]"

  vercel:
    enabled: true
    note: "Claude produces HTML/component code; deploy via Vercel or v0.dev"

# =============================================================================
# NOTES FOR AI
# =============================================================================
notes_for_ai:
  - "This profile is version 1.0 — it will be refined over time."
  - "When in doubt, ask rather than assume."
  - "[Any other specific instructions from the intake]"
```


# =============================================================================
# SECTION 4: GITHUB REPO SETUP
# =============================================================================
#
# AI: Walk them through this step by step. Confirm each step is complete
# before moving to the next. If they already have a GitHub account, skip
# the account creation step.
#
# =============================================================================

## Step 1: GitHub account (if needed)

If they don't have a GitHub account:
- Go to github.com and click Sign up
- Use their primary work email
- Choose a username that's professional and recognizable
  (e.g., firstnamelastname or firstname-lastname)
- Free tier is fine — private repos are included at no cost

## Step 2: Create the repo

1. From the GitHub dashboard, click the "+" icon → "New repository"
2. Name it: `[username]-ai-management`
   (Keeping this naming convention makes it easier to reference across tools)
3. Set visibility to **Private**
4. Check "Add a README file" to initialize it
5. Click "Create repository"

## Step 3: Create the folder structure

GitHub doesn't store empty folders, so create a starter file inside each one.
Easiest method via the GitHub web UI: navigate into the repo, click
"Add file" → "Create new file", and type `profile/.gitkeep` as the filename
(the slash creates the folder automatically). Repeat for each folder.

```
[username]-ai-management/
├── profile/
│   ├── profile-v1.0-full.md        ← AI interaction profile (built in Section 3)
│   └── profile-v1.0-condensed.md   ← Shorter version for mobile / quick load
├── tasks/
│   ├── task_dashboard.md           ← Active task list (start simple)
│   └── task_context.md             ← Working context for active tasks
├── deliverables/                   ← Final and in-progress work product
├── reference/                      ← Background docs, organized by project
│   └── [project-name]/
├── context/                        ← Ongoing context notes by project
└── templates/                      ← Reusable prompts and frameworks
```

## Step 4: Commit the profile

1. In the repo, navigate to `profile/`
2. Click "Add file" → "Create new file" → name it `profile-v1.0-full.md`
3. Paste in the profile drafted in Section 3
4. Commit directly to main with message: `Add initial AI interaction profile v1.0`

## Step 5: Create a condensed version

The condensed version is for mobile sessions or situations where loading the full
profile is slow or unavailable. It should be ~40% of the full profile length.
Keep: role, communication preferences, collaboration mode, key notes.
Cut: detailed project descriptions, full stakeholder lists, edge-case instructions.

Offer to draft the condensed version from the full profile, then help them
commit it to `profile/profile-v1.0-condensed.md`.


# =============================================================================
# SECTION 5: CONNECTING CLAUDE
# =============================================================================
#
# AI: The goal is that their profile loads automatically at the start of every
# Claude session. Walk through each step and confirm before moving on.
#
# =============================================================================

## Step 1: Connect GitHub to Claude.ai

1. Go to claude.ai → Settings → Connected Apps (look for "Connectors")
2. Find GitHub and click Connect
3. Authorize via GitHub OAuth
   - When prompted, select their `[username]-ai-management` repo
   - Grant read and write access (write is needed for Claude to commit back)
4. Confirm the connection shows as active in Claude settings

Known limitation: GitHub MCP may not work on mobile (iPad, iPhone) even after
authorization. If they're primarily mobile users, the Gist fallback below is important.

## Step 2: Set up userPreferences in Claude.ai

This makes the profile load automatically at the start of every session.

1. Go to claude.ai → Settings → Profile (sometimes labeled "User Preferences")
2. Paste the following, replacing the placeholders:

```
Load my AI interaction profile before starting significant work.

Primary source (GitHub):
repo: [github-username]/[username]-ai-management
path: profile/profile-v1.0-full.md

If GitHub is unavailable (e.g., mobile):
Load condensed version from this URL:
[GIST URL — see Step 3]

Before starting significant co-work, load the full profile and announce that you've loaded it.
```

## Step 3: Create a Gist fallback (recommended)

For sessions where GitHub MCP doesn't load:

1. Go to gist.github.com
2. Create a new public Gist
3. Paste in the condensed profile content
4. Save, then click the "Raw" button and copy that URL from the browser
5. Paste that raw URL into the userPreferences block above

This ensures the profile loads reliably on any device.

## Step 4: Test it

Start a fresh Claude conversation and say: "Load my profile."

Claude should retrieve the file from GitHub and confirm it loaded.
If it fails, test the Gist URL directly by pasting it into the message.
Troubleshoot any connector issues before moving on.


# =============================================================================
# SECTION 6: INTEGRATIONS
# =============================================================================
#
# AI: Walk through only the integrations they confirmed in the intake.
# For each one: explain what it enables, walk through setup, test it.
# At the end, ask if there are any other tools they want to connect.
#
# =============================================================================

## Gmail

What it enables:
Claude can search, read, and help draft emails in Gmail. For ongoing task management,
Niles uses a label called `claude_tasks` — emails he wants Claude to action get
tagged with that label. You can do the same, or simply use the integration for
search, summarization, and draft assistance.

Setup:
1. Claude.ai → Connected Apps → Connect Gmail
2. Authorize with the Google account linked to their work Gmail
3. Optional — set up the label system:
   - In Gmail, create a new label called `claude_tasks`
   - When you want Claude to act on an email, apply that label
   - In your Claude session: "Check my Gmail for the claude_tasks label"
4. Test: "Summarize my last 5 emails from [person or domain]"

## Google Drive

What it enables:
Claude can search and read files in Drive — useful for pulling in documents,
deck content, meeting prep, and reference material without manual copying.

Setup:
1. Claude.ai → Connected Apps → Connect Google Drive
2. Authorize with the relevant Google account
3. Test: "Find [document name] in my Drive and summarize it"

Note: Drive access is read-focused. Claude can read, extract, and summarize
but does not write back to Drive.

## Granola

What it enables:
Granola captures meeting transcripts and action items automatically. Claude can
query Granola to pull recent notes, surface follow-ups, and suggest tasks to add
to the dashboard. Most useful at the start of a work session.

Setup:
1. Install Granola (granola.ai) and let it run in the background during meetings
2. Claude.ai → Connected Apps → Connect Granola
3. Authorize the integration
4. Test: "Show me my Granola notes from the last 7 days"
5. At session start: "Check Granola for recent action items"

## Slack

What it enables:
Claude can read and post to Slack. The core use case is a private inbox channel —
drop tasks, notes, and quick captures there throughout the day, and Claude
processes them at the start of your next session.

Setup:
1. Claude.ai → Connected Apps → Connect Slack
2. Authorize with their workspace
3. Create a private Slack channel: `#[firstname]-claude-inbox`
4. Find the channel ID:
   - Open the channel in a browser (not the desktop app)
   - URL format: `app.slack.com/client/[workspace-id]/[CHANNEL-ID]`
   - Copy the channel ID (starts with C followed by letters/numbers)
5. Add the channel name and ID to your profile under integrations
6. Test: "Read my #[firstname]-claude-inbox channel"

## GitHub (as a working integration, beyond profile storage)

What it enables beyond profile storage:
- Claude can commit files directly to your repo (deliverables, session notes, context)
- GitHub becomes the source of truth across multiple AI platforms
- Other LLMs (ChatGPT, Gemini) can read your repo context even if they can't write back

Working convention from Niles's system:
- Claude is the only AI that commits back to your repo
- ChatGPT and Gemini can read context via packaged prompts Claude prepares
- Claude writes session summaries and updated context back after each session

## Vercel / v0

What it enables:
v0 (v0.dev) is Vercel's AI-powered UI builder — describe what you want and it
generates working HTML, React, or Tailwind components. Vercel deploys them live.
Together they're a fast path from "I need a page for this" to a shareable URL.

Claude fits into this workflow on the generation side — it can produce clean HTML
and component code that you paste into v0 or deploy directly from your public repo
(see Section 7).

Setup:
1. Create a v0.dev account — GitHub login works
2. Create a Vercel account at vercel.com — also GitHub login
3. Connect your GitHub account to Vercel so repos deploy with one click
4. Claude.ai → Connected Apps → Connect Vercel (if connector is available)
5. Test: Ask Claude to produce an HTML one-pager, then deploy it via v0 or Vercel

Workflow in practice:
- Claude generates the HTML file and commits it to your public repo
- Vercel picks up the commit and deploys automatically
- You get a live URL within seconds
- Or: paste Claude's output directly into v0.dev and iterate from there

## Other platforms

If they mentioned tools not covered above:
"You mentioned [tool] — do you want to try connecting that too? Let me check
if there's a Claude connector available, and if not, we'll figure out a workaround."

Common ones worth checking at time of session:
- Google Calendar (connector often available)
- Notion (no native Claude connector currently — use copy/paste or Drive export)
- Linear / Asana / Monday.com (check claude.ai connectors)
- Airtable (API workarounds possible if no native connector)
- HubSpot / Salesforce (check current connector availability)


# =============================================================================
# SECTION 7: PUBLIC REPO FOR HTML FILES
# =============================================================================
#
# AI: Walk through this section only if they said they want to host public pages.
#
# =============================================================================

## What this is

Niles hosts lightweight HTML files publicly at a custom subdomain
(dev.nilesheron.com) via GitHub Pages. It's a fast way to share polished
one-pagers, microsites, project dashboards, and portfolio pieces without
needing full web infrastructure.

Claude produces the HTML, commits it to a public repo, and GitHub Pages
serves it at a stable URL — automatically.

## Step 1: Create the public repo

1. On GitHub, create a new repository — this one is **public**
2. Name suggestions: `[username]-pages`, `[username]-public`, or project-specific
3. Initialize with a README

## Step 2: Enable GitHub Pages

1. Repo → Settings → Pages
2. Source: "Deploy from a branch" → `main` branch → `/` (root) or `/docs`
3. Save
4. GitHub provides a URL: `https://[username].github.io/[repo-name]/`
5. Test by visiting the URL — the README should render

## Step 3: Connect a custom domain (optional)

If they have a domain and want something like `work.theirdomain.com`:

1. In their DNS management dashboard, add a CNAME record:
   - Name / Host: the subdomain (e.g., `work` or `dev`)
   - Value / Points to: `[username].github.io`
2. Repo → Settings → Pages → Custom domain: enter the full subdomain
3. Check "Enforce HTTPS" once DNS propagates (usually minutes to an hour)

## Step 4: Add the public repo to their profile

Update the integrations section of their AI profile:
```
  github:
    public_repo: "[github-username]/[public-repo-name]"
    public_url: "https://[custom-domain-or-pages-url]/"
```

This tells Claude exactly where to commit public HTML files going forward.

## Workflow for publishing via Claude

Once set up, the loop is simple:
1. Ask Claude to produce an HTML file (one-pager, dashboard, microsite, etc.)
2. Claude commits it to your public repo
3. GitHub Pages serves it at your URL automatically
4. Share the link


# =============================================================================
# SECTION 8: NEXT STEPS AND KEEPING THE SYSTEM ALIVE
# =============================================================================
#
# AI: Use this to close the session. Keep it brief — they should feel set up,
# not overwhelmed. Run through the checklist together.
#
# =============================================================================

## What you just built

Run through this checklist together before closing:

- [ ] Private GitHub repo created with folder structure in place
- [ ] AI interaction profile v1.0 committed to `profile/profile-v1.0-full.md`
- [ ] Condensed profile committed to `profile/profile-v1.0-condensed.md`
- [ ] Gist fallback URL created and added to userPreferences
- [ ] GitHub connector active in Claude.ai
- [ ] userPreferences updated with profile load instructions
- [ ] Profile load tested — Claude confirms it in a fresh session
- [ ] Integrations connected and tested (list the ones they set up)
- [ ] Public repo with GitHub Pages enabled (if applicable)
- [ ] Custom domain configured (if applicable)

## How to keep it useful

The profile is a living document. Version 1.0 won't be perfect — that's fine.
After a few weeks of working with Claude, you'll notice things that are off:
tone that doesn't sound like you, context that's missing, instructions Claude
consistently ignores. When that happens, open the profile and update it. Commit
the change.

A few habits that keep the system healthy:
- At the end of meaningful sessions, ask Claude to summarize what you worked on
  and commit a note to your context folder
- When you start a new project, add a folder under `reference/[project-name]/`
- When your role or priorities shift, update the profile — a stale profile
  is worse than no profile
- If you want Claude to remember something across sessions, add it to the profile
  rather than re-explaining it each time
- Use your Slack inbox channel or Gmail label to capture things throughout the day;
  process them with Claude at your next session

## Going deeper

Niles is on version 1.8 of his profile after about a year of iteration.
This system has more layers — task management workflows, multi-platform AI routing,
Gemini handoffs for specific task types, agentic workflows — that aren't in scope
for today. If you want to go further, ask Niles. Most of it is already built and
documented in his repo.

## Closing question

Before ending the session, ask:
"Is there anything from today that felt unclear or that you want to revisit?
Any integrations we didn't get to that you want to add?"

Confirm everything is committed and accessible in the repo, then close out.
