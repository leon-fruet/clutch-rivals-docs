# Clutch Rivals – Competitive Valorant Tournament Platform

**Clutch Rivals** is a full-featured, community-driven tournament platform built specifically for Valorant. It provides end-to-end tournament management — from player registration and team formation to bracket generation, match scheduling, live veto overlays, and post-match statistics.

**Live:** [https://www.clutchrivals.com](https://www.clutchrivals.com)

<!-- SCREENSHOT_01: Landing Page Hero
     Pfad: / (Homepage)
     Zeige: Vollständige Hero-Section mit Logo, Headline, CTA-Buttons und dark UI Design.
     Breite: Full-width Browser-Screenshot (1440px)
-->
![Landing Page](docs/screenshots/SCREENSHOT_01_landing-hero.png)

---

## Table of Contents

1. [Platform Overview](#platform-overview)
2. [Tech Stack](#tech-stack)
3. [Core Features](#core-features)
4. [User Flows](#user-flows)
   - [Player Registration & Onboarding](#1-player-registration--onboarding)
   - [Team Creation & Roster Management](#2-team-creation--roster-management)
   - [Tournament Registration](#3-tournament-registration)
   - [Tournament Lifecycle (Admin)](#4-tournament-lifecycle-admin)
   - [Match Scheduling](#5-match-scheduling)
   - [Map Veto System & Broadcast Overlay](#6-map-veto-system--broadcast-overlay)
   - [Match Reporting & Verification](#7-match-reporting--verification)
   - [Statistics & Leaderboards](#8-statistics--leaderboards)
   - [Notification System](#9-notification-system)
5. [Tournament Formats](#tournament-formats)
6. [Points Cap System](#points-cap-system)
7. [Admin Dashboard](#admin-dashboard)
8. [Page Overview](#page-overview)
9. [Data Model](#data-model)
10. [Local Development](#local-development)

---

## Platform Overview

Clutch Rivals was designed with three core principles:

- **Competitive Integrity** — A points-cap system ensures fair matchmaking by preventing stacking of high-ranked players on a single team. Every match result is admin-verified before standings are updated.
- **Operational Clarity** — Clear workflows for captains (scheduling, veto, reporting) and admins (verification, bracket management) keep tournaments running smoothly with minimal friction.
- **Broadcast Readiness** — A dedicated OBS-compatible veto overlay allows tournament organizers to stream the map selection process live.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router, Server Components) |
| Language | TypeScript 5 |
| Styling | Tailwind CSS 4 |
| Database | PostgreSQL |
| ORM | Prisma 7 |
| Authentication | NextAuth.js 4 (Discord OAuth) |
| File Storage | Vercel Blob |
| Hosting | Vercel |
| Icons | Font Awesome |
| Testing | Playwright |

---

## Core Features

| Feature | Description |
|---|---|
| Discord OAuth | One-click login via Discord — no separate account needed |
| Player Onboarding | Guided registration with Tracker.gg profile linking and admin approval |
| Team Management | Create teams, manage rosters, handle join requests, track points |
| Points Cap System | Prevents skill stacking by capping team point totals based on Tracker.gg stats |
| Tournament Lifecycle | Full tournament management from creation to completion with status transitions |
| Group Phase | Round-robin group stages with automatic match generation and standings |
| Bracket System | Single Elimination and Double Elimination (Upper/Lower Bracket + Grand Final) |
| Best-of Formats | Configurable BO1, BO2, BO3, BO5 per tournament phase |
| Match Scheduling | Captain-to-captain proposal/accept workflow with admin approval |
| Map Veto | Structured map ban/pick system with configurable rulesets |
| OBS Veto Overlay | Transparent broadcast overlay for live-streaming the veto process |
| Match Reporting | Captains submit results with Tracker.gg match links |
| Admin Verification | Admins verify results, enter per-map statistics, and manage bracket progression |
| Multi-Map Stats | Per-map player statistics (K/D/A, ACS, ADR) displayed in tabbed interface |
| Substitute Management | Register substitute players for individual matches |
| Season Results | MVP awards, top player leaderboards, agent/map statistics |
| Notification System | Real-time notifications for all key events (scheduling, approvals, results) |
| Profile System | Player profiles with match history, season stats, and team memberships |

---

## User Flows

### 1. Player Registration & Onboarding

The registration process ensures every player is verified before participating.

```
Player visits site
    └─> Login with Discord (OAuth)
        └─> Redirect to Onboarding (/onboarding)
            ├─ Step 1: Select player type (Player / Substitute / Both)
            ├─ Step 2: Link Tracker.gg profile URL
            └─ Step 3: Review & submit registration
                └─> Status: PENDING
                    └─> Admin reviews Tracker.gg stats
                        ├─ APPROVED (points assigned based on skill level)
                        ├─ REJECTED (with reason)
                        └─ WAITLISTED (for later review)
```

**Why Tracker.gg?** Tracker.gg provides publicly accessible competitive statistics (rank, ACS, KDA) that admins use to assign point values. This is the foundation of the points cap fairness system.

<!-- SCREENSHOT_02: Onboarding Flow
     Pfad: /onboarding
     Zeige: Multi-Step Formular mit Fortschrittsanzeige (Step 1, 2 oder 3 sichtbar).
     Ideal: Step 2 (Tracker.gg URL Eingabe) — zeigt das Eingabefeld und die URL-Validierung.
-->
![Onboarding](docs/screenshots/SCREENSHOT_02_onboarding.png)

---

### 2. Team Creation & Roster Management

Once approved, players can form teams of 5.

```
Approved Player
    ├─> Create Team (/team/create)
    │   ├─ Set team name and tag
    │   ├─ Upload team logo
    │   └─ Player becomes Captain automatically
    │
    └─> OR Browse & Join Team (/team/browse)
        └─ Send join request to team
            └─> Captain reviews request
                ├─ Accept (checks points cap compliance)
                └─ Reject
```

**Captain Responsibilities:**
- Manage roster and join requests
- Register team for tournaments
- Propose match schedules
- Perform map veto
- Report match results

**Roster Rules:**
- Each team requires exactly 5 members
- Each member contributes their assigned points to the team total
- Team total must not exceed the tournament's points cap
- Captains can transfer captaincy to another member

<!-- SCREENSHOT_03: Team Detail Page (Captain View)
     Pfad: /team/[slug] (als eingeloggter Captain)
     Zeige: Team-Logo, Name, Tag, Roster-Liste mit Punkten pro Spieler,
     Points-Cap-Fortschrittsbalken, und Join-Request-Bereich.
-->
![Team Detail](docs/screenshots/SCREENSHOT_03_team-detail.png)

<!-- SCREENSHOT_04: Team Browse Page
     Pfad: /team/browse
     Zeige: Liste von Teams mit offenen Plätzen, Suchfeld, Team-Karten
     mit Logo, Name, Mitgliederanzahl und "Beitreten"-Button.
-->
![Team Browse](docs/screenshots/SCREENSHOT_04_team-browse.png)

---

### 3. Tournament Registration

Team registration is a two-stage process to ensure fair and complete rosters.

```
Stage 1 — Player Registration (each player individually)
    └─> Onboarding flow (see above)
    └─> Admin assigns point value

Stage 2 — Team Registration (captain submits team)
    Prerequisites:
    ├─ All 5 members have approved player registrations
    ├─ Team has logo and tag set
    └─ Team total points ≤ tournament points cap

    Captain clicks "Register Team" on tournament page
        └─> Status: PENDING
            └─> Admin reviews roster & point total
                ├─ APPROVED — Team is entered into tournament
                └─ REJECTED — Captain notified with reason
```

<!-- SCREENSHOT_05: Tournament Overview Page
     Pfad: /tournaments/[slug] (Tab: Übersicht)
     Zeige: Tournament-Banner, Name, Status-Badge, Best-of Format Info,
     registrierte Teams, und Turnier-Details (Datum, Points Cap, Format).
-->
![Tournament Overview](docs/screenshots/SCREENSHOT_05_tournament-overview.png)

---

### 4. Tournament Lifecycle (Admin)

Admins manage the full tournament lifecycle through a series of status transitions.

```
DRAFT
  └─> UPCOMING (tournament announced, visible to players)
      └─> REGISTRATION_OPEN (players and teams can register)
          └─> LOCKED (registration closed, rosters finalized)
              └─> IN_PROGRESS
                  │
                  ├─ Generate Groups (round-robin matches created automatically)
                  │   └─ Group matches played & verified
                  │       └─ Top teams qualify for playoffs
                  │
                  ├─ Generate Playoffs (bracket created from group results)
                  │   ├─ Single Elimination: direct knockout bracket
                  │   └─ Double Elimination: Upper Bracket + Lower Bracket + Grand Final
                  │
                  └─ All matches completed & verified
                      └─> COMPLETED (season results calculated)
```

**Configurable per tournament:**
- Tournament format (Single / Double Elimination)
- Points cap (e.g., 450 total points per team)
- Maximum teams
- Group size and teams qualifying per group
- Best-of format per phase (Groups: BO2, Playoffs: BO3, Finals: BO5)
- Start/end dates
- Custom rules and banner image

<!-- SCREENSHOT_06: Admin Tournament Edit Page
     Pfad: /admin/tournaments/[id]
     Zeige: Tournament-Bearbeitungsformular mit Status-Dropdown,
     Format-Auswahl (Single/Double Elim), Best-of Einstellungen,
     Points Cap, und die Buttons "Gruppen generieren" / "Playoffs generieren".
-->
![Admin Tournament Edit](docs/screenshots/SCREENSHOT_06_admin-tournament-edit.png)

<!-- SCREENSHOT_07: Group Standings
     Pfad: /tournaments/[slug] (Tab: Gruppen)
     Zeige: Gruppentabellen mit Team-Logos, W/L Record,
     Rundendifferenz und Punkten. Mehrere Gruppen sichtbar.
-->
![Group Standings](docs/screenshots/SCREENSHOT_07_group-standings.png)

<!-- SCREENSHOT_08: Tournament Bracket
     Pfad: /tournaments/[slug] (Tab: Bracket)
     Zeige: Bracket-Ansicht (idealerweise Double Elimination mit
     Upper Bracket, Lower Bracket und Grand Final sichtbar).
     Teams mit Logos, Scores und Verbindungslinien.
-->
![Tournament Bracket](docs/screenshots/SCREENSHOT_08_bracket.png)

---

### 5. Match Scheduling

Captains negotiate match times through a structured proposal system.

```
Match created (status: PENDING)
    └─> Captain A proposes date & time
        └─> Status: PROPOSED
            └─> Captain B receives notification
                ├─ Accept → Status: ACCEPTED
                │   └─> Admin approves → Status: APPROVED (match scheduled)
                └─ Reject → Status: REJECTED
                    └─> Either captain can propose a new time
```

**Key details:**
- Only captains of the participating teams can propose/respond
- Proposed times must be in the future
- Both team captains and admins are notified at each step
- Admin final approval ensures no scheduling conflicts

<!-- SCREENSHOT_09: Match Scheduling Form
     Pfad: /match/[id] (als Captain, Match im Status PENDING)
     Zeige: Das Scheduling-Formular mit Datum/Uhrzeit-Eingabe
     und "Vorschlagen"-Button. Status "Ausstehend" im Header sichtbar.
-->
![Match Scheduling](docs/screenshots/SCREENSHOT_09_match-scheduling.png)

---

### 6. Map Veto System & Broadcast Overlay

The veto system provides a structured map selection process used before each match.

**BO1 Ruleset:**
```
1. Team A bans a map
2. Team B bans a map
3. Team A bans a map
4. Team B bans a map
5. Team A bans a map
6. Team B bans a map
7. Remaining map is played — Higher seed picks side (Attack/Defense)
```

**BO3 Ruleset:**
```
1. Team A bans a map
2. Team B bans a map
3. Team A picks a map — Team B picks side
4. Team B picks a map — Team A picks side
5. Team A bans a map
6. Team B bans a map
7. Remaining map is decider — Higher seed picks side
```

**Broadcast Overlay** (`/overlay/veto/[matchId]`):
- Transparent background, designed for OBS integration
- Shows real-time veto progress (bans, picks, side selections)
- Minimal, clean design suitable for tournament streams

<!-- SCREENSHOT_10: OBS Veto Overlay
     Pfad: /overlay/veto/[matchId]
     Zeige: Transparentes Overlay mit Map-Bans/Picks,
     Team-Namen und aktuellem Veto-Schritt.
     Ideal: Während eines laufenden Veto-Prozesses.
-->
![Veto Overlay](docs/screenshots/SCREENSHOT_10_veto-overlay.png)

---

### 7. Match Reporting & Verification

A two-step process ensures result accuracy.

```
Match played
    └─> Captain reports result (/match/[id])
        ├─ Enter match score (e.g., 2-1)
        ├─ Provide Tracker.gg match URL
        └─ Submit → Status: COMPLETED, Verification: UNVERIFIED
            └─> Admin notification
                └─> Admin reviews (/admin/matches/[id])
                    ├─ Enter per-map details:
                    │   ├─ Map name (e.g., Ascent, Bind, Haven)
                    │   ├─ Round scores per team
                    │   ├─ Tracker.gg URL per map
                    │   └─ Per-player stats (Kills, Deaths, Assists, ACS, ADR)
                    ├─ Manage substitutes (if any players were subbed)
                    │
                    ├─ APPROVE → Standings updated, bracket advances
                    │   ├─ Group phase: wins, losses, round differential updated
                    │   ├─ Single Elim: winner advances to next round
                    │   └─ Double Elim: winner advances, loser drops to Lower Bracket
                    │
                    └─ REJECT → Match can be re-reported
```

**Per-map statistics tracked:**
- Kills, Deaths, Assists
- ACS (Average Combat Score)
- ADR (Average Damage per Round)
- Agent played
- Displayed in tabbed interface per map on the public match page

<!-- SCREENSHOT_11: Match Detail Page (Completed)
     Pfad: /match/[id] (abgeschlossenes BO3 Match)
     Zeige: Match-Header mit Team-Logos, Gesamtscore (z.B. 2-1),
     BO3-Badge und Status "Abgeschlossen".
-->
![Match Detail Header](docs/screenshots/SCREENSHOT_11_match-detail-header.png)

<!-- SCREENSHOT_12: Per-Map Stats Tabs
     Pfad: /match/[id] (abgeschlossenes Match, nach unten scrollen)
     Zeige: Tabbed Interface mit Map-Tabs (z.B. Map 1, Map 2, Map 3),
     Map-Banner mit Splash-Image, Rundenscore pro Team,
     und die Spieler-Statistik-Tabelle (K/D/A, ACS, ADR, Agent-Icon).
-->
![Per-Map Stats](docs/screenshots/SCREENSHOT_12_per-map-stats.png)

<!-- SCREENSHOT_13: Admin Match Verification
     Pfad: /admin/matches/[id]
     Zeige: Admin-Verifizierungsansicht mit Map-Eingabefeldern
     (Map-Name, Scores, Tracker URL), Per-Player Stats Eingabe,
     und die Approve/Reject Buttons.
-->
![Admin Match Verification](docs/screenshots/SCREENSHOT_13_admin-match-verification.png)

---

### 8. Statistics & Leaderboards

After tournament completion, comprehensive statistics are calculated and displayed.

**Season Results include:**
- **Tournament Winner** — Winning team banner with logo
- **Season MVP** — Top-performing player with key stats
- **Top Players Leaderboard** — Ranked table with Avg ACS, KDA, Avg ADR, total kills, most-played agent
- **Agent Statistics** — Most picked agents with pick rates
- **Map Statistics** — Most played maps with play counts

**Player Profiles show:**
- Current tournament participation
- Match history with results
- Season-by-season performance history
- Team memberships (current and past)
- Personal statistics

<!-- SCREENSHOT_14: Season Results (Stats Tab)
     Pfad: /tournaments/[slug] (Tab: Stats, abgeschlossenes Turnier)
     Zeige: Winner-Banner, MVP-Karte, Top-Players Leaderboard-Tabelle
     mit Rang, Spielername, Team, ACS, KDA, ADR.
-->
![Season Results](docs/screenshots/SCREENSHOT_14_season-results.png)

<!-- SCREENSHOT_15: Player Profile
     Pfad: /profile (eigenes Profil) oder /profile/[id]
     Zeige: Profil-Header mit Discord-Avatar, Riot-ID, Rolle-Badge,
     Team-Zugehörigkeit, Quick-Stats (Punkte, Completion),
     Match-History und Season-History Sections.
-->
![Player Profile](docs/screenshots/SCREENSHOT_15_player-profile.png)

---

### 9. Notification System

Real-time notifications keep all participants informed throughout the tournament.

| Event | Recipients |
|---|---|
| Player registration submitted | All admins |
| Player approved/rejected | Player |
| Team registration submitted | All admins |
| Team approved/rejected | Team captain |
| Join request received | Team captain |
| Join request accepted/rejected | Requesting player |
| Match schedule proposed | Opposing captain |
| Schedule accepted | Admins |
| Schedule rejected | Proposing captain |
| Match verified | Both captains |

**Technical details:**
- Notification bell in header with unread count badge
- Polling every 30 seconds (pauses when tab is hidden)
- Color-coded by notification type
- Click-through links to relevant pages
- Mark as read / mark all read / delete all

<!-- SCREENSHOT_16: Notification Bell Dropdown
     Pfad: Beliebige Seite (Header rechts oben)
     Zeige: Notification-Bell mit rotem Unread-Count Badge,
     aufgeklapptes Dropdown mit verschiedenen Notification-Typen
     (farbcodiert: grün für Approval, gelb für Pending, etc.).
-->
![Notifications](docs/screenshots/SCREENSHOT_16_notifications.png)

---

## Tournament Formats

### Single Elimination

Standard knockout bracket. One loss and you're out.

```
Quarterfinal → Semifinal → Final
```

### Double Elimination

Players get a second chance through the Lower Bracket.

```
Upper Bracket:  UB Round 1 → UB Semifinal → UB Final
                    ↓ (losers)       ↓              ↓
Lower Bracket:  LB Round 1  →  LB Round 2  → LB Final
                                                    ↓
                                              Grand Final
```

- Losing in the Upper Bracket drops a team to the Lower Bracket
- Losing in the Lower Bracket eliminates a team
- The Grand Final is between the Upper Bracket winner and the Lower Bracket winner

<!-- SCREENSHOT_17: Double Elimination Bracket (Full View)
     Pfad: /tournaments/[slug] (Tab: Bracket, Double Elimination Turnier)
     Zeige: Vollständige Bracket-Ansicht mit klar erkennbarem
     Upper Bracket (oben), Lower Bracket (unten) und Grand Final.
     Teams mit Logos und Scores in den Bracket-Nodes.
-->
![Double Elimination Bracket](docs/screenshots/SCREENSHOT_17_double-elim-bracket.png)

---

## Points Cap System

The points cap system is the core competitive integrity mechanism.

**How it works:**
1. Each player's Tracker.gg profile is reviewed by admins during registration
2. Admins assign a **point value** (e.g., 0–200) based on competitive rank and performance stats
3. Each team's **total points** is the sum of all 5 members' point values
4. The tournament defines a **points cap** (e.g., 450)
5. A team cannot register if their total exceeds the cap

**Purpose:** Prevents high-ranked players from forming super-teams. Forces teams to balance their roster with a mix of skill levels, creating more competitive and fair matches.

**Example:**
- Points cap: 450
- Player A: 120 pts, Player B: 100 pts, Player C: 90 pts, Player D: 80 pts, Player E: 60 pts
- Team total: 450 pts — eligible
- If Player E (60 pts) is replaced by Player F (80 pts) → 470 pts — exceeds cap, not eligible

<!-- SCREENSHOT_18: Points Cap in Team Detail
     Pfad: /team/[slug]
     Zeige: Points-Cap-Fortschrittsbalken im Team-Detail,
     einzelne Spieler mit ihren Punktwerten,
     und die Gesamtsumme vs. erlaubtes Cap.
-->
![Points Cap](docs/screenshots/SCREENSHOT_18_points-cap.png)

---

## Admin Dashboard

The admin panel (`/admin`) provides full control over the platform.

| Page | Capabilities |
|---|---|
| **Dashboard** | Overview stats, quick-access cards |
| **Tournaments** | Create, edit, manage status transitions, upload banners, generate groups and playoffs. Filters: search, status, format |
| **Matches** | View all matches, verify results, enter per-map stats, manage substitutes. Filters: search (team), season, match status, schedule status, verification status |
| **Teams** | View rosters, remove members, transfer captaincy, disband teams. Filters: search (team/tag/captain), season |
| **Users** | Manage roles, view team memberships, delete accounts. Filters: search, role, team |
| **Player Registrations** | Approve/reject players, assign points, review Tracker.gg. Filters: search (player/Riot ID), season, player type, status |
| **Team Registrations** | Approve/reject team entries, review rosters and point totals. Filters: search (team/tag/captain), season, status |

<!-- SCREENSHOT_19: Admin Dashboard Overview
     Pfad: /admin
     Zeige: Dashboard mit Statistik-Karten (Spieler, Teams, Turniere, Matches),
     Quick-Access Links zu allen Admin-Bereichen.
-->
![Admin Dashboard](docs/screenshots/SCREENSHOT_19_admin-dashboard.png)

<!-- SCREENSHOT_20: Admin Matches List (with Filters)
     Pfad: /admin/matches
     Zeige: Match-Liste mit aktiven Filtern (Suchfeld, Season-Dropdown,
     Status-Filter, Scheduling-Filter), Verification-Tabs
     (Alle/Unverifiziert/Bestätigt/Abgelehnt) und Match-Karten.
-->
![Admin Matches](docs/screenshots/SCREENSHOT_20_admin-matches.png)

<!-- SCREENSHOT_21: Admin Player Registrations
     Pfad: /admin/registrations
     Zeige: Spieler-Registrierungsliste mit Suchfeld, Season-Filter,
     Spielertyp-Filter, Status-Tabs, Spieler-Karten mit Avatar,
     Tracker-Link, Punkte-Eingabe und Approve/Reject Buttons.
-->
![Admin Registrations](docs/screenshots/SCREENSHOT_21_admin-registrations.png)

---

## Page Overview

### Public Pages

| Route | Description |
|---|---|
| `/` | Landing page — tournament overview, platform features, how it works |
| `/login` | Discord OAuth login |
| `/onboarding` | Multi-step player registration and Tracker.gg linking |
| `/tournaments` | Browse active and completed tournaments |
| `/tournaments/[slug]` | Tournament detail — tabs: Overview, Groups, Bracket, Schedule, Stats |
| `/team` | Team dashboard (own team) or create/browse prompt |
| `/team/create` | Quick team creation form |
| `/team/browse` | Browse teams with open roster slots, send join requests |
| `/team/[slug]` | Team detail — roster, points, join requests (captain view) |
| `/match/[id]` | Match detail — scores, per-map stats (tabbed), scheduling form, report form |
| `/profile` | Own profile — stats, match history, teams, season history |
| `/profile/[id]` | Public player profile |
| `/profile/settings` | Account settings — Tracker.gg link, notifications, account deletion |
| `/rules` | Tournament rules and format documentation |
| `/contact` | Contact information and social links |
| `/overlay/veto/[matchId]` | OBS broadcast overlay for map veto |

### Admin Pages

| Route | Description |
|---|---|
| `/admin` | Admin dashboard with stats overview |
| `/admin/tournaments` | Tournament management |
| `/admin/tournaments/[id]` | Edit tournament, generate groups/playoffs |
| `/admin/matches` | Match list with verification workflow |
| `/admin/matches/[id]` | Match verification, stats entry, substitute management |
| `/admin/teams` | Team management |
| `/admin/users` | User management |
| `/admin/registrations` | Player registration approval |
| `/admin/tournament-registrations` | Team registration approval |

---

## Data Model

### Core Entities

```
User
├── discordId, discordUsername, email, image
├── riotGameName, riotTagline, trackerUrl
├── role: USER | ADMIN
├── teams: TeamMember[]
├── playerRegistrations: PlayerRegistration[]
└── notifications: Notification[]

Team
├── name, tag, slug, logoUrl
├── captainId → User
├── totalPoints
├── members: TeamMember[] (max 5)
├── joinRequests: TeamJoinRequest[]
└── registrations: TournamentRegistration[]

Tournament
├── name, slug, description, rules
├── status: DRAFT | UPCOMING | REGISTRATION_OPEN | LOCKED | IN_PROGRESS | COMPLETED
├── format: SINGLE_ELIMINATION | DOUBLE_ELIMINATION
├── teamPointsCap, maxTeams
├── bestOfGroup, bestOfPlayoff, bestOfFinal
├── groups: Group[] → GroupTeam[]
├── brackets: Bracket[]
├── matches: Match[]
└── registrations: TournamentRegistration[], PlayerRegistration[]

Match
├── teamA, teamB → Team
├── scoreA, scoreB, winnerTeam
├── status: PENDING | VETO | LIVE | COMPLETED
├── phase: GROUP | PLAYOFF | UPPER_BRACKET | LOWER_BRACKET | GRAND_FINAL
├── bestOf, round
├── scheduleStatus: NONE | PROPOSED | ACCEPTED | REJECTED | APPROVED
├── verificationStatus: UNVERIFIED | APPROVED | REJECTED
├── games: MatchGame[] (per-map data)
├── substitutes: MatchSubstitute[]
└── vetoSeries: VetoSeries → VetoAction[]

MatchGame
├── gameNumber, mapName
├── scoreA, scoreB
├── trackerUrl
└── playerStats: MatchGamePlayerStats[] (K/D/A, ACS, ADR per player per map)
```

---

## Local Development

### Prerequisites

- Node.js 18+
- PostgreSQL database
- Discord Application (for OAuth)

### Setup

1. **Install dependencies**

```bash
npm install
```

2. **Configure environment**

Create a `.env` file with:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/clutchrivals"
DISCORD_CLIENT_ID="your-discord-client-id"
DISCORD_CLIENT_SECRET="your-discord-client-secret"
NEXTAUTH_SECRET="random-secret-string"
NEXTAUTH_URL="http://localhost:3000"
```

3. **Initialize database**

```bash
npx prisma migrate dev
npx prisma generate
```

4. **Run the development server**

```bash
npm run dev
```

The app is available at `http://localhost:3000`.

---

## License

This project is proprietary. All rights reserved.

---

**Built with care for the Valorant community by Clutch Rivals.**
