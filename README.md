# Fake Store API: test suites in Postman

Smoke and regression test suites for the [Fake Store API](https://fakestoreapi.com), a public REST API that simulates an online store. Built in Postman, with automated checks on every request.

## What is covered

| Suite | Requests | Purpose |
|---|---|---|
| **Smoke** | 6 | Quick check of the critical flows: login, products and carts |
| **Regression** | 17 | Broader coverage: login with valid and invalid credentials, plus create, read, update and delete on products, carts and users |

## Repository structure

```
collection/      Postman collection (Smoke and Regression folders)
environments/    Postman environment with the variables the collection needs
```

## Run it in Postman

1. Import `collection/Fake_Store_API_test_suites.postman_collection.json`.
2. Import `environments/Fake_Store_API.postman_environment.json` and select it.
3. Open the collection, choose **Run**, and select the **Smoke** or **Regression** folder.

## Environment variables

| Variable | Used for |
|---|---|
| `base_url` | Base URL of the API |
| `validUsername`, `validPassword` | Credentials for the login tests |
| `productId`, `cartId`, `userId` | Existing records used by the read, update and delete requests |
| `token` | Set automatically by the login request and reused by later requests |

## Testing approach

- **Two independent suites.** Smoke checks the critical flows quickly and is meant to run on every change. Regression goes deeper and runs before a release. Keeping them separate lets each run on its own, and a smoke failure shows early that a longer run is not worth starting.
- **Reusable scripts.** The base URL, credentials and record IDs live in environment variables, and the token captured at login is reused by later requests, so nothing is hardcoded in the requests. Every request has the same kind of checks: status code, response type and structure, and in the regression suite also response time and error messages.
- **Scenario selection.** Smoke covers the main flow of each area (login, products, carts). Regression adds negative cases, such as invalid and empty credentials, and the full create, read, update and delete operations on products, carts and users, prioritizing main flows and likely points of failure.
- **API limitations.** The Fake Store API simulates create, update and delete operations but does not persist the changes. The tests therefore validate what the API returns (status, structure and fields), and anything that would require real persistence is left out of scope.
