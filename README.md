# Futminna Campus Transit

Futminna Campus Transit is a proposed open-source shuttle tracking platform for
universities. Its planned API will publish shuttle routes, stops, schedules, and
vehicle locations; a companion mobile client will let students find nearby
shuttles, view estimated arrivals, and follow service updates.

## Project status

This repository is currently a documentation and JavaScript lab starter. The
API, database, and mobile client described above have not yet been implemented.
The existing `index.js` only prints a greeting; it does not provide transit
tracking functionality.

## Planned stack

- **API:** Node.js 22 with Express and a versioned REST/JSON interface
- **Data:** PostgreSQL for routes, stops, schedules, and service records
- **Live locations:** A replaceable real-time transport such as WebSockets or
  server-sent events, with polling as a low-bandwidth fallback
- **Mobile:** React Native with Expo for Android and iOS

This is the proposed project stack, not a list of dependencies already installed
in this starter repository.

## Run the current starter

Requirements: Node.js 22 or later. No package installation is needed for the
current starter.

```sh
node index.js
```

The starter prints a SWENG LAB greeting. There is not yet an API server or
mobile application to launch.

## Development setup

When the API and client are added, their package manifests will define separate
install and run commands. Until then, contributors can use the existing
GitHub Actions syntax check locally:

```sh
node --check index.js
```

Check [CONTRIBUTING.md](CONTRIBUTING.md) for branch, commit, and pull request
guidance. See [BUSINESS_MODEL.md](BUSINESS_MODEL.md) for the deployment and
sustainability recommendation.
