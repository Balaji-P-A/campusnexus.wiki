[[HOME]]

# Admin Workflows

This page defines how admins interact with CampusNexus to manage and maintain the platform.

## 🎯 Purpose

Admins ensure:
- All opportunities are verified
- Platform quality is maintained
- Students see only relevant and accurate listings

---

## 🔄 Core Admin Flows

### 1. Admin Login

- Admin logs in via secure authentication
- Role-based access is verified
- Redirected to Admin Dashboard

---

### 2. Dashboard Overview

Admins can view:

- Total opportunities
- Pending submissions
- Active listings
- Flagged or reported listings
- Basic engagement metrics

### Key Actions

- Review submissions
- Create new opportunity
- View analytics

---

### 3. Opportunity Submission Review

#### Source of submissions:
- Employers
- Internal/admin entries

#### Workflow:

1. Open submission queue  
2. Select an opportunity  
3. Review:
   - Title
   - Description
   - Deadline
   - Eligibility criteria
   - Apply link  

4. Take action:
   - ✅ Approve → Publish to student feed  
   - ❌ Reject → Provide reason  
   - 🔁 Request changes → Send feedback  

---

### 4. Create / Edit Opportunity

Admins can manually add or edit listings.

#### Required Fields:
- Title
- Organization
- Category
- Description
- Deadline
- Eligibility criteria
- Apply link

#### Actions:
- Save as draft
- Publish immediately
- Update existing listing

---

### 5. Moderation & Quality Control

Admins ensure:

- No duplicate listings
- No spam or fake opportunities
- Deadlines are valid
- Links are working

#### Tools:
- Reported listings queue
- Edit / archive actions
- Duplicate detection (manual in MVP)

---

### 6. Opportunity Lifecycle

Each opportunity moves through states:

- `draft`
- `pending_review`
- `published`
- `archived`
- `rejected`

Admins control transitions between these states.

---

### 7. Analytics View

Admins can monitor:

- Number of active users
- Opportunities viewed
- Opportunities saved
- Drafts generated

### Purpose:
- Understand platform usage
- Improve opportunity quality

---

### 8. User Oversight (Basic MVP)

Admins can:

- View user list
- Verify college association
- Monitor suspicious activity (basic)

---

## ⚠️ Admin Rules

- Only verified opportunities should be published
- Always review eligibility criteria before approval
- Reject incomplete or misleading submissions
- Maintain consistency in categorization

---

## 🧠 Design Principles

- Fast moderation (low friction)
- Clear approve/reject actions
- Minimal but effective analytics
- No complex workflows in MVP

---

## 🚧 MVP Limitations

- No automated spam detection
- No bulk actions
- No advanced analytics dashboards
- No role hierarchy (single admin level)

---

## 🔗 Related Pages

- [[System-Architecture]]
- [[API-Design]]
- [[Database-Schema]]