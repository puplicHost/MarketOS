# Platform Configuration Rules

Version: 1.0

Status: Required

This document defines how MarketOS manages platform configuration.

These rules are mandatory.

The platform must be configurable without modifying the source code.

---

# Core Principle

MarketOS is configuration-driven.

Running the platform should never depend on hardcoded values.

Business configuration belongs to the platform, not the code.

---

# Configuration Priority

Every configurable value must follow this priority:

Platform Database Settings

↓

Environment Variables (.env)

↓

Disabled

If a value exists in the database, it always overrides the .env value.

The .env file acts as a safe fallback only.

---

# No Hardcoded Values

The following must NEVER be hardcoded inside the application:

- API Keys
- Secrets
- URLs
- Plan Prices
- Feature Limits
- Trial Duration
- Storage Limits
- AI Limits
- Business Rules
- Provider Selection

Everything must come from configuration.

---

# Owner Settings

The Platform Owner controls the platform from:

Owner Dashboard

↓

Settings

The Settings module becomes the control center of the SaaS.

No deployment should be required for configuration changes.

---

# Settings Structure

Owner Settings should contain at minimum:

General

Authentication

AI Providers

Social Providers

Payment Providers

Storage

Email

Security

Branding

Feature Flags

System

---

# AI Providers

Supported providers should be configurable.

Example:

OpenAI

Claude

Nara Router

Gemini

Each provider should support:

- Enabled
- API Key
- Base URL
- Default Model
- Max Tokens
- Temperature
- Timeout

No provider should be hardcoded.

---

# Social Providers

Every social platform should be configurable.

Example:

Meta

Instagram

Facebook

TikTok

LinkedIn

X (Twitter)

Each provider should support:

- Enabled
- Client ID
- Client Secret
- Redirect URL
- Webhook Token
- API Version

---

# Payment Providers

Payment gateways must be configurable.

Example:

Paymob

Stripe

PayPal

Future providers

Configuration includes:

- Enabled
- Public Key
- Secret Key
- Webhook Secret
- Environment (Sandbox / Production)

Switching providers should require zero code changes.

---

# Storage Providers

Storage must be provider-driven.

Supported examples:

Cloudinary

AWS S3

Cloudflare R2

MinIO

Each provider should support:

- Enabled
- Credentials
- Default Folder
- CDN URL
- Region

---

# Email Providers

Email services should be configurable.

Examples:

Resend

SendGrid

Mailgun

SMTP

Each provider should support:

- Enabled
- API Key
- Domain
- From Email
- Reply-To

---

# Feature Flags

Every optional feature should be toggleable.

Examples:

AI

Publishing

Analytics

Invitations

Public API

Experimental Features

The Owner should enable or disable features without redeploying.

---

# Business Configuration

Business values must never exist inside the source code.

Examples:

Free Plan Limits

Trial Days

Workspace Limits

Member Limits

AI Request Limits

Storage Limits

Maximum Posts

Upload Size

Prices

Currencies

Taxes

Discounts

Everything belongs to configuration.

---

# Runtime Configuration

Changing any platform setting should NOT require:

- Source code changes
- Build
- Deployment
- Server restart (when possible)

Changes should become effective immediately or after cache refresh.

---

# Secrets

Secrets must never be exposed.

Rules:

- Encrypt sensitive values before storing.
- Never return secrets to the frontend.
- Display masked values only.
- Allow replacement, never reveal full values.

Example:

sk_live_xxxxxxxxx123

Not:

sk_live_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

---

# Health Checks

Every provider should expose its status.

Example:

Cloudinary

Connected

Last Checked

Meta

Authentication Failed

Paymob

Ready

Resend

Disconnected

The Owner should immediately know when a provider fails.

---

# Provider Abstraction

Application code must never depend directly on a specific provider.

Instead:

Application

↓

Provider Interface

↓

Configured Provider

This allows replacing providers without rewriting business logic.

---

# Production Ready

Before production launch, the platform owner should be able to configure:

AI

Storage

Payments

Email

Social APIs

Security

Branding

Feature Flags

Entirely from the Owner Dashboard.

No source code changes should be required.

---

# Data Integrity

Production dashboards must display real platform data.

Hardcoded datasets are forbidden.

Allowed states:

- Loading
- Empty
- Error

Placeholder UI is acceptable during development.

Fake production data is not.

---

# MVP Scope

The MVP does not need every provider.

However, the architecture must support adding providers later without redesigning the system.

Examples:

Today:

Cloudinary

Tomorrow:

Cloudflare R2

No business logic changes required.

---

# Future Expansion

Every new integration must follow these rules.

Never create provider-specific logic inside business modules.

Always build through configuration and provider abstraction.

---

# Golden Rules

1. Everything configurable.
2. Nothing business-critical is hardcoded.
3. Database configuration overrides .env.
4. .env is a fallback, not the primary source.
5. Secrets are encrypted and never exposed.
6. Every provider has a health check.
7. Providers are replaceable.
8. Production configuration never requires code changes.
9. Business rules belong to configuration, not source code.
10. MarketOS is configuration-driven.