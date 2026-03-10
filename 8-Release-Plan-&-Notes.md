# Changelog — paw-match-app

---

## v1.0.0 — 2026-03-10

### Favorites
- Added favorites tab to the main navigation
- Users can now add and remove pets from favorites on the `/browse-pets` page

### Alpha Release
- Pets now support real uploaded photos with a fallback default image when none is provided
- Pet browsing updated to a paginated all-pets view
- Shelter profile page redesigned with clearer sections for account info and pet management
- Shelter admins can now manage pet adoption statuses directly from the profile area
- Shelter follow/unfollow works correctly across the app
- Feed cleaned up with working pet links, better follow behavior, and fixes for null display values
- Pet detail pages now show a loading indicator while images are loading
- Navbar simplified and role-based: regular users see browsing/search, shelter admins see an Admin badge
- Added "Fill random" option to shelter and pet creation forms for faster testing

### Tests
- Added auth tests for shelter management (role checks, delete)
- Added auth tests for pet management (auth required, adopters cannot manage pets)
- Added auth tests for favorites (auth required, adopter-only)

---

## v0.6.0 — 2026-03-06

### Pet Browsing
- Added pet finder page for filtering pets by specs
- Added browse-all-pets page for adopters
- Updated browse shelters page with follow/unfollow support
- Implemented Browse All Pets page with grid, details, and table views
- Added dynamic `/pets/:id` route for pet detail pages

### Activity Feed
- Feed events now emit when a pet is created, adoption status changes, or a shelter post is published
- Added integration tests for all four feed event triggers
- Fixed feed page refresh to reload data without a full page reload
- Fixed seed data to use correct event type names

---

## v0.5.0 — 2026-03-01

- Added confirm password field on the registration page
- Updated landing page
- Added Swagger API documentation

---

## v0.4.0 — 2026-02-20

- Added default images for pets with no photo
- Added filtering on the admin browse pets view
- Improved styling on the browse pets UI

---

## v0.3.0 — 2026-02-19

- Connected the frontend feed page to the backend
- Removed mock/demo feed data
- Feed now pulls real activity from `feed_events`, sorted by most recent
- Added favorites DAO and `GET /favorites` endpoint
- Added integration tests for the favorite lifecycle (create, retrieve, delete)

---

## v0.2.0 — 2026-02-13

- Added JWT-based auth middleware and bcrypt password hashing
- Added auth test suite for all protected endpoints
- Refactored backend to use DAOs for cleaner separation of concerns
- Refactored frontend to use services for API calls
- Migrated backend from CommonJS to ESM
- Added account type selection (adopter vs shelter admin) on registration
- Separated landing page (`/`) from logged-in routes
- Added navbar with role-based navigation

---

## v0.1.0 — 2026-02-10

- Added shelter selection dropdown on the frontend
- Added Vite proxy to connect frontend and backend
- Removed redundant UI elements and added routing to/from FeedPage

---

## v0.0.4 — 2026-01-30

- Created React frontend app and CreatePet page
- Added fetch API integration and view-pets route
- Created user login page
- Added basic feed UI with routes for the engagement module

---

## v0.0.3 — 2026-01-26

- Added engagement tables schema and seed entries
- Updated core schema to use `datetime` instead of `timestamp`

---

## v0.0.2 — 2026-01-25

- Switched database from PostgreSQL to MySQL
- Migrated bash scripts to JavaScript for better cross-platform support
- Added README with Docker and local MySQL setup instructions

---

## v0.0.1 — 2026-01-24

- Added core DB schema, CRUD API, and CI setup via GitHub Actions
- Added Entity-Relationship Diagram to README