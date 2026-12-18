# Implementation Plan and Acceptance Tracker

## M0 — Foundation
- [ ] Flask application factory and configuration
- [ ] Blueprints, base layout, responsive design system
- [ ] Docker Compose DynamoDB Local
- [ ] Dependency setup, environment example, logging
- [ ] Health check and CLI commands

## M1 — Authentication and roles
- [ ] Registration/login/logout
- [ ] Secure password hashing and CSRF
- [ ] Client/photographer/admin role authorization
- [ ] Development admin seed command
- [ ] Auth and access-control tests

## M2 — Photographer marketplace
- [ ] Photographer profile repository and service
- [ ] Browse/search/detail pages
- [ ] Photographer profile management
- [ ] Seed realistic demo photographers
- [ ] Marketplace tests

## M3 — Availability and booking engine
- [ ] Availability CRUD and validation
- [ ] Client booking creation/history/cancellation
- [ ] Photographer accept/reject workflow
- [ ] Conditional slot claim / conflict prevention
- [ ] Booking state transition and concurrency tests

## M4 — AWS integrations
- [ ] boto3 DynamoDB repository
- [ ] DynamoDB Local initialization and seed support
- [ ] SNS notification adapter and console adapter
- [ ] Booking lifecycle notification events
- [ ] Least-privilege IAM policy example
- [ ] CloudWatch-compatible structured logs and guide

## M5 — Admin and product polish
- [ ] Admin overview and management screens
- [ ] Search, filters, pagination where useful
- [ ] Responsive and accessible UI pass
- [ ] Empty/error/success states
- [ ] Demo data and end-to-end acceptance checklist

## M6 — Verification and GitHub handoff
- [ ] Full pytest suite passes
- [ ] Manual client journey verified
- [ ] Manual photographer journey verified
- [ ] Manual admin journey verified
- [ ] README and architecture reflect actual implementation
- [ ] No secrets or local data committed
- [ ] Git history clean and repository pushed

## Explicitly out of scope for this phase
- Creating AWS accounts/resources
- Launching EC2 or hosting the application on AWS
- Creating live SNS topics or sending real customer emails
- Provisioning production infrastructure or incurring AWS charges

The code must remain AWS-ready so these can be completed in a later deployment phase.
