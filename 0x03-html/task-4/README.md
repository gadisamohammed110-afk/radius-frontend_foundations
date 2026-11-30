# Task 4: Web Forms & Native Validation

## Test Table

| Field | Input Used | Expected Result | Actual Result |
| :--- | :--- | :--- | :--- |
| Full Name (`required`, `minlength="3"`, `maxlength="80"`) | `Ga` (2 chars) | Rejected by native validation (`minlength`) | Rejected by browser validation before submit |
| Email (`type="email"`, `required`) | `gadisa-at-example.com` | Rejected as invalid email format | Rejected by browser email validation |
| Username (`pattern="[A-Za-z0-9]{4,16}"`) | `gadisa_1` (contains `_`) | Rejected because pattern allows letters/numbers only | Rejected according to `title` pattern rule |
| Password (`minlength="8"`) | `12345` (5 chars) | Rejected because length is below 8 | Rejected by native `minlength` check |
| Terms Checkbox (`required`) | Unchecked | Blocked from submission until checked | Blocked with required checkbox prompt |
| Valid Full Form | Valid values + checked terms | Passes native HTML5 validation and posts to `/submit` | Ready for POST submission to `/submit` |

## Difference Between `GET` and `POST`
- **`GET`** appends form fields as name-value pairs to the URL query string (for example, `?q=html+forms&page=1`), making requests bookmarkable and visible in the address bar, so it should not be used for sensitive data or state-changing actions.
- **`POST`** sends form data inside the HTTP request body rather than exposing it in the URL query string, which is appropriate for registration or submitting data without cluttering the URL.

## Difference Between `submit`, `reset`, and `button` Types
- **`type="submit"`** submits the enclosing `<form>` data (after running native form validation).
- **`type="reset"`** resets all form controls in the enclosing `<form>` back to their initial default values without submitting.
- **`type="button"`** performs no default form submission or reset action on its own.

## Why Browser Validation Alone Is Not Enough to Protect a Real Server
Client-side (browser) validation improves user experience with immediate feedback, but attackers or users with custom HTTP requests, disabled validation, or modified HTML can bypass the browser completely. A real server must always re-validate, sanitize, authorize, and enforce business rules on the backend before processing or storing data.
