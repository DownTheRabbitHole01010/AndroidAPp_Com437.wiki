**Babysitter Connect - Final Term Project Report.**

____** I.Project Description** ____
Babysitter Connect is a mobile application developed for Android that serves as a secure and efficient platform connecting parents with local babysitters. The app facilitates quick discovery, vetting, and booking of trustworthy childcare providers while empowering babysitters to showcase their qualifications and secure job opportunities. Key emphases include user safety through multi-layered verification (social media linking and phone-based OTP), real-time communication features, and intuitive navigation tailored to two distinct user roles: parents and babysitters. The application leverages modern Android development practices, including Jetpack Compose for the user interface, Firebase for backend services, and SMS integration for reliable notifications and authentication in low-connectivity scenarios.

____**II. Problem Addressing**____
A. Challenges for Parents: 
* Difficulty locating reliable babysitters on short notice, especially for urgent or last-minute needs.
* Safety concerns stemming from inadequate vetting, unclear references, or unverified credentials.
* Inefficient communication and fragmented review systems across disparate platforms.

B. Challenges for Babysitters:
* Limited exposure and difficulty finding consistent job opportunities in local areas.
* Challenges in professionally presenting experience, skills, and references without a centralized platform.
* Lack of tools to build credibility and receive fair compensation or feedback.

The application addresses these issues by providing a dedicated, location-aware marketplace with robust verification, rating systems, and direct communication channels.

___**III. Platform**___

**A. Primary Platform**

*Android (Minimum SDK 24, Target SDK 35) – Ensures broad compatibility across modern devices.

**B. Future Expansions**
* Phase 2: iOS implementation using cross-platform considerations (e.g., Kotlin Multiplatform or Flutter migration).
* Phase 3: Web-based dashboard for administrative oversight and cross-device access.

___**IV. Front/Back-End Support**___
**A. Front-End**
* Built with Jetpack Compose for declarative, responsive UI components.
* Material Design 3 theming for consistent, modern aesthetics.
* Role-based navigation with separate flows for parents and babysitters.
* Incorporation of specialized Android components: DialogFragment for confirmations, ImageSwitcher for profile photo galleries, RecyclerView for dynamic lists, and options/context menus for contextual actions.

**B. Back-End**
* Firebase Suite:
* Firebase Authentication (Phone Auth for OTP, Google/Sign-in options).
* Firestore for secure storage of user profiles, reviews, bookings, and message metadata.
* Cloud Functions for server-side logic (matching algorithm, notification triggers).
* Firebase Cloud Messaging (primary) with SMS fallback for critical alerts.
* Location services via Fused Location Provider for proximity-based searches.
* Integration with external APIs for social verification (Meta platforms) and potential payment gateways (Stripe).

___**V. Functionality**___

**A. Core Features**

1.User Registration and Profiles  
* Role selection (Parent/Babysitter) during onboarding.  
* Phone number verification via SMS OTP.  
* Profile creation with photos, bio, skills, availability calendar, and social media linking.
2.Search and Matching  
* Location-based search with advanced filters (skills, ratings, availability, urgent needs).  
* Algorithmic recommendations powered by Cloud Functions.
3.Verification and Trust  
* Mandatory phone OTP and optional social media badges.  
* Future extensibility for background check integration.
4.Communication  
* In-app real-time chat.  
* SMS intent handoff for direct texting; automated SMS notifications for bookings, proximity alerts, and confirmations.
5.Reviews and Ratings  
* Post-service feedback with moderated reviews and photo attachments.
6.Booking and Management  
* Calendar-based scheduling with current date defaults.  
* Options/context menus for actions (share, favorite, report).  
* Secure booking flow with DialogFragment confirmations.

B. **Additional Android-Specific Implementations**
* ImageSwitcher for smooth profile gallery transitions.
* Broadcast receivers for SMS delivery tracking.
* Runtime permission handling for SMS, location, and storage.

____**VI. Design (Wireframes)**____
* Prototyped in Figma with comprehensive flows covering onboarding, role dashboards, search results, profile views, chat interfaces, and verification screens.
* Key Screens:Landing/Role Selection: Clean entry with parent/babysitter options.
* Parent Dashboard: Prominent search bar, filtered lists (RecyclerView), favorites section.
* Babysitter Dashboard: Job requests, profile stats, availability calendar.
* Profile Gallery: ImageSwitcher implementation for animated photo viewing.
* Dialogs: Modal confirmations for bookings and reports using DialogFragment.
* Emphasis on intuitive navigation, accessibility, and mobile-first responsiveness.
* Full prototype available in project repository (Figma links to be embedded in GitHub Wiki).

____**VII. Project Documentation on GitHub**____ The complete project outline, changelog, and supporting documentation are maintained in the GitHub repository:
* README.md: Contains the primary project overview and setup instructions.
* Wiki: Detailed pages including this final outline report, version history, wireframe descriptions, and component mappings.
* Repository Link: https://github.com/DownTheRabbitHole01010/AndroidAPp_Com437
* Wiki Link: https://github.com/DownTheRabbitHole01010/AndroidAPp_Com437.wiki.git

This formal report represents the culmination of iterative development across the term, incorporating feedback and topics from weekly submissions (M5 included). The organized structure ensures readability, logical flow, and professional presentation suitable for stakeholder review.

**Attached/Submitted Separately:**
* Downloaded copy of GitHub README.md (as PDF/Markdown export).
* Direct link to live GitHub README and Wiki pages.

