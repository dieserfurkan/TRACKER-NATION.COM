# Ganzheitliche Fitness-, Ernährungs- und Lebensverbesserungs-App

## Produkt-Vision
Eine iOS-App im Liquid-Glass-Look, die Training, Ernährung, Schlaf, Habits und Mindfulness in einem adaptiven Coach vereint. Fokus auf Apple-Standards (SwiftUI, SF Symbols, Dynamic Type, Dark Mode, Haptics) und DSGVO-Konformität.

## Zielgruppen & Onboarding
- **Ziele**: Muskelaufbau, Fettabbau, Ausdauer, Wohlbefinden.
- **Onboarding-Daten**: Alter, Geschlecht, Größe, Gewicht, Aktivitätslevel, Trainingserfahrung, Ernährungsvorlieben, Allergien, Schlafqualität, optionale Stimmung-Check-ins.
- **Konfiguration**: Einheiten (Metric/Imperial), Sprachen (DE/EN), Barrierefreiheit (VoiceOver, hohe Kontraste), Privacy-Consent inkl. HealthKit-Berechtigungen.

## UX & UI-Prinzipien
- **Liquid-Glass-Optik**: translucente Blur-Layer, dezente Glows, Parallax für Tiefenwirkung, frosted Cards mit abgerundeten Ecken und weichen Shadows.
- **Motion**: Physikbasierte Feder-Animationen, Hero-Übergänge zwischen Cards, sanfte Lottie/Keyframe-Mikroanimationen, reduzierte Motion-Modus respektiert OS-Einstellungen.
- **Systemkonform**: SF Symbols, Dynamic Type, VoiceOver-Labels, Haptics (Impact für Aktionen, Notification bei Erfolgen), vollwertiger Dark/Light Mode mit hohem Kontrast.

## Navigations- & Screen-Map
- **Home Dashboard**: Liquid-Glass-Karten mit adaptiven Widgets (Steps, Hydration, Tagesplan, Streaks, Empfehlung des Tages). Quick-Actions für Loggen/Starten.
- **Tracking**: Aktivität (Schritte/Kalorien/Minuten via HealthKit), Hydration, Habits, Schlaf (Apple Health), Gewicht & Maße mit Verlaufscharts.
- **Workouts**: Plan-Bibliothek (HIIT/Kraft/Mobility), Tages- & Wochenpläne, Timer mit Live Activity/Dynamic Island, Übungsdetail (Text/Bild/Video-Snippets), Offline-Modus mit lokalem Cache.
- **Ernährung**: Mahlzeiten-Logging mit Barcode-Scan, Makro/Mikro-Aufschlüsselung, Favoriten & Rezepte, Meal-Prep-Modus und Wochen-Einkaufslisten.
- **Mindfulness**: Atemübungen/Meditationen mit animierten Visualisierungen und Audio-Hinweisen, sanfte Timer, Erinnerungen.
- **Analytics & Export**: BMI/BMR/TDEE-Grafiken mit Zielbereichen, Trends (Gewicht, Maße, PRs), PDF/CSV-Export.
- **Gamification & Community**: Achievements, Level-Ups, wöchentliche Challenges, optionale Rankings/Social Feed mit Moderation.
- **Settings & Privacy**: OAuth/Passkeys, Consent/DSGVO, Datenexport/-löschung, Benachrichtigungen, HealthKit-Permissions.

## Architekturübersicht
- **Frontend**: SwiftUI (iOS 17/18), modular nach Domänen (Onboarding, Dashboard, Tracking, Workouts, Nutrition, Mindfulness, Profile). Combine/Swift Concurrency, Feature-Flags per Remote Config.
- **Backend**: Node.js/NestJS oder Go (Fiber/Echo) + PostgreSQL. API als GraphQL (für flexible Abfragen) plus REST für simple Endpunkte. WebSockets/SSE für Live-Updates (Workout-Timer, Challenges, Coach-Chat).
- **AI/Smart Coach**: Service-Layer mit Meal/Workout/Habit-Empfehlungen basierend auf Profil, Verlauf, Schlaf, Stimmung. Safeguards: Content-Filter, Quellenhinweise, explizite Grenzen (kein medizinischer Rat).
- **Caching & Offline**: Redis für Sessions/Caches, CDN für Assets. Auf Gerät: CoreData/SQLite + Background Sync, Konfliktlösung via Zeitstempel/Merge-Strategien.
- **Observability**: Strukturierte Logs, Metriken, Tracing; Admin-Dashboard für Content-Moderation und Audit-Trail.

## Datenmodell (vereinfachter Auszug)
- **User** (id, email, auth_provider, locale, timezone, consent_flags)
- **Profile** (user_id, anthropometrics, goals, activity_level, allergies, preferences, onboarding_state)
- **Workouts/Exercises/Sessions** (plan, exercises, sets, reps, rpe, duration, calories, notes)
- **Nutrition** (meals, foods, macros/micros, recipes, meal_plans, shopping_lists)
- **Tracking** (steps, calories_out, heart_rate, sleep_sessions, hydration_logs, habit_logs, mood_logs)
- **Achievements & Streaks** (badges, weekly_challenges, community_rankings)
- **Notifications** (type, schedule, intelligent_triggers, delivery_state)

## Kern-APIs (GraphQL/REST Beispiele)
- `POST /auth/signup` / `POST /auth/login` / `POST /auth/refresh` – MFA/Passkeys optional.
- `GET /me/dashboard` – aggregierte Tageskarte (Aktivität, Hydration, Plan, Streaks, Empfehlung).
- `POST /workouts/{id}/start` (REST) + Live-Updates via WebSocket `workout:session`.
- `POST /nutrition/meals` (REST) + `query Meals(dateRange)` (GraphQL) für flexible Filter.
- `POST /coach/plan` – Smart-Coach-Empfehlung (Workout + Meals + Mindfulness) mit erklärenden Quellen und Sicherheits-Hinweisen.
- `POST /export` – PDF/CSV-Generierung, Download-Link via Storage/CDN.

## Security & Compliance
- TLS-only, OAuth (Apple/Google), MFA/Passkeys, JWT + Refresh-Tokens; Keychain-Speicherung auf Device, Secure Enclave für Passkeys.
- Rate-Limiting/Brute-Force-Schutz, Audit-Logs, DSAR/Deletion-Endpoints, getrennte Consent-Scopes (Analytics, HealthKit, Notifications).
- Privacy-by-Design: minimale Datenerhebung, Pseudonymisierung, rollenbasierte Zugriffe, Secrets in Vault, regelmäßige Pen-Tests.

## Notifications & Widgets
- Push mit intelligentem Timing (Aufstehen, Pre-Workout, Pre-Sleep), personalisierte Inhalte je Ziel.
- Live Activities / Dynamic Island für Workout-Timer, Trink-Erinnerungen, Atemübungen; Homescreen/Lockscreen-Widgets für Hydration, Steps, Quick Meal Log, Streak-Anzeige.

## Offline-First & Sync
- Lokaler Cache für Logging und Planner; Background Tasks für Sync. Konflikte per Merge-Strategie (client-wins für Notizen, server-wins für aggregierte Scores) + Retry/Backoff.
- Degradierte Zustände: klare leere Zustände, Retry-Buttons, Hinweise auf Offline-Modus.

## Test- & Delivery-Strategie
- **Frontend**: Unit-Tests (ViewModels/Reducers), Snapshot/UI-Tests (XCTest/XCUITest), Accessibility-Tests, SwiftLint/SwiftFormat in CI.
- **Backend**: Unit- & Integration-Tests (Jest oder Go test), Contract-Tests für GraphQL/REST, Linting, Security-Scans (OWASP/ZAP), Load-Tests.
- **CI/CD**: GitHub Actions mit Format/Lint/Test, statische Analyse, Provisioning für TestFlight; Infrastruktur als Code (Terraform) für Cloud-Ressourcen.

## Beispielhafte SwiftUI-Struktur (Ausschnitt)
```swift
struct DashboardView: View {
    @StateObject private var viewModel = DashboardViewModel()

    var body: some View {
        ScrollView {
            VStack(spacing: 16) {
                GlassCard {
                    DailySummaryView(model: viewModel.summary)
                }
                GlassCard {
                    ActivityRingsView(steps: viewModel.steps, calories: viewModel.calories)
                }
                GlassCard {
                    HydrationWidget(intake: viewModel.hydration)
                }
                GlassCard {
                    CoachRecommendationView(recommendation: viewModel.recommendation)
                }
            }
            .padding()
        }
        .background(GlassBackground())
        .onAppear { viewModel.load() }
    }
}
```

## Rollout-Phasen
1. **MVP**: Onboarding, Dashboard, Logging (Meals/Workouts/Hydration), HealthKit-Import, Smart-Coach-Basis, Widgets für Hydration/Steps.
2. **v1**: Gamification (Achievements/Challenges), Export (PDF/CSV), Live Activities, Community-Rankings (optional), Multi-Language.
3. **v1.x**: Erweiterte AI-Coach-Dialoge mit Safeguards, Admin-Moderation, zusätzliche Geräte-Integrationen (Wearables), mehr Templates für Pläne.

## Erfolgskriterien
- Daily Active Users, Log-Streaks, Plan-Adherence, NPS, Crash-Free Sessions, Export-Downloads.
- Datenschutzmetriken: Consent-Opt-ins, DSAR-Response-Time, Security-Incident-Zahl (0). 
