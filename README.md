# Petstore Swagger API Test Suite

This project contains comprehensive API test cases for the [Petstore Swagger API](https://petstore.swagger.io/) using Playwright.

## Overview

The test suite covers three main API sections:
- **Pet API**: CRUD operations for pets, finding pets by status/tags, uploading images
- **Store API**: Inventory management, order placement, order retrieval and deletion
- **User API**: User creation, authentication, updates, and deletion

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn

## Installation

1. Install dependencies:
```bash
npm install
```

2. Install Playwright browsers (if needed):
```bash
npx playwright install
```

## Running Tests

### Run all tests
```bash
npm test
```

### Run tests in headed mode
```bash
npm run test:headed
```

### Run tests with UI mode (interactive)
```bash
npm run test:ui
```

### Run tests in debug mode
```bash
npm run test:debug
```

### View test report
```bash
npm run test:report
```

### Allure Reporting

The project is configured with Allure reporting for detailed test results visualization.

#### Run tests with Allure
```bash
npm run test:allure
```

#### Generate Allure report
```bash
npm run allure:generate
```

#### Open Allure report in browser
```bash
npm run allure:open
```

#### Serve Allure report (opens automatically)
```bash
npm run allure:serve
```

The Allure report provides:
- Test execution timeline
- Detailed test results with pass/fail status
- Test categories and behaviors
- Historical trends
- Screenshots and attachments (if any)

## Test Structure

```
tests/
├── pet-api.spec.js      # Pet API test cases
├── store-api.spec.js    # Store API test cases
└── user-api.spec.js     # User API test cases
```

## Test Coverage

### Pet API Tests
- ✅ Create a new pet
- ✅ Get pet by ID
- ✅ Get non-existent pet (404)
- ✅ Update an existing pet
- ✅ Find pets by status (available, pending, sold)
- ✅ Find pets by tags
- ✅ Update pet with form data
- ✅ Delete a pet
- ✅ Upload pet image

### Store API Tests
- ✅ Get store inventory
- ✅ Place an order for a pet
- ✅ Find purchase order by ID
- ✅ Delete purchase order
- ✅ Place order with different statuses
- ✅ Place order with complete flag
- ✅ Error handling for invalid data

### User API Tests
- ✅ Create a new user
- ✅ Get user by username
- ✅ Update an existing user
- ✅ Delete a user
- ✅ Login user with valid credentials
- ✅ Login with invalid credentials
- ✅ Logout current user
- ✅ Create users with array input
- ✅ Create users with list input
- ✅ Error handling for missing fields

## CI/CD

This project includes a GitHub Actions workflow (`.github/workflows/playwright-tests.yml`) that:
- Runs tests on push and pull requests
- Generates Allure reports
- Uploads test artifacts (reports, results, screenshots)
- Supports manual workflow dispatch

The workflow runs on Ubuntu and includes:
- Node.js setup with caching
- Playwright browser installation
- Allure CLI installation and report generation
- Artifact uploads for test results and reports

## Configuration

The Playwright configuration is in `playwright.config.js`. The base URL is set to `https://petstore.swagger.io/v2`.

## Notes

- Some tests create resources and may need cleanup. The API should handle this automatically.
- Tests use unique usernames/timestamps to avoid conflicts.
- Some endpoints may have slight variations in response codes depending on the API implementation.

## API Documentation

For more details about the API endpoints, visit: https://petstore.swagger.io/

