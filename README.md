# Flutter Mobile Interview Framework

## 1. JD Role and Experience Extraction

**Job Title:** Senior Flutter Developer

**Experience:** 5 years

**Responsibilities**
- Design scalable Flutter applications for Android, iOS and Web.
- Implement Clean Architecture, DDD, BLoC/Riverpod.
- Modularize applications into reusable packages.
- Integrate banking APIs, KYC SDKs, payment gateways and UPI flows.
- Implement enterprise security (SSL Pinning, mTLS, OAuth/OIDC, biometrics, secure storage).
- Optimize Flutter Web (CanvasKit/HTML/Skwasm, bundle splitting, lazy loading).
- Build offline sync using Workmanager + SQLite/Hive/Isar.
- Lead code reviews, CI/CD, mentoring and RFCs.
- Profile performance and fix memory/cold-start issues.

**Ownership**
- Technical leadership
- Code quality governance
- Architecture decisions
- Mentoring

**Technical Expectations**
Flutter, Dart, BLoC/Riverpod, Clean Architecture, DDD, Kotlin/Swift, Flutter Web, Security, Offline-first, CI/CD, Testing.

---

## 2. Previous Interview Questions

Source: NA

No previous interview questions were provided.

---

# 3. Interview Question Bank

> Difficulty:
> L1 Basic
> L2 Intermediate
> L3 Production
> L4 Architecture
> L5 Principal

## Round 1 – Flutter Development (22)

1. (L4) Design a modular banking app allowing independent squads to ship features without conflicts.
2. (L3) When would you choose Riverpod over BLoC in production?
3. (L4) How do you avoid unnecessary widget rebuilds across thousands of widgets?
4. (L3) Diagnose a scrolling performance issue affecting only Flutter Web.
5. (L4) How would you migrate a monolithic Flutter app into feature packages?
6. (L3) Explain dependency inversion across Presentation, Domain and Data.
7. (L3) Handle multiple concurrent API responses without inconsistent UI.
8. (L4) Design navigation for nested authenticated flows.
9. (L3) Debug state leaks after navigation.
10. (L4) Organize feature ownership for parallel development.
11. (L3) Handle optimistic updates with rollback.
12. (L3) Design reusable design-system widgets.
13. (L4) Flutter Web responsive strategy.
14. (L3) Reduce rebuilds in dashboards.
15. (L4) Package shared business logic.
16. (L3) Error propagation strategy.
17. (L3) Feature flags implementation.
18. (L4) Dependency injection at scale.
19. (L3) Large form performance.
20. (L4) Plugin abstraction strategy.
21. (L5) Architecture review of an existing banking app.
22. (L5) Trade-offs between velocity and architecture.

## Round 2 – Dart Programming (20)

1. (L3) Explain event loop behavior in a heavy networking app.
2. (L3) Future vs Stream trade-offs.
3. (L4) When should isolates be used?
4. (L3) Prevent async race conditions.
5. (L3) Sound null safety migration challenges.
6. (L4) Extension methods vs mixins.
7. (L3) Generic repository implementation.
8. (L3) Immutable models.
9. (L3) Cancellation strategy.
10. (L4) Memory optimization.
11. (L3) Async exception handling.
12. (L4) Repository abstraction.
13. (L4) Code generation decisions.
14. (L3) Serialization performance.
15. (L4) Large collections optimization.
16. (L3) Stream lifecycle.
17. (L3) Compute vs Isolate.
18. (L4) Package API design.
19. (L5) Language decisions improving maintainability.
20. (L5) Dart pitfalls in enterprise apps.

## Round 3 – Mobile Architecture (16)

1. (L5) Design Clean Architecture for loan onboarding.
2. (L4) DDD aggregate boundaries.
3. (L4) Repository ownership.
4. (L4) Offline-first architecture.
5. (L5) Multi-module dependency graph.
6. (L4) Shared domain models.
7. (L4) API versioning.
8. (L4) CQRS applicability.
9. (L3) Failure recovery.
10. (L5) Cross-platform architecture.
11. (L4) Plugin architecture.
12. (L3) Cache invalidation.
13. (L5) RFC proposal.
14. (L4) Scalability concerns.
15. (L5) Architecture governance.
16. (L5) Migration strategy.

## Round 4 – Application Design (12)

1. Loan onboarding flow.
2. OCR + Liveness integration.
3. Credit bureau orchestration.
4. UPI intent recovery.
5. Offline upload pipeline.
6. Dashboard architecture.
7. Responsive web layout.
8. Browser compatibility.
9. Feature toggles.
10. Error observability.
11. Multi-role access.
12. Audit logging.

## Round 5 – Testing (8)

1. Unit testing BLoC.
2. Repository mocking.
3. Widget testing forms.
4. Golden testing.
5. Integration testing payment flow.
6. Web testing strategy.
7. CI quality gates.
8. Flaky test mitigation.

## Round 6 – Performance (8)

1. Reduce cold start.
2. Bundle splitting.
3. Lazy loading.
4. Memory leak debugging.
5. Profiling tools.
6. Rendering backend decisions.
7. Battery optimization.
8. Large list optimization.

## Round 7 – Security (22)

1. SSL pinning implementation.
2. mTLS architecture.
3. OAuth/OIDC flows.
4. Token refresh.
5. Secure storage.
6. Hardware-backed keys.
7. Biometrics.
8. Encryption at rest.
9. Encryption in transit.
10. HTTP-only cookies.
11. XSS mitigation.
12. CSRF mitigation.
13. Certificate rotation.
14. Deep link hijacking.
15. Rooted device considerations.
16. Replay attack prevention.
17. API signing.
18. Secrets management.
19. Payment security trade-offs.
20. KYC data protection.
21. Secure logging.
22. Threat modeling.

## Round 8 – Native Integration (12)

1. Method Channels.
2. Platform Channels performance.
3. Kotlin interoperability.
4. Swift interoperability.
5. Native SDK wrapping.
6. Background services.
7. Deep links.
8. Universal Links.
9. Android App Links.
10. Plugin lifecycle.
11. Permissions.
12. Native debugging.

## Round 9 – Production Debugging (12)

1. Crash investigation.
2. ANR diagnosis.
3. Memory leak isolation.
4. Release-only bugs.
5. API timeout handling.
6. Offline failures.
7. Browser-specific issues.
8. Logging strategy.
9. Feature rollback.
10. Release monitoring.
11. Incident response.
12. Postmortem process.

## Round 10 – Leadership (8)

1. Conduct architecture reviews.
2. Mentor junior engineers.
3. Define coding standards.
4. Handle technical disagreements.
5. Improve code review culture.
6. Plan modular migration.
7. Balance delivery vs quality.
8. Lead production incidents.

---

## Additional Questions – Part 1

### Topic 1: CanvasKit vs HTML vs Skwasm (Flutter Web Rendering)

1. (Level 4 – Architecture)

Your banking application is used mostly on low-end office laptops over slow corporate networks. Which Flutter web renderer (HTML, CanvasKit, or Skwasm) would you choose and why? What trade-offs would you consider?

2. (Level 3 – Production)

A recent production deployment switched from HTML to CanvasKit and users reported significantly longer initial load times. How would you investigate and mitigate the issue?

3. (Level 4 – Architecture)

How would you decide whether different modules of a Flutter web application should use different rendering strategies across environments (development, staging, production)?

4. (Level 4 – Performance)

Your application contains complex financial charts, PDF previews, and custom animations. Which renderer would you recommend and why?

5. (Level 5 – Expert)

Flutter introduces Skwasm as a rendering backend. How would you evaluate whether it's mature enough for production use in a banking application?

6. (Level 3 – Debugging)

Users report that fonts render differently in Safari compared to Chrome after migrating to CanvasKit. How would you isolate whether the issue is renderer-related or browser-specific?

7. (Level 4 – Optimization)

Your Flutter web bundle size has increased substantially after enabling CanvasKit. What optimization techniques would you apply without sacrificing rendering quality?

8. (Level 4 – Decision Making)

How would you benchmark rendering performance across HTML, CanvasKit, and Skwasm before deciding which renderer to deploy?

9. (Level 5 – Leadership)

Your team is divided between HTML and CanvasKit for a Loan Origination System. How would you facilitate the technical decision and define measurable evaluation criteria?

10. (Level 4 – Production Scenario)

A critical production issue affects only CanvasKit users, while HTML users remain unaffected. How would you design your deployment strategy to minimize customer impact while a fix is being developed?

### Topic 2: Multi-browser Compatibility (Chrome, Safari, Edge)
1. (Level 4 – Architecture)

How would you ensure that a Flutter web banking portal behaves consistently across Chrome, Safari, and Microsoft Edge?

2. (Level 3 – Debugging)

A feature works perfectly in Chrome but fails in Safari. Walk through your debugging approach before making code changes.

3. (Level 4 – Production)

Safari users report inconsistent file upload behavior during KYC document submission. What browser-specific factors would you investigate?

4. (Level 4 – Performance)

How would you identify browser-specific performance bottlenecks without negatively impacting other supported browsers?

5. (Level 3 – Testing)

What automated testing strategy would you implement to continuously validate browser compatibility before every release?

6. (Level 4 – Architecture)

Some JavaScript APIs required by third-party SDKs are unavailable or behave differently across browsers. How would you abstract these differences within your Flutter application?

7. (Level 3 – Debugging)

Users report scrolling lag only in Microsoft Edge. What tools and profiling techniques would you use to determine the root cause?

8. (Level 4 – Design)

How would you design reusable UI components that maintain visual consistency despite browser-specific rendering differences?

9. (Level 5 – Leadership)

Your QA team reports different issues for Chrome, Safari, and Edge during regression testing. How would you prioritize fixes and define browser support standards?

10. (Level 5 – Production)

A browser update introduces a breaking change affecting only your production web application. What incident response process would you establish to minimize downtime?

### Topic 3: Pixel-perfect UI Across Browsers
1. (Level 4 – Architecture)

How would you design a Flutter web UI that maintains pixel-perfect consistency across desktop browsers with different rendering engines?

2. (Level 3 – Debugging)

After deployment, text alignment differs slightly between Safari and Chrome. How would you investigate and resolve the issue?

3. (Level 4 – Responsive Design)

How would you architect responsive layouts for a Loan Origination Dashboard supporting various screen sizes without duplicating UI logic?

4. (Level 3 – Production)

Financial data tables appear misaligned at specific browser zoom levels. How would you diagnose and fix this issue?

5. (Level 4 – Performance)

How do you balance pixel-perfect design requirements with rendering performance when displaying complex dashboards?

6. (Level 3 – Testing)

Describe your strategy for automated visual regression testing in a Flutter web application.

7. (Level 4 – UI Architecture)

How would you build a reusable design system that guarantees consistent spacing, typography, and component behavior across multiple teams?

8. (Level 4 – Production)

Dark mode introduces subtle layout inconsistencies in several browsers. How would you identify and prevent such regressions?

9. (Level 5 – Leadership)

Design and engineering teams disagree on acceptable visual differences across browsers. How would you establish engineering standards and acceptance criteria?

10. (Level 5 – Production Scenario)

A production release causes layout shifts affecting critical financial forms. How would you quickly identify the root cause and safely deploy a fix?

### Topic 4: Financial API Integrations (KYC, Credit Bureau, Core Banking, Payment Gateways)
1. (Level 4 – Architecture)

How would you architect a Flutter application that integrates multiple financial APIs (KYC, Credit Bureau, Payments) while ensuring each integration can evolve independently?

2. (Level 4 – Production)

A Credit Bureau API has high latency and intermittent failures. How would you prevent the UI from becoming unresponsive while maintaining data consistency?

3. (Level 3 – Debugging)

A Payment Gateway callback is received twice, resulting in duplicate transaction updates. How would you design idempotent processing?

4. (Level 4 – Integration)

How would you isolate third-party SDK dependencies so that replacing one vendor does not impact the rest of the application?

5. (Level 5 – Architecture)

Different financial APIs return inconsistent response formats and error codes. How would you design a unified domain model and error-handling strategy?

6. (Level 3 – Production)

A Core Banking API experiences scheduled maintenance during business hours. How would the application continue to provide a reliable user experience?

7. (Level 4 – Performance)

Several APIs required to render a loan application screen can execute in parallel. How would you coordinate these requests to minimize perceived latency?

8. (Level 5 – Leadership)

Your organization plans to support multiple payment gateway providers for different regions. How would you design an extensible integration architecture?

9. (Level 4 – Security)

Financial APIs require strict authentication, request signing, and audit logging. How would you enforce these requirements across all integrations without duplicating code?

10. (Level 5 – Production Scenario)

During a high-volume campaign, one of your third-party KYC providers becomes unavailable. How would you design fallback mechanisms and maintain business continuity?

### Topic 5: OCR & Liveness SDK Integration
1. (Level 4 – Architecture)

How would you integrate third-party OCR and Liveness SDKs while keeping your Flutter application independent of vendor-specific implementations?

2. (Level 3 – Production)

OCR accuracy drops significantly for images captured under poor lighting conditions. How would you improve the user experience without modifying the SDK?

3. (Level 4 – Native Integration)

Many OCR SDKs expose only native Android and iOS APIs. How would you design the Flutter plugin layer to minimize platform-specific code?

4. (Level 3 – Debugging)

Users report that liveness verification occasionally freezes after the camera opens. Describe your debugging strategy across Flutter and native layers.

5. (Level 4 – Performance)

OCR processing blocks the UI thread on lower-end devices. How would you optimize the integration while maintaining responsiveness?

6. (Level 4 – Error Handling)

The OCR SDK returns partial results when document recognition fails. How would you design a recovery flow that minimizes user frustration and avoids unnecessary retries?

7. (Level 5 – Architecture)

Your organization wants the flexibility to switch OCR vendors in the future. How would you structure your architecture to make this transition low-risk?

8. (Level 4 – Security)

OCR and liveness verification involve handling highly sensitive identity documents. What measures would you implement to ensure secure processing, storage, and transmission of this data?

9. (Level 5 – Leadership)

Multiple product teams consume the same OCR and liveness functionality. How would you standardize the integration, versioning, and maintenance strategy across teams?

10. (Level 5 – Production Scenario)

After deploying a new version of the OCR SDK, the document recognition success rate drops by 20%. How would you investigate the regression, validate the root cause, and decide whether to roll back or proceed with a fix?

### Topic 6: UPI Intent Flow & Payment Journey
1. (Level 4 – Architecture)

Design a UPI payment flow that supports multiple UPI applications (Google Pay, PhonePe, Paytm, BHIM) while keeping the payment provider implementation decoupled from the UI layer.

2. (Level 3 – Production)

The user completes payment in the UPI app but force-closes your application before returning. How would you recover the transaction state when the app is launched again?

3. (Level 4 – Debugging)

A small percentage of users report successful debit from their bank account, but your application still shows the transaction as pending. How would you investigate and design a reliable reconciliation mechanism?

4. (Level 5 – Architecture)

UPI providers return different response formats and status codes. How would you design a common payment abstraction that isolates these differences?

5. (Level 3 – Production)

The payment callback is received twice due to retries from the payment gateway. How would you prevent duplicate order processing?

6. (Level 4 – Security)

How would you validate that the payment callback received by the application is authentic and has not been tampered with?

7. (Level 3 – UX)

A user cancels payment midway and immediately retries. How would you prevent inconsistent transaction states?

8. (Level 4 – Performance)

Multiple payment status APIs are polled after initiating UPI payment. How would you optimize polling frequency while maintaining a responsive user experience?

9. (Level 5 – Leadership)

Your organization plans to support QR payments, Collect Requests, and Intent-based payments using a single architecture. How would you design this payment platform?

10. (Level 5 – Production Scenario)

A production incident causes payment callbacks to be delayed by several minutes. How would you redesign the payment flow to maintain user trust while ensuring eventual consistency?

### Topic 7: Background Sync Engines (Workmanager)
1. (Level 4 – Architecture)

Design an offline-first synchronization engine for loan document uploads that guarantees eventual consistency after connectivity is restored.

2. (Level 3 – Production)

A field agent uploads multiple documents while offline. Some uploads succeed later, while others fail. How would you ensure users clearly understand the sync status of each document?

3. (Level 4 – Architecture)

How would you design a retry strategy for failed background synchronization jobs without draining battery or overwhelming backend services?

4. (Level 3 – Debugging)

Background synchronization works correctly on Android but fails intermittently on iOS. What platform-specific constraints would you investigate?

5. (Level 4 – Data Integrity)

How would you prevent duplicate uploads when background workers restart after application crashes?

6. (Level 4 – Performance)

Hundreds of pending sync operations accumulate while users remain offline for several days. How would you prioritize and process these jobs efficiently?

7. (Level 5 – Architecture)

How would you design a generic background task framework that can be reused across document uploads, profile updates, analytics events, and payment reconciliation?

8. (Level 3 – Production)

Connectivity fluctuates rapidly between online and offline states. How would you prevent repeated synchronization attempts that waste battery?

9. (Level 4 – Monitoring)

What telemetry would you collect to monitor background synchronization health in production?

10. (Level 5 – Leadership)

Multiple teams need background synchronization capabilities. How would you standardize implementation patterns and governance across squads?

### Topic 8: Local Database Design (Hive, SQLite, Isar)
1. (Level 4 – Architecture)

Given the choice between Hive, SQLite, and Isar, how would you decide which database to use for different banking application features?

2. (Level 3 – Production)

Loan applications must remain available offline for several days. How would you design the local persistence layer?

3. (Level 4 – Performance)

A local database containing thousands of customer records has become slow. How would you investigate and optimize query performance?

4. (Level 4 – Architecture)

How would you synchronize local and remote data while preventing conflicts caused by concurrent updates?

5. (Level 3 – Debugging)

After releasing a new version of the application, existing users experience database migration failures. How would you recover affected users without data loss?

6. (Level 4 – Security)

Sensitive customer information is stored locally. How would you secure this data while maintaining acceptable application performance?

7. (Level 3 – Production)

Cached loan offers become outdated after backend updates. How would you design cache invalidation strategies?

8. (Level 4 – Architecture)

How would you structure repositories so that the application can switch from Hive to Isar with minimal business logic changes?

9. (Level 5 – Leadership)

Different teams independently choose different local databases. How would you define organization-wide standards for local persistence?

10. (Level 5 – Production Scenario)

Users report missing offline data after upgrading the application. Walk through your investigation and recovery strategy.

### Topic 9: Independent Feature Packages & Modularization
1. (Level 5 – Architecture)

Design a modular Flutter application where Loans, Credit Cards, Insurance, and Rewards are developed independently by separate teams.

2. (Level 4 – Architecture)

How would you organize shared dependencies to avoid tight coupling between feature packages?

3. (Level 3 – Production)

A shared package introduces breaking changes that affect multiple teams. How would you manage versioning and rollout?

4. (Level 4 – Governance)

How would you define ownership boundaries between feature modules and shared infrastructure modules?

5. (Level 4 – Performance)

What impact can excessive package modularization have on build times, debugging, and developer productivity?

6. (Level 3 – Debugging)

Circular dependencies begin appearing between packages as the application grows. How would you identify and eliminate them?

7. (Level 4 – Architecture)

How would you structure dependency injection across independently developed packages?

8. (Level 5 – Leadership)

Your company wants to split a monolithic Flutter repository into reusable packages. What migration strategy would you recommend while minimizing delivery risk?

9. (Level 4 – Testing)

How would you ensure feature packages remain independently testable while sharing common infrastructure?

10. (Level 5 – Production Scenario)

Two feature teams need different versions of the same shared package. How would you resolve the dependency conflict without blocking releases?

### Topic 10: Local Flutter Plugins
1. (Level 4 – Architecture)

When would you choose to develop a local Flutter plugin instead of placing native code directly inside the application?

2. (Level 3 – Native Integration)

How would you structure a Flutter plugin that wraps a proprietary banking SDK available only for Android and iOS?

3. (Level 4 – Architecture)

How would you design a plugin API that remains stable even if the underlying native SDK changes?

4. (Level 3 – Debugging)

A Flutter plugin behaves differently on Android and iOS despite exposing the same Dart interface. How would you diagnose platform inconsistencies?

5. (Level 4 – Testing)

Describe your testing strategy for validating Dart, Android, and iOS components of a Flutter plugin.

6. (Level 4 – Versioning)

Several applications depend on an internal Flutter plugin. How would you manage semantic versioning and backward compatibility?

7. (Level 3 – Performance)

A plugin performs expensive native operations over Method Channels. How would you identify and reduce communication overhead?

8. (Level 5 – Architecture)

How would you design a plugin that supports future desktop and web implementations without requiring application code changes?

9. (Level 4 – Governance)

How would you document, review, and maintain internal plugins used by multiple engineering teams?

10. (Level 5 – Production Scenario)

An updated version of an internal plugin introduces crashes across several applications. How would you coordinate investigation, rollback, communication, and long-term prevention?

### Topic 11: OAuth/OIDC Authentication
1. (Level 4 – Architecture)

Design an OAuth 2.0/OIDC authentication flow for a Flutter application that supports Android, iOS, and Flutter Web while maintaining a consistent user experience.

2. (Level 3 – Production)

Your access token expires while the user is submitting a loan application. How would you refresh the token without interrupting the user's workflow?

3. (Level 4 – Architecture)

Multiple API requests fail simultaneously due to an expired access token. How would you prevent multiple concurrent refresh token requests?

4. (Level 4 – Security)

How would you securely store and manage access tokens and refresh tokens across Android, iOS, and Flutter Web?

5. (Level 5 – Architecture)

How would you design the authentication layer so that switching from one Identity Provider (IdP) to another (e.g., Azure AD to Keycloak) requires minimal application changes?

6. (Level 3 – Production)

A refresh token has expired while the application is running in the background. What user experience and recovery strategy would you implement?

7. (Level 4 – Security)

Explain how you would implement PKCE in a public Flutter client and why it is important for mobile applications.

8. (Level 4 – Debugging)

Users are unexpectedly logged out after every app restart. Walk through your debugging approach to determine whether the issue is caused by storage, token validation, or backend behavior.

9. (Level 5 – Leadership)

Your organization is migrating from session-based authentication to OAuth/OIDC. How would you plan the migration while minimizing risk to production users?

10. (Level 5 – Production Scenario)

An Identity Provider outage prevents users from obtaining new access tokens. How would you design graceful degradation and communicate the issue to users?

### Topic 12: Hardware-backed Secure Storage (Android Keystore / iOS Keychain)
1. (Level 4 – Architecture)

Design a secure storage strategy for sensitive banking credentials across Android, iOS, and Flutter Web.

2. (Level 3 – Production)

When would you choose Android Keystore/iOS Keychain instead of encrypted local databases such as Hive or SQLite?

3. (Level 4 – Security)

How would you securely rotate encryption keys without invalidating existing user sessions?

4. (Level 4 – Architecture)

Your application stores API secrets, biometric keys, and encryption keys. How would you classify and protect each category of sensitive data?

5. (Level 3 – Debugging)

Some Android devices fail to decrypt previously stored credentials after an OS update. How would you investigate and recover affected users?

6. (Level 4 – Security)

How would you design secure storage so that reinstalling the application does not expose previously stored sensitive information?

7. (Level 4 – Architecture)

How would you abstract secure storage behind a platform-independent interface while allowing platform-specific optimizations?

8. (Level 3 – Production)

Biometric authentication succeeds, but secure key retrieval occasionally fails. What debugging steps would you follow?

9. (Level 5 – Leadership)

Your organization wants all applications to follow a common secure storage framework. What standards and governance would you establish?

10. (Level 5 – Production Scenario)

A vulnerability is discovered in your secure storage implementation. Describe your incident response plan, including mitigation, user communication, and long-term prevention.

### Topic 13: HTTP-only Cookies, XSS & CSRF Protection (Flutter Web)
1. (Level 4 – Architecture)

Your Flutter Web banking application authenticates users using HTTP-only cookies. How would you design session management while minimizing security risks?

2. (Level 3 – Production)

How would you explain the trade-offs between HTTP-only cookies and JWTs stored in browser storage?

3. (Level 4 – Security)

Describe how CSRF attacks work and how you would defend against them in a Flutter Web application.

4. (Level 4 – Security)

How would you protect your Flutter Web application against XSS attacks while integrating third-party JavaScript SDKs?

5. (Level 3 – Debugging)

Users are unexpectedly logged out after browser refreshes. How would you determine whether the issue is related to cookies, SameSite policies, or backend session handling?

6. (Level 4 – Production)

Different browsers enforce cookie policies differently. How would you ensure consistent authentication behavior across Chrome, Safari, and Edge?

7. (Level 4 – Security)

How would you securely implement logout across multiple browser tabs while preventing stale authenticated sessions?

8. (Level 4 – Architecture)

How would you structure your networking layer so that authentication mechanisms can evolve without changing application features?

9. (Level 5 – Leadership)

Your security team recommends migrating from JWTs stored in local storage to HTTP-only cookies. How would you evaluate the impact and plan the migration?

10. (Level 5 – Production Scenario)

A penetration test discovers a CSRF vulnerability in production. Describe the investigation, remediation, testing, and deployment strategy.

### Topic 14: Deep Linking (Android App Links & iOS Universal Links)
1. (Level 4 – Architecture)

Design a deep linking strategy that supports payment callbacks, loan application resumption, and marketing campaigns across Android, iOS, and Flutter Web.

2. (Level 3 – Production)

A user opens a loan application link while already logged into the application. How would you restore navigation state without duplicating screens?

3. (Level 4 – Security)

How would you prevent deep link hijacking using Android App Links and iOS Universal Links?

4. (Level 3 – Debugging)

Deep links work correctly on Android but fail on iOS after deployment. What would you investigate before modifying application code?

5. (Level 4 – Architecture)

How would you design deep link routing so that feature teams can independently register new routes without introducing conflicts?

6. (Level 3 – Production)

Users receive outdated deep links pointing to removed features. How would you implement backward compatibility?

7. (Level 4 – Testing)

What automated tests would you create to validate deep linking behavior across mobile platforms and Flutter Web?

8. (Level 4 – Performance)

Your application contains hundreds of deep links. How would you optimize route resolution and navigation performance?

9. (Level 5 – Leadership)

How would you standardize deep linking conventions across multiple engineering teams?

10. (Level 5 – Production Scenario)

A payment provider changes its callback URL structure shortly before release. How would you minimize disruption while supporting both old and new callback formats?

### Topic 15: Bundle Size Optimization
1. (Level 4 – Performance)

Your Flutter Web application's bundle size has grown beyond acceptable limits. Walk through your optimization strategy.

2. (Level 3 – Production)

How would you identify which packages contribute most to bundle size growth?

3. (Level 4 – Architecture)

How would you use deferred imports to reduce the initial download size of a banking application?

4. (Level 4 – Performance)

What trade-offs would you consider when introducing lazy loading for feature modules?

5. (Level 3 – Production)

Large fonts, images, and PDF assets significantly increase application size. How would you optimize asset delivery?

6. (Level 4 – Performance)

How would you monitor bundle size growth as part of your CI/CD pipeline?

7. (Level 4 – Architecture)

Your application contains several unused transitive dependencies. How would you identify and safely remove them?

8. (Level 3 – Debugging)

After enabling tree shaking, a production feature unexpectedly stops working. How would you diagnose the issue?

9. (Level 5 – Leadership)

How would you establish organization-wide standards for monitoring and controlling bundle size across multiple Flutter applications?

10. (Level 5 – Production Scenario)

Following a major release, the application's download size increases by 40%, causing slower onboarding in low-bandwidth regions. How would you investigate the regression, prioritize optimizations, and measure success?

### Topic 16: Cold Start Optimization
1. (Level 4 – Performance)

Your banking application takes 5–6 seconds to launch on mid-range Android devices. Walk through your approach to identify the biggest contributors to startup latency and prioritize optimizations.

2. (Level 4 – Architecture)

How would you decide which services should initialize during application startup versus being initialized lazily after the first screen loads?

3. (Level 3 – Production)

Application startup time increased by 40% after integrating analytics, crash reporting, remote config, and multiple banking SDKs. How would you isolate the regression?

4. (Level 4 – Performance)

How would you measure cold start, warm start, and hot start times across Android, iOS, and Flutter Web?

5. (Level 3 – Debugging)

The splash screen remains visible much longer on Android than on iOS. Describe your debugging process.

6. (Level 4 – Architecture)

How would you design dependency injection so that heavy services are created only when first required rather than during application startup?

7. (Level 4 – Performance)

What Flutter DevTools or platform-specific profiling tools would you use to analyze startup performance, and what metrics would you monitor?

8. (Level 4 – Optimization)

Your application loads user profile, notifications, feature flags, and dashboard data during startup. How would you restructure these calls to improve perceived performance?

9. (Level 5 – Leadership)

Your organization has established a requirement that cold start time must remain below two seconds. How would you enforce this across multiple development teams?

10. (Level 5 – Production Scenario)

A production release causes startup time to double for Android users but not iOS users. How would you coordinate investigation, rollback decisions, and long-term prevention?

### Topic 17: Memory Leak Profiling
1. (Level 4 – Debugging)

Users report that the application becomes progressively slower after navigating between several screens. How would you determine whether the issue is caused by a memory leak?

2. (Level 3 – Production)

A Flutter screen displaying transaction history consumes increasing amounts of memory over time. What potential causes would you investigate?

3. (Level 4 – Performance)

How would you identify leaked Streams, StreamSubscriptions, Timers, AnimationControllers, and ScrollControllers in a large application?

4. (Level 4 – Debugging)

Flutter DevTools shows continuously increasing heap usage after every navigation. Walk through your investigation process.

5. (Level 3 – Production)

A dashboard displays thousands of customer records and images. How would you optimize image caching and memory consumption?

6. (Level 4 – Architecture)

How would you establish coding guidelines that minimize memory leaks across a large Flutter codebase?

7. (Level 4 – Performance)

Explain how retained widget trees and improperly scoped providers can cause memory leaks in Flutter.

8. (Level 4 – Debugging)

Memory usage increases only on Flutter Web after prolonged usage. How would your debugging strategy differ from Android and iOS?

9. (Level 5 – Leadership)

How would you integrate memory profiling into your team's release process to prevent regressions before production?

10. (Level 5 – Production Scenario)

A production crash is traced to excessive memory consumption after a recent feature release. Describe your incident response and long-term prevention strategy.

### Topic 18: CI/CD
1. (Level 4 – Architecture)

Design a CI/CD pipeline that builds, tests, signs, and deploys Flutter applications to Android, iOS, and Flutter Web.

2. (Level 3 – Production)

How would you structure your pipeline so that code quality issues are detected before expensive platform builds begin?

3. (Level 4 – Architecture)

Your application supports multiple environments (Development, QA, UAT, Production). How would you manage configuration securely across all environments?

4. (Level 4 – Automation)

What automated quality gates would you enforce before allowing a release to production?

5. (Level 3 – Production)

A release build succeeds locally but consistently fails in CI. How would you investigate environment-specific failures?

6. (Level 4 – Security)

How would you securely manage signing certificates, API keys, and secrets within your CI/CD pipeline?

7. (Level 4 – Deployment)

Describe your release strategy for minimizing deployment risk to production users (e.g., phased rollouts, staged deployments).

8. (Level 4 – Monitoring)

Which metrics would you monitor immediately after every production deployment to detect regressions quickly?

9. (Level 5 – Leadership)

Multiple squads share the same CI/CD infrastructure but require different release schedules. How would you design a scalable pipeline architecture?

10. (Level 5 – Production Scenario)

A critical production bug is discovered shortly after deployment. Explain your rollback strategy while preserving auditability and minimizing customer impact.

### Topic 19: RFC (Request for Comments) & Technical Design Documents
1. (Level 4 – Architecture)

Before introducing a new payment gateway, what sections would you include in an RFC to ensure all stakeholders can evaluate the proposal?

2. (Level 4 – Leadership)

How would you compare multiple architectural options in an RFC while presenting clear trade-offs rather than personal preferences?

3. (Level 3 – Production)

A reviewer disagrees with your proposed architecture. How would you address technical feedback while maintaining project momentum?

4. (Level 4 – Governance)

What criteria would you use to determine whether a technical change requires a formal RFC versus a simpler design discussion?

5. (Level 4 – Documentation)

How would you document assumptions, risks, dependencies, and rollback strategies in an architectural proposal?

6. (Level 3 – Collaboration)

How would you encourage meaningful engineering feedback during RFC reviews instead of superficial approvals?

7. (Level 4 – Architecture)

Your RFC proposes migrating from a monolith to feature packages. What evidence and success metrics would strengthen your proposal?

8. (Level 4 – Decision Making)

How would you document architectural decisions so that future engineers understand why certain trade-offs were made?

9. (Level 5 – Leadership)

How would you establish an RFC culture across engineering teams that encourages thoughtful technical discussions without slowing delivery?

10. (Level 5 – Production Scenario)

A previous RFC resulted in an architectural decision that later proved incorrect. How would you revise the process to improve future decision-making?

### Topic 20: Code Review Leadership
1. (Level 4 – Leadership)

What criteria do you use when reviewing Flutter code beyond correctness, such as architecture, maintainability, performance, and security?

2. (Level 3 – Production)

A pull request introduces working code but violates architectural boundaries. How would you provide constructive feedback?

3. (Level 4 – Governance)

How would you create a standardized code review checklist for a Flutter engineering team?

4. (Level 4 – Performance)

What common Flutter performance issues do you actively look for during code reviews?

5. (Level 3 – Security)

Which security vulnerabilities can often be detected during code reviews in Flutter applications?

6. (Level 4 – Architecture)

How would you review a feature to ensure it follows Clean Architecture and does not introduce unnecessary coupling?

7. (Level 4 – Mentorship)

A junior developer repeatedly submits pull requests requiring significant rework. How would you help them improve while maintaining delivery timelines?

8. (Level 4 – Collaboration)

Two senior engineers disagree during code review over architectural decisions. How would you facilitate a productive resolution?

9. (Level 5 – Leadership)

How would you measure the effectiveness of your code review process and identify opportunities for improvement?

10. (Level 5 – Production Scenario)

Despite multiple code reviews, a severe production bug reaches customers. How would you conduct a blameless retrospective and improve the review process to prevent similar issues?

### Topic 21: Coding Standards & Engineering Governance
1. (Level 4 – Leadership)

Your organization has multiple Flutter teams, each following different coding conventions and project structures. How would you establish organization-wide coding standards without slowing feature delivery?

2. (Level 4 – Architecture)

How would you define folder structure, naming conventions, and dependency boundaries for a large Flutter application using Clean Architecture and feature modularization?

3. (Level 3 – Production)

A team frequently bypasses lint warnings to accelerate development. How would you address this without negatively impacting engineering morale?

4. (Level 4 – Governance)

Which static analysis rules would you enforce for Flutter applications to improve maintainability, performance, and security?

5. (Level 4 – Quality)

How would you ensure all new features follow the same architectural conventions, error-handling strategy, and dependency injection patterns?

6. (Level 3 – Production)

During code reviews, different reviewers provide conflicting guidance. How would you reduce inconsistency across the team?

7. (Level 4 – Architecture)

How would you evolve coding standards as the application grows without forcing unnecessary refactoring of stable modules?

8. (Level 4 – Leadership)

How would you measure whether coding standards are actually improving code quality rather than becoming a compliance exercise?

9. (Level 5 – Governance)

How would you establish an Architecture Review Board (ARB) for Flutter projects, and what types of changes would require ARB approval?

10. (Level 5 – Production Scenario)

After acquiring another company, your team inherits a large Flutter application with completely different architectural practices. How would you standardize the codebase while continuing active feature development?

### Topic 22: Flutter Web Deployment
1. (Level 4 – Architecture)

Design a production deployment strategy for a Flutter Web banking application that supports zero-downtime deployments and efficient caching.

2. (Level 3 – Production)

Users continue receiving outdated JavaScript bundles after a new deployment. How would you investigate browser caching, CDN behavior, and service worker configuration?

3. (Level 4 – Performance)

How would you configure cache headers for Flutter Web assets to balance fast loading with reliable updates?

4. (Level 4 – Architecture)

How would you design asset versioning and cache-busting mechanisms to ensure users always receive the latest release?

5. (Level 3 – Production)

A deployment works correctly in Chrome but fails for Safari users due to cached assets. What debugging steps would you take?

6. (Level 4 – Security)

What security considerations would you address when deploying a Flutter Web application behind a reverse proxy or CDN?

7. (Level 4 – Performance)

How would you optimize delivery of large Flutter Web applications for users with limited bandwidth?

8. (Level 4 – Monitoring)

What deployment metrics would you monitor after every release to quickly detect web-specific regressions?

9. (Level 5 – Leadership)

Your organization serves millions of users globally. How would you design a scalable deployment architecture supporting multiple regions while minimizing latency?

10. (Level 5 – Production Scenario)

A deployment accidentally serves incompatible asset versions, causing blank screens for thousands of users. Walk through your incident response and recovery plan.

### Topic 23: Production Observability
1. (Level 4 – Architecture)

Design an observability strategy for a Flutter banking application covering logging, metrics, tracing, and crash reporting.

2. (Level 3 – Production)

A production crash affects only 2% of Android devices. How would you prioritize investigation using crash analytics?

3. (Level 4 – Monitoring)

What business metrics would you monitor in addition to technical metrics for a financial application?

4. (Level 4 – Architecture)

How would you design structured logging so that logs remain useful for debugging while avoiding exposure of sensitive customer information?

5. (Level 3 – Production)

A payment occasionally fails, but application logs contain no useful information. How would you improve observability for future incidents?

6. (Level 4 – Performance)

How would you trace a transaction across Flutter, backend APIs, payment gateways, and third-party KYC providers?

7. (Level 4 – Reliability)

How would you distinguish between application bugs, backend failures, third-party service issues, and network instability using telemetry?

8. (Level 4 – Monitoring)

What alerts would you configure for a Flutter banking application to detect production incidents before customers report them?

9. (Level 5 – Leadership)

How would you establish engineering KPIs around application reliability, crash-free sessions, startup performance, and payment success rate?

10. (Level 5 – Production Scenario)

A production outage affects only Flutter Web users in one geographic region. How would you use observability data to isolate the root cause?

### Topic 24: Multi-Squad Development & Technical Leadership
1. (Level 5 – Architecture)

Your Flutter platform is developed by five independent squads. How would you define ownership boundaries while preventing duplication of effort?

2. (Level 4 – Governance)

How would you manage shared packages so that one team's release does not unintentionally break another team's application?

3. (Level 4 – Architecture)

How would you establish API contracts between independently developed feature modules?

4. (Level 3 – Collaboration)

Two squads need incompatible changes to the same shared component. How would you facilitate a solution that minimizes long-term maintenance costs?

5. (Level 4 – Delivery)

How would you coordinate large architectural changes across multiple teams without blocking feature delivery?

6. (Level 4 – Governance)

What engineering processes would you establish to ensure consistent architecture across multiple squads?

7. (Level 4 – Leadership)

How would you mentor senior developers to become architecture owners rather than relying on a single technical lead?

8. (Level 4 – Planning)

How would you balance technical debt reduction with aggressive product delivery timelines across multiple teams?

9. (Level 5 – Leadership)

How would you measure engineering effectiveness across squads beyond simple feature velocity?

10. (Level 5 – Production Scenario)

A shared infrastructure package introduces a regression affecting several independently developed applications. Describe your coordination strategy for investigation, communication, and recovery.

### Topic 25: Banking-Specific Production Scenarios
1. (Level 5 – Production)

A loan application is interrupted halfway because the device loses connectivity. Describe how you would design the application so the customer can seamlessly continue after reconnecting.

2. (Level 4 – Production)

A customer completes KYC successfully, but the backend fails before persisting the result. How would you recover without forcing the customer to repeat verification?

3. (Level 5 – Architecture)

A payment succeeds at the bank but the gateway callback is delayed by several minutes. How would you ensure consistent transaction state across all systems?

4. (Level 4 – Reliability)

Credit Bureau responses occasionally time out while loan eligibility is being calculated. How would you prevent this from degrading the overall customer experience?

5. (Level 5 – Architecture)

Design an offline-first loan onboarding journey where users can complete forms, capture documents, and resume synchronization automatically when connectivity returns.

6. (Level 4 – Security)

How would you ensure sensitive customer information remains protected throughout the complete KYC, payment, and loan approval journey?

7. (Level 4 – Performance)

Thousands of users simultaneously submit loan applications during a promotional campaign. Which client-side optimizations would you implement to maintain responsiveness?

8. (Level 5 – Incident Management)

A third-party payment gateway experiences intermittent failures during peak business hours. How would you maintain service continuity while minimizing customer impact?

9. (Level 5 – Architecture)

Design an audit logging strategy that satisfies regulatory requirements while avoiding unnecessary performance overhead.

10. (Level 5 – Leadership)

You are responsible for the Flutter platform supporting Loans, Credit Cards, Insurance, and Rewards. What architectural principles, engineering standards, and governance processes would you establish to ensure the platform remains scalable for the next five years?