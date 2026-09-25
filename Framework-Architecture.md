# 🏗️ Framework Architecture

## 📌 Overview

This project uses a reusable API automation framework built with:

- 🎭 Playwright APIRequestContext
- 🥒 Cucumber BDD
- 🟨 JavaScript / Node.js
- 📖 OpenAPI / Swagger
- 📋 JSON Schema validation
- 📊 External JSON test data
- 🔗 Centralized endpoint configuration

## 🔄 Test Execution Flow

Feature File
↓
Cucumber Scenario
↓
Step Definitions
↓
Common API Steps
↓
Request Builder / API Client
↓
Endpoint Registry
↓
Test Data
↓
Playwright APIRequestContext
↓
REST API
↓
Response Validation
↓
Test Report

## 🧩 Framework Components

### 🥒 Feature Files

Feature files contain readable BDD scenarios using Gherkin syntax.

### 🔹 Step Definitions

Step definitions connect Gherkin scenarios with reusable automation logic.

### ♻️ Common API Steps

Common API steps provide reusable actions for preparing requests, sending API requests and validating responses.

### 🔧 API Client

The API client handles communication with the REST API using Playwright APIRequestContext.

### 🔗 Endpoint Registry

The endpoint registry centralizes API endpoint information and avoids hardcoding endpoint details throughout the tests.

### 📊 Test Data

Test data is maintained separately in JSON files to support data-driven testing and reusable scenarios.

### 🔍 Response Validation

Responses are validated using:

- HTTP status codes
- Response body
- Expected response data
- Required fields
- Data types
- JSON Schema

## 🎯 Design Goals

- ♻️ Reusability
- 🧹 Maintainability
- 📊 Data-driven testing
- 🔗 Centralized configuration
- 🧪 Scalable test coverage
- 📋 Clear validation