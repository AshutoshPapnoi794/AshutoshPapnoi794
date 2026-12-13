# Ashutosh Papnoi

**Java Backend Developer · New Delhi, India**

I build REST APIs with Java, Spring Boot, SQL and Redis. My recent projects cover link management, click analytics and concurrent seat reservations.

I'm looking for junior Java and backend development roles.

[LinkedIn](https://www.linkedin.com/in/ashutosh-papnoi-178a37324) · [Email](mailto:ashutoshpapnoi@gmail.com)

## Selected projects

### [LinkPulse — URL shortener and click analytics](https://github.com/AshutoshPapnoi794/linkpulse)

An application for creating short links, managing their expiry and tracking clicks.

- JWT authentication and ownership checks for each user's links and analytics.
- Redis destination caching, PostgreSQL click recording and Flyway migrations. Tests cover API behaviour, stale cache entries and concurrent counter updates.

**Built with:** Java 21, Spring Boot, Spring Security, PostgreSQL, Redis, Docker Compose.

[![LinkPulse dashboard showing the link creation form and summary cards](https://raw.githubusercontent.com/AshutoshPapnoi794/linkpulse/main/docs/screenshots/dashboard.png)](https://github.com/AshutoshPapnoi794/linkpulse#screenshots)

### [SeatLock — Seat reservation backend](https://github.com/AshutoshPapnoi794/seatlock-engine)

A reservation demo exploring what happens when several requests try to book the same seat.

- Timed Redis holds with ownership checks on release, and MySQL transactions for confirmation and expiry.
- Tests cover a 50-thread race for one seat, partial holds, rollback and confirmation retries. Confirmation is simulated; the project does not process payments.

**Built with:** Java 21, Spring Boot, MySQL, Redis, JPA, JUnit, Mockito.

### [AI Chess Commentator](https://github.com/AshutoshPapnoi794/AiChessCommentator)

A Python/Flask application that combines Stockfish evaluations and tactical analysis with the Gemini API to explain chess moves. Presented the related research at ICMSCI-2026.

**Built with:** Python, Flask, Stockfish, python-chess, Gemini API.

## Tools I use

| Area | Technologies |
| --- | --- |
| Languages | Java, SQL, Python |
| Backend | Spring Boot, Spring MVC, Spring Security, Spring Data JPA, Hibernate |
| Data | PostgreSQL, MySQL, Redis, Flyway |
| Testing and development | JUnit, Mockito, Git, Maven, Docker Compose, Postman, Swagger/OpenAPI, Linux |

## Background

B.Sc. (Honours) Computer Science, Keshav Mahavidyalaya, University of Delhi — 2026.

For opportunities or questions about my projects, contact [ashutoshpapnoi@gmail.com](mailto:ashutoshpapnoi@gmail.com).
