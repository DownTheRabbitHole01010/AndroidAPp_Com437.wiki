**** Project Description: ****
An Android-based application designed to connect parents with local babysitters. Provides a secure, efficient platform where parents can quickly find, vet, and book trustworthy babysitters while giving babysitters a reliable way to showcase their skills and secure jobs. Incorporates social media verification and now SMS-based notifications and OTP verification for enhanced trust and real-time communication.

**** Problem Addressing: ****
-Challenges for Parents: Last-minute babysitter searches, safety concerns, unreliable references, and delayed communication.
-Challenges for Babysitters: Limited visibility, difficulty proving credibility, and inconsistent job opportunities.

**** Platform: ****
-Primary: Android (minimum SDK 24, target SDK 35)
-Future expansions: iOS (Phase 2), Web dashboard for parents/babysitters (Phase 3)

**** Front/Back-end Support: ****
-Front End: Jetpack Compose for modern, responsive UI with separate parent and babysitter flows. Material 3 design system. Use of specialized fragments (DialogFragment for booking confirmations, PreferenceFragmentCompat for settings, ListFragment/RecyclerView with custom adapters for search results).
-Back End: Firebase Authentication, Firestore for profiles/reviews/bookings, Firebase Cloud Messaging (fallback to SMS when push fails), Cloud Functions for matching algorithm and background SMS triggers.

**** Updated & Expanded Functionality (Week 4 Additions Highlighted): 
-1. User Registration and Profiles – Enhanced with phone number verification via SMS OTP (in addition to social login).
-2. Search and Filter – Location-based (FusedLocationProvider), skill filters, availability calendar, ratings, and now “urgent need” filter that triggers SMS alerts to nearby available sitters.
-3. Verification System – Social media linking (Instagram/Facebook) + SMS-based phone verification + future background check badge.
-4. Review and Rating System – Post-job reviews with photo uploads and moderated content.
-5. Real-time Communication – In-app chat (Firebase) + quick SMS fallback via Intent to default messaging app for urgent or offline scenarios.
-6. SMS Integration (New in v1.0) – Automatic SMS notifications for booking confirmations, job requests, cancellation alerts, and proximity reminders (“Your sitter is 5 minutes away”). Uses SmsManager for direct sends (verification codes) and Intent-based handoff for parent–sitter direct texting to leverage system MMS/RCS capabilities.
-7. Booking System – Calendar integration with date selection (using current date defaults), time slots, and secure Stripe/PayPal payments (Phase 2).
-8. Options Menu & Context Menu – Implemented in profiles and job lists: share profile, report user, add to favorites (long-press context menu), settings access via options menu.
-9. ImageSwitcher – Used in babysitter profile gallery for smooth animated transitions between multiple photos.

**** Design/Wireframes Update: ****
-All major screens now prototyped in Figma (link to be added to GitHub Wiki next week). Added flows for SMS permission requests, OTP verification screen, and notification consent dialog using DialogFragment.

**** New Section: Integrated Android Components (Week 4 Focus) ****
-DialogFragment → Booking confirmation, cancellation, and report dialogs  
-PreferenceFragmentCompat → User settings (notifications, distance radius, SMS consent)  
-ListFragment/RecyclerView → Search results and job history  
-ImageSwitcher → Profile photo carousel  
-Options Menu → Global actions (profile, settings, logout, help)  
-Context Menu → Long-press on sitter cards (message via SMS intent, favorite, share, block)  
-SMS Handling → Intent-based for user-initiated texts; SmsManager + BroadcastReceiver for automated delivery tracking and incoming message processing (e.g., auto-confirm via code)

Changes This Submission (Week 4 - November 30, 2025)
-Added full SMS integration strategy with clear distinction between direct sends (OTP, alerts) and intent handoff (chat fallback).  
-Incorporated specialized fragments, menus, and ImageSwitcher based on coursework.  
-Expanded verification to include mandatory phone + SMS OTP.  
-Introduced automated notifications for urgency and proximity.  
-Shifted UI framework decision to Jetpack Compose (previously XML-only consideration).  
-Added detailed component mapping section to demonstrate practical application of recent topics.

****************Version Changelog********************************

v0.1 – Week 1 Initial concept, problem statement, basic features outline.
v0.2 – Week 2 Added user flows, search/filter, social verification, review system, basic wireframe descriptions.
v0.3 – Week 3 Introduced backend choices (Firebase), in-app chat, booking/payment plans, separate parent/sitter dashboards.
v1.0 – Week 6 (Current) Major expansion: SMS integration for OTP and notifications, specialized fragments, options/context menus, ImageSwitcher, Compose adoption, detailed component implementation plan.
v1.1 – (Planned Week 6-8) Add RecyclerView + ViewPager2 for job history, explicit permission handling flows, unit tests for SMS and booking logic, full Figma prototype upload.
v2.0 – (Planned Final) Complete MVP with Firebase backend, location services, payment integration, and beta testing preparation.

