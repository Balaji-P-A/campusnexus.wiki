[[HOME]]

# UI / UX Design

This document defines the UI and UX principles, layout system, and screen structure for CampusNexus.

The design focuses on **speed, clarity, and action-first workflows** to help students move from discovery to application with minimal friction.

---

## 🎯 Design Goals

- Reduce time from discovery → application
- Keep interfaces simple and distraction-free
- Make eligibility and actions instantly clear
- Ensure mobile-friendly and responsive layouts
- Guide users with clear primary actions

---

## 🧠 Design Principles

### 1. One Task Per Screen
Each screen should focus on a single primary action.

### 2. Clear Primary CTA
Every screen must have one dominant action (e.g., "Generate Draft").

### 3. Low Cognitive Load
- Avoid clutter
- Use whitespace effectively
- Keep content scannable

### 4. Explainability
- Match scores must show reasons
- AI outputs must be editable

### 5. Progressive Disclosure
- Show only essential info first
- Expand details when needed

---

## 🧱 Layout System

### App Shell

**Top Bar**
- Logo
- Global search
- Notifications
- Profile menu

**Navigation**
- Desktop: Left sidebar
- Mobile: Bottom navigation

**Primary Sections**
- Home
- Search
- Saved
- Deadlines
- Profile

---

## 📱 Student App Screens

### 🔐 Authentication & Onboarding

- Welcome / Sign in
- Sign up
- Verify college email
- Profile setup (basic info)
- Skills & interests
- Resume upload
- Profile completion review

---

### 🏠 Core Experience

#### 1. Home Dashboard
- Greeting
- Recommended opportunities
- Upcoming deadlines
- Quick actions

#### 2. Opportunity Feed
- Search bar
- Filters (type, deadline, location)
- Opportunity cards
- Match score preview

#### 3. Opportunity Detail
- Title and organization
- Match score (with explanation)
- Eligibility checklist
- Description
- Apply button
- Generate Draft CTA

---

### 🤖 AI Workflow

#### 4. AI Draft Generator
- Opportunity summary
- Profile snapshot
- Draft type selection
- Generate button

#### 5. Draft Editor
- Editable text area
- Suggestions
- Save draft
- Export options

#### 6. Export Confirmation
- Download options (PDF/DOCX)
- Copy to clipboard

---

### 📌 Tracking & Management

#### 7. Saved Opportunities
- List of saved items
- Sort by deadline or relevance
- Quick actions (unsave, draft)

#### 8. Deadline Tracker
- Timeline view
- Upcoming deadlines
- Reminder status

#### 9. Applications / Drafts Dashboard
- Drafts
- In progress
- Submitted

---

### 👤 Profile & Settings

- View profile
- Edit profile
- Resume management
- Notification settings
- Privacy controls

---

## 🧑‍💼 Admin UI

### Key Screens

- Admin Dashboard
- Opportunity Submission Queue
- Create/Edit Opportunity
- Moderation Panel
- Analytics View

### Design Focus

- Fast review workflow
- Clear approve/reject actions
- Minimal but functional UI

---

## 🧑‍💻 Employer UI

### Key Screens

- Employer login
- Organization profile
- Submit opportunity form
- Submission status page

### Design Focus

- Simple form-based flow
- Minimal friction
- Clear status visibility

---

## 🧩 Core Components

- Opportunity Card
- Match Score Badge
- Eligibility Checklist
- Filter Chips
- Status Tags
- Draft Editor
- Notification Banner

---

## 🎨 Design System

### Colors
- Neutral background (white / light gray)
- Primary accent color (blue or indigo)
- Minimal use of status colors:
  - Green → success
  - Red → error
  - Yellow → warning

### Typography
- Clear hierarchy:
  - Heading
  - Subheading
  - Body
- Avoid long text blocks

### Spacing
- Generous padding
- Card-based layout
- Consistent margins

---

## 📭 Empty States

Structure:
- Title
- Short explanation
- One primary action

Examples:

- "No opportunities saved yet" → Explore feed
- "No deadlines tracked" → Save an opportunity
- "No drafts yet" → Generate a draft

---

## ⚠️ Error States

Structure:
1. What happened
2. What to do next
3. Data safety reassurance

Examples:

- "We couldn’t load your opportunities"
- "Try again"
- "Your saved items are safe"

---

## 🔁 Key Interaction Rules

### Matching
- Always show score with explanation
- Never show score without context

### AI
- One-click generation
- Always editable
- Fallback to generic draft if needed

### Saving & Deadlines
- Saving enables tracking
- Fixed reminder schedule (7/3/1 days)

### Profile Completion
- Encourage, don’t block
- Show benefits of completion

---

## 🚀 MVP Design Priorities

Focus on these screens first:

1. Sign in / Sign up  
2. Profile setup  
3. Dashboard  
4. Opportunity feed  
5. Opportunity detail  
6. AI draft generator  
7. Draft editor  
8. Saved opportunities  
9. Deadline tracker  
10. Admin submission queue  

---

## 📐 Design Philosophy Summary

CampusNexus UI should feel:

- Fast
- Focused
- Action-oriented
- Minimal
- Practical

The goal is not visual complexity —  
the goal is **helping students take action quickly**.