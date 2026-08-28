# Pellet Loss Prevention Elements

## One-sentence benefit

Helps plastics and transport teams prevent pellet spills before they become lasting microplastic pollution.

## Live demo

[Watch the product demo](docs/demo.webm)

## Screenshots

![Pellet Loss Prevention Elements](docs/screenshot.png)

## Main features

- See pellet handling sites and transport cases.
- Search by site, carrier, owner, or status.
- Add a handling site and set its priority.
- Move risk plans through review and approval.
- Reuse the screen elements in different web applications.

## Technology used

Lit, TypeScript, Web Components, Shadow DOM, Vite, Spring Boot, and Java.

## Installation instructions

Install Node.js 20 or newer and Java 21. Run the Java service and browser application in separate terminals.

```bash
cd backend
mvn spring-boot:run
```

```bash
npm ci
npm run dev
```

Open `http://localhost:5173`.

## Commercial licensing/contact

For commercial use, licensing, or a tailored demonstration, contact [Amitesh2022](https://github.com/Amitesh2022).

## Business problem and users

Plastic pellets can escape during production, storage, or transport and remain in nature for a long time. Manufacturers, recyclers, warehouses, carriers, ports, and environmental authorities use these elements to coordinate prevention and clean-up plans.

## Key workflows

Review handling sites, search by operator, add a risk case, set priority, and move the plan forward as prevention evidence is checked.

## Lit and Web Components highlights

The product uses reusable web elements with protected styles and clear inputs and events. They can work in React, Vue, Angular, or a normal web page. Automated checks cover element display and behaviour.

## Java backend highlights

The Java service lists, searches, creates, and updates real pellet handling records. It checks requests, returns clear errors, provides a health check, and includes Java tests.

## Architecture and state flow

The browser elements call the Java service. The service checks and stores each handling record, then returns the saved result so the list updates.

## Accessibility and responsive behaviour

Native controls support keyboards, status uses readable text, focus is visible, and the element layout adapts to narrow and wide host pages.

## Verification commands

```bash
npm test -- --run
npm run build
cd backend && mvn test package
```

## Structure

- `src` contains the reusable web elements, controller, and tests.
- `backend` contains the Java service and tests.
- `docs` contains the screenshot and demo.

## Tradeoffs

Information is stored in memory. A production version would add secure identity, a database, location data, evidence files, permissions, and audit history.

## Roadmap

Add spill reporting, carrier journeys, risk-plan checklists, certificate dates, training records, clean-up evidence, and authority reporting.

