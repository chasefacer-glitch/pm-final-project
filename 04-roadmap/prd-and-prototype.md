# A2 — Why You'll Love This Label, Simplified PRD (StreamLine)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Tom, The Lapsed Cinephile (UXR-04): a discerning film lover who cancelled StreamLine because it felt like "a warehouse"

## 1. The Big Picture
- **Vision:** To end the "warehouse" feeling by giving every Spotlight pick a curator's reason to watch it.
- **Press release:** StreamLine introduces "Why You'll Love This," a new Spotlight feature that gives users a short, relevant explanation of why a movie is worth watching.

Instead of a row of sequels picked by an algorithm, every Spotlight film comes with a short note from a StreamLine curator saying why it's worth your evening, so viewers know a person chose it, not a genre filter.
- **Success metric:** Month-one retention for new Wanderers who see Spotlight vs a test group (prototype proxy: browse-to-play)
- **Guardrail:** Power User sessions per week (4.8) can't drop more than 5%.

## 2. The Details
### User stories
- As a discerning film lover, I want to know why a curator picked a movie so that I trust it's worth my evening.
- As a lapsed subscriber, I want a few hand-picked films instead of genre-based rows so that StreamLine stops feeling like a warehouse.
### Screens to build
- 1. Home: Spotlight collection featuring movie cards with “Why You'll Love This” labels.
- 2. Movie details: Movie poster, description, recommendation label, genre, runtime and Play button.
- 3. Now playing: Confirmation screen showing the selected movie and a Back to Home button.
### Functional requirements
- Display eight movie cards within the Spotlight collection.
- Show a recommendation label on every Spotlight movie card.
- Limit each label to 20 words or fewer.
- Allow users to select any movie card to view its details.
- Display the same recommendation label on the movie detail screen.
- Allow users to select Play and reach the Now Playing screen.
- Allow users to return to the homepage.
### Smart behaviors (Situation → Outcome)
- If a user selects a movie card → open its detail screen.
- If a user selects Play → display the Now Playing screen and log a play event.
- If a user returns to the homepage → preserve their previous browsing position.
- If a recommendation label is missing → hide the label rather than display empty text.
### Technical constraints
- Use React and useState only. Use eight sample movies with prewritten, curator-style labels. No external APIs, database, backend, user accounts, live AI recommendations or actual video playback.
- Scope decision: We're simulating the labels and playback for this prototype, not building a recommendation engine. Month-one retention can't be measured in a prototype, so we log play events as the proxy.

## 3. The Logistics
### Features out
- Algorithmic personalized labels, new AI recommendation engine, labels across the full catalog, user ratings and reviews, multiple language support, and actual video playback.
### Edge cases & safety guard
- If a label is missing, hide it. If a movie poster fails to load, display a fallback image. Never display misleading recommendations, inaccurate movie information or empty labels.
### Decision log
- 1. Use curator-written labels instead of building an AI recommendation engine. It cuts engineering effort and avoids the algorithm Tom stopped trusting.
- 2. Limit the prototype to eight Spotlight movies instead of the entire catalog to protect the three-week sprint.
### Evals
- Accuracy: 100% of labels accurately describe their movies.
- Time-on-task: At least 80% of testers select a movie and reach the Now Playing screen within two minutes.
- Safety: Zero misleading recommendations or empty labels displayed during testing.

## MoSCoW scope
- **Must:** Curator-written explanation (20 words or fewer) of why a movie is worth watching.; Labels displayed on Spotlight movie cards.; Log a play event for every Play tap (browse-to-play tracking).
- **Should:** Curator attribution on each label (e.g., "Picked by…").; Ability to update or correct inaccurate labels.
- **Could:** Mood-based recommendation labels.; Visual enhancements such as icons or animations.
- **Won't (now):** Labels personalized by viewing history (algorithmic).; A new AI recommendation engine.; Labels across the entire StreamLine catalog.; User ratings and reviews.; Multiple language support.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.

**Prototype:**
- Lovable: https://why-youll-love-movies.lovable.app
