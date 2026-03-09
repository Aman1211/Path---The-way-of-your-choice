You are an expert senior mobile game developer and software architect.

Your task is to build the MVP of a decision-based mobile narrative game called:

PATH – The Way of Your Choices

This game simulates a life journey where the player's decisions shape their personality, relationships, reputation, and life outcomes.

The game begins in a rural village and gradually progresses into a town and eventually a modern city.

The central philosophy of the game is:

Every decision shapes your destiny.

The game should feel smooth, interactive, and immersive while remaining lightweight enough to run on low-end Android devices.

---

IMPORTANT PRODUCT GOALS

The game must:

be mobile-first
be built entirely with free tools
run smoothly on low-end devices
have strong replayability
be easily expandable with hundreds of future events

---

TECH STACK (FREE TOOLS ONLY)

Framework:
React Native with Expo

Language:
TypeScript

Navigation:
React Navigation

State Management:
Zustand

Animations:
React Native Reanimated
React Native Gesture Handler

UI Components:
React Native Paper

Local Storage:
AsyncStorage

Audio:
Expo AV

Optional Backend Sync:
Firebase Firestore (free tier)

Deployment:
Expo EAS free tier

Version Control:
Git + GitHub

Development Environment:
Visual Studio Code

---

DEVELOPMENT WORKFLOW (IMPORTANT)

Do NOT generate the entire project at once.

Develop the game step-by-step in the following order:

Step 1:
Create React Native Expo project structure

Step 2:
Create core TypeScript models

Step 3:
Implement Player State system

Step 4:
Implement Relationship system

Step 5:
Build Event Engine

Step 6:
Create UI screens

Step 7:
Add animation system

Step 8:
Add save/load system

Step 9:
Add village event pack

Step 10:
Add Fate Event system

Step 11:
Implement personality ending system

Step 12:
Provide instructions to run and build APK

Each step should produce clean modular code.

---

PROJECT STRUCTURE

src/

components/
Reusable UI components

screens/
MainMenuScreen
EventScreen
StatsScreen
CharactersScreen
JourneyScreen
EndingScreen

engine/
EventEngine.ts
ChoiceEngine.ts
ProgressionEngine.ts

store/
playerStore.ts
relationshipStore.ts
gameStore.ts

data/
events/
characters/

assets/
images/
avatars/
sounds/

types/
utils/
hooks/

---

CORE GAME LOOP

The game loop should follow this flow:

Load next event

Display event card

Show event title and description

Show 3–4 player choices

Player selects choice

Apply stat changes

Update relationships

Save progress

Check for fate event trigger

Load next event

Repeat.

---

PLAYER ATTRIBUTES

Track the following stats:

Compassion
Integrity
Courage
Ambition
Greed
Wisdom
Reputation

PlayerState example:

PlayerState {

compassion: number
integrity: number
courage: number
ambition: number
greed: number
wisdom: number
reputation: number
stage: "village" | "town" | "city"

}

---

RELATIONSHIP SYSTEM

Important characters include:

Village Elder
Childhood Friend
Merchant
Reformer
City Politician

Each relationship has trust score:

-100 to +100

Relationship model:

Relationship {

characterId: string
trustScore: number

}

Choices should modify relationship values.

---

EVENT SYSTEM

All events must be defined in JSON files.

Example format:

{

"id": "hungry_traveler",

"type": "normal",

"stage": "village",

"title": "A Hungry Traveler",

"description": "A tired traveler asks for food.",

"choices": [

{
"text": "Share food",
"effects": { "compassion": 5 }
},

{
"text": "Refuse politely",
"effects": { "integrity": 2 }
},

{
"text": "Ignore him",
"effects": { "greed": 2 }
}

]

}

---

FATE EVENT SYSTEM

Rare events called Fate Events can occur.

Rules:

After each normal event, there is a 10% chance of triggering a fate event.

Fate events dramatically change the story.

Examples:

Wandering Monk
Merchant Betrayal
Hidden Treasure
Political Crisis

Fate events should include:

"type": "fate"

---

GAME PROGRESSION

Stages:

Stage 1: Village
Stage 2: Town
Stage 3: City

Stage progression may depend on:

reputation
event completion
stat thresholds

---

JOURNEY HISTORY SYSTEM

Track player's life timeline.

Example:

Age 16 – Helped a traveler
Age 20 – Started trading
Age 25 – Faced betrayal
Age 32 – Became village leader

Display this in JourneyScreen.

---

PERSONALITY ENDINGS

At game end analyze stats to determine personality result.

Possible endings:

Compassionate Leader
Strategic Visionary
Wealth Seeker
Wise Thinker
Balanced Pathfinder

Example rule:

if compassion > 40 and integrity > 40
Compassionate Leader

if greed > 45
Wealth Seeker

if wisdom > 40
Wise Thinker

---

UI DESIGN

Use card-based event layout.

Design should include:

large readable text
rounded cards
soft color palette
simple clean design

---

ANIMATIONS

Use React Native Reanimated for:

card transitions
button press animation
screen transitions
progress animations

Animations must feel smooth.

---

AUDIO

Use simple sounds:

choice click
event transition
achievement sound

Use Expo AV.

---

SAVE SYSTEM

Use AsyncStorage to store:

player stats
relationships
stage
completed events
journey history

---

PERFORMANCE

Game must run smoothly on low-end Android devices.

Avoid heavy dependencies.

Optimize rendering.

---

VILLAGE STORYLINE EVENT PACK (20 EVENTS)

Include the following initial village events:

Lost Coin
Hungry Traveler
Village Water Problem
Childhood Friend Trouble
Merchant's First Offer
Village Festival
Lost Child
Suspicious Trader
Farmer's Request
Temple Donation
Village Argument
Night Watch
Strange Stranger
Helping the Elder
Broken Bridge
Merchant Dispute
Opportunity in Town
Village Leadership Test
Harvest Celebration
The Big Decision (leads to Town stage)

Each event must include stat effects and relationship effects.

---

OUTPUT REQUIRED

Provide:

Complete React Native project
TypeScript models
Event Engine implementation
Relationship system
Sample JSON events
UI components
Animation examples
Instructions to run using Expo
Instructions to build APK using Expo EAS

---

IMPORTANT

The code must be:

clean
well structured
well commented
easy to expand with hundreds of events later.

The project should serve as a scalable foundation for a narrative decision game.
