# J-IMS API Testing (Postman)

API tests for the authentication module of J-IMS, a web-based management
system for an English training center (university course project).

## Scope
- Login (positive and negative cases)
- Session check (with and without token)

## Test cases
| # | Request | Expected |
|---|---------|----------|
| 1 | Session - no token | 401, "Bạn chưa đăng nhập!" |
| 2 | Login - valid | 200, returns token, role Admin |
| 3 | Session - with token | 200, staffId 1, role Admin |
| 4 | Login - wrong password | 401 |
| 5 | Login - empty email | 400 |
| 6 | Login - invalid email format | 400 |
| 7 | Login - email not registered | 401 |

7 requests, 20 automated assertions (status code, `success`, `message`, token).

## How to run
1. Start the J-IMS backend (see the J-IMS repository README), port 8080.
2. Import `J-IMS-API-Testing.postman_collection.json` into Postman.
3. Open Collection Runner, run all requests in the given order.

## Notes
- `Session - no token` must run before `Login - valid`, otherwise the
  cookie stored by Postman makes the request authenticated.
- The login token is saved automatically into a collection variable.

## Source system
J-IMS: github.com/Kan-Sha/J-IMS
