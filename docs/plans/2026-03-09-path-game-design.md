# PATH — The Way of Your Choices: MVP Design

## Overview
Decision-based mobile narrative game where player choices shape personality, relationships, reputation, and life outcomes. Begins in a rural village, progresses through town to city.

## Tech Stack
- React Native + Expo (TypeScript)
- Zustand (state), React Navigation (nav), React Native Paper (UI)
- React Native Reanimated + Gesture Handler (animations)
- AsyncStorage + Firebase Firestore (save/sync)
- Expo AV (audio)

## Data Models

### PlayerState
```typescript
{
  compassion: number       // 0-100
  integrity: number
  courage: number
  ambition: number
  greed: number
  wisdom: number
  reputation: number
  stage: "village" | "town" | "city"
  age: number              // starts at 16
  completedEvents: string[]
  currentEventIndex: number
}
```

### Relationship
```typescript
{
  characterId: string
  name: string
  trustScore: number       // -100 to +100
  avatar?: string
}
```

### GameEvent
```typescript
{
  id: string
  type: "normal" | "fate"
  stage: "village" | "town" | "city"
  title: string
  description: string
  choices: Choice[]
  minAge?: number
}
```

### Choice
```typescript
{
  text: string
  effects: Partial<PlayerStats>
  relationshipEffects?: { characterId: string, change: number }[]
  journalEntry?: string
}
```

## Color Theme — Earthy/Warm
| Token | Value | Use |
|-------|-------|-----|
| primary | #8B6914 | Headers, CTAs |
| secondary | #2D5016 | Accents, positive |
| background | #FFF8EE | Screen backgrounds |
| surface | #FFFFFF | Cards |
| text | #3E2723 | Body text |
| danger | #B71C1C | Negative effects |
| accent | #E65100 | Highlights |

Stage accents: Village (greens/browns), Town (golds/ochres), City (blues/grays)

## Screens
1. MainMenuScreen — New Game / Continue / About
2. EventScreen — Core gameplay loop (card-based)
3. StatsScreen — Player attribute bars
4. CharactersScreen — Relationship list with trust scores
5. JourneyScreen — Life timeline
6. EndingScreen — Personality result

## Characters
| Character | Starts at | Role |
|-----------|-----------|------|
| Village Elder | Village | Wisdom mentor |
| Childhood Friend | Village | Loyalty/trust |
| Merchant | Village→Town | Ambition/greed |
| Reformer | Town | Integrity/courage |
| City Politician | City | Power/reputation |

## Firebase Integration
- Anonymous auth, no sign-up
- Save to `users/{anonymousId}/saves/{slotId}`
- Fallback to AsyncStorage-only if offline

## Personality Endings
- Compassionate Leader: compassion > 40 && integrity > 40
- Strategic Visionary: ambition > 40 && courage > 35
- Wealth Seeker: greed > 45
- Wise Thinker: wisdom > 40
- Balanced Pathfinder: all stats within 15-35 range

## Build Plan — 5 Phases with Parallel Agents
Phase 1: Foundation (sequential) — scaffolding, types, stores
Phase 2: Core (3 parallel agents) — engines, UI, event data
Phase 3: Polish (3 parallel agents) — animations, save system, fate events
Phase 4: Integration (sequential) — endings, wiring, testing
Phase 5: Final — build instructions
