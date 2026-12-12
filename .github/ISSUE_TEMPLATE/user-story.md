---
name: User Story
about: Agile account microservice user story
title: "[User Story]"
labels: Enhancement
---

**As a** role
**I need** a capability
**So that** I receive a business benefit

## Details and Assumptions
- The account is persisted in the database.
- REST requests use JSON.
- Invalid input returns an appropriate HTTP status.

## Acceptance Criteria
```gherkin
Given a customer account service
When I make a valid REST API request
Then the requested account operation succeeds
And the response contains the correct status and data
```
