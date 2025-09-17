## Weekend Planner

A chat-based weekend trip planner that helps you decide where to go without endless scrolling. Unlike generic SEO-heavy results, the goal is to surface real traveler feedback (communities, reviews, trip reports) and synthesize weather, crowd levels, and cost into a concise plan.

### Why
- Tired of digging through blogs and listicles.
- Want signal from real users (Reddit threads, Google Maps reviews, Trip reports) over SEO.
- One place to compare destinations by vibe, crowd, weather, and cost.

## Features I'm planning to build (current and planned)
- Current
  - Simple agent scaffold using tools for: places suggestions (mock), weather (mock), crowd levels (mock), and cost estimates (mock).
  - Jupyter notebook prototype (`app_test.ipynb`).
- Planned
  - Real data sources:
    - Reddit search (r/travel, r/india, city subreddits) via Pushshift/Reddit API or SERP API.
    - Google Maps reviews (via Places API or a compliant SERP provider).
    - Weather (Open-Meteo or OpenWeather).
    - Crowd/seasonality signals (Google Popular Times proxy, events calendars, historical trends).
  - Ranking/summarization that quotes real user feedback.
  - Budget and vibe filters (adventure/relax/foodie/etc.).
  - Shareable itineraries with packing checklist.
