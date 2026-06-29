# ORBIT Architecture Overview

## Hybrid Model

ORBIT uses a split architecture:

### WordPress Layer

The WordPress layer is responsible for:

- Public marketing pages.
- SEO content.
- Blog and magazine-style articles.
- Waitlist and lead capture.
- Basic calls-to-action into the app.
- Public support/help pages.

It should not store sensitive member matching, messaging or verification data.

### Pure PHP App Layer

The PHP app is responsible for:

- Authentication.
- Member profiles.
- Intent preferences.
- Psychological onboarding.
- Matching.
- Trust score logic.
- Messaging.
- Subscriptions.
- Reports and moderation.
- Admin dashboard.

## Suggested Domains

- `orbit.example.com` or root domain for WordPress.
- `app.orbit.example.com` for the PHP app.

This separation keeps marketing flexible and protects the product from WordPress plugin/theme instability.

## Services

- Database: MySQL or MariaDB.
- Payments: Stripe first, PayPal later.
- AI: optional controlled service layer.
- Email: transactional provider such as Postmark, Mailgun or SES.
- Media: local storage for MVP, object storage later.

## Security Principles

- No plain-text secrets in the repository.
- Passwords hashed with PHP `password_hash()`.
- Prepared statements only.
- CSRF protection for forms.
- Rate limits on login, registration and messaging.
- Moderation and report workflows from day one.
- Age-gating and strict consent-led policies for adult/intimacy intent categories.
