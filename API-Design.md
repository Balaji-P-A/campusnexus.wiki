[[HOME]]

# API Design

## Base URL

/api/v1

## Key Endpoints

### Auth
- POST /auth/signup
- POST /auth/login

### Profile
- GET /me
- PATCH /me/profile

### Opportunities
- GET /opportunities
- GET /opportunities/{id}

### Drafts
- POST /opportunities/{id}/drafts

### Admin
- GET /admin/opportunities/pending
- POST /admin/opportunities/{id}/approve

## Principles

- REST-first
- JSON responses
- Pagination enabled
- Consistent error handling