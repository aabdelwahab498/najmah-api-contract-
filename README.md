# Najmah AI Story Platform API Contract

This repository holds the canonical API contract for the Najmah AI Story Platform backend.

## Overview
The contract documents all /api/v2 endpoints, strictly matching the production runtime behavior of the Backend Core application.
It includes all authentication requirements, expected request schemas, and responses for the following modules:
- Authentication & Users
- Stories & Illustrations
- Audio Generation
- Document Export (PDF, TXT, ZIP)
- Subscription & Billing

## Usage
You can load openapi.yaml into any standard OpenAPI / Swagger UI viewer, or use Redocly for linting.

`ash
npx @redocly/cli lint openapi.yaml
`

Please see the docs/ directory for additional architectural invariants and production exceptions.
