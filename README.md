# Ganzheitliche Fitness-, Ernährungs- und Lebensverbesserungs-App

Dieses Repository enthält das konzeptionelle Grundgerüst für eine iOS-App mit Liquid-Glass-Design, die Training, Ernährung, Schlaf, Habits und Mindfulness in einem adaptiven Coach vereint. Details zu Screens, Architektur, Datenmodell, Security und Delivery finden sich in `docs/blueprint.md`.

## Inhalte
- **Produkt- und UX-Vision** mit Apple-Designstandards (SwiftUI, SF Symbols, Dynamic Type, Dark Mode, Haptics).
- **Feature-Set**: Aktivitäts-Tracking mit HealthKit, Workouts (HIIT/Kraft/Mobility), Ernährung mit Barcode-Scan & KI-Empfehlungen, Habits & Schlaf, Mindfulness, Gamification und Exporte.
- **Fullstack-Architektur**: SwiftUI-Frontend, Backend mit NestJS/Go + PostgreSQL, GraphQL/REST, WebSockets/SSE, Offline-First-Strategien, Security & Compliance (DSGVO).
- **Delivery-Plan**: Tests, CI/CD, Rollout-Phasen und Erfolgskriterien.

## Nächste Schritte
1. Xcode-Projekt mit modularer SwiftUI-Struktur und SwiftLint/SwiftFormat aufsetzen.
2. Backend-Service (NestJS oder Go) mit Auth, Core-Domänen und GraphQL/REST-Schnittstellen implementieren.
3. HealthKit-, Widget- und Live-Activity-Integrationen hinzufügen und CI/CD nach `docs/blueprint.md` konfigurieren.
