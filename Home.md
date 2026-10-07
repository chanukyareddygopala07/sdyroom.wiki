Welcome to the sdyroom wiki!

Study together. Stay accountable. Achieve more.

SdyRoom is an India-focused study-together platform designed for students preparing for JEE, NEET, university examinations, semester exams, competitive exams, and other academic goals.

The goal is simple:

Make studying alone feel less alone.

SdyRoom combines virtual study rooms, accountability, goals, timers, public room discovery, private collaboration, and future AI-powered study assistance into one platform.
Vision

Students often have access to unlimited educational content, but struggle with:

Maintaining consistent study habits
Staying focused for long sessions
Finding motivated study partners
Tracking meaningful progress
Staying accountable
Collaborating without exposing personal contact information
Organizing study resources
SdyRoom is designed to solve these problems through a privacy-first virtual study environment.

Core Features:
Study Rooms

Create or join dedicated virtual rooms for studying.

Examples:

JEE Mathematics
NEET Biology
Java Programming
Data Structures
Semester Preparation
GATE Preparation

Each room can provide a focused environment around a particular subject or goal.
Public Room Discovery

Authenticated students can discover public study rooms.

Users can:

Browse rooms
Search rooms
View public room information
Join suitable study communities

Private rooms remain protected from unauthorized information disclosure.
Study Sessions

SdyRoom is designed around focused study sessions with:

Timers
Study goals
Session tracking
Accountability
Consistent study habits

Goals:
Students can define what they want to accomplish during a study session.

For example:
Complete 30 DSA problems or Finish Chapter 5 of Organic Chemistry
Privacy-First Collaboration

SdyRoom is designed so students can collaborate without needing to exchange personal contact information.

The security model includes:

Authentication-gated room discovery
Row Level Security
Private-room protection
Non-member information disclosure prevention
Protected API responses
No unnecessary exposure of user information
Resource Sharing

The platform is designed to support private sharing of:

PDFs
Notes
Study materials
Documents

without requiring students to exchange personal contact details.
AI Roadmap

AI will be introduced as an enhancement to the study experience rather than as the foundation of the application.

Potential future capabilities include:

AI study planning
Personalized study schedules
Smart revision planning
Question generation
Document summarization
Study-session insights
Weak-topic identification
AI study assistant
Exam preparation recommendations

AI features will be designed around student usefulness, privacy, reliability, and cost efficiency.
Security Philosophy

Security is a first-class requirement of SdyRoom.

Important principles include:

Authentication before discovery

Unauthenticated users should not receive protected room information.

No private-room leakage

A user who is not a member of a private room should not be able to determine sensitive room details through APIs or database queries.

Database-level authorization

Security should not depend solely on frontend checks.

PostgreSQL Row Level Security is used to enforce authorization at the database layer.

Minimal API responses

APIs should return only the information required by the client.

Sensitive fields such as:

private ownership information
internal identifiers
service credentials
administrative secrets

must never be unnecessarily exposed.
Quality & Testing

SdyRoom uses automated testing to protect core functionality.

Testing covers areas including:

Unit tests
Integration tests
Authentication
Profile APIs
Room APIs
Membership authorization
Row Level Security
Room creation
Privacy boundaries
Build validation
Type checking
Linting
CI verification

Every major feature should ideally include tests before being considered complete.

Contributing

Contributions are welcome.

Before submitting a pull request:

Create a feature branch.
Make focused changes.
Add or update tests.
Run linting.
Run type checking.
Run the test suite.
Verify the production build.
Open a pull request with a clear description.

Security-sensitive changes should receive additional review.

Project Principles

SdyRoom follows several core principles:

1. Students first

Every feature should solve a real student problem.

2. Privacy by default

Students should control what information they expose.

3. Security at every layer

Authorization should be enforced by the backend and database, not just the UI.

4. Simple before smart

Reliable core functionality comes before unnecessary AI.

5. AI should assist, not replace

AI should help students learn and organize their work rather than become a substitute for learning.

6. Build for real users

Features should be designed around actual study behavior rather than purely technical demonstrations.

SdyRoom

A focused, private, and accountable place for students to study together.

Repository: chanukyareddygopala07/sdyroom

License: MIT

