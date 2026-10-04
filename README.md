# Najmah AI Story Platform API Contract

This repository documents the canonical API surface derived from the Backend Core source, with separately documented verified production runtime exceptions.

## Overview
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
