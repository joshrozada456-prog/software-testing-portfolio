
# Jira Bug Report Examples

## Project Overview
Website tested: GoOnTrip
Testing type: Manual testing
Bug tracking tool: Jira

## Bug Report 1

**Bug ID:** GOT-46

**Title:** No accommodation recommendations displayed when searching by location.

**Description:** Users do not see accommodation recommendations when searching by location. This affects location-based search results and makes the feature unusable for those queries.

**Steps to Reproduce:**
1. Open the website.

2. Navigate to Find a Place to Stay.

3. Search for London or Spain.

Check the results.

**Expected Result:**
Relevant accommodation recommendations should appear based on the location entered.

**Actual Result:**
No recommendations are displayed when searching for locations such as Spain, Portugal, and London.


**Severity/Priority:** 3/3]

**Status:** Open

---

## Testing Summary

The issue occurs across multiple locations.
Further investigation is required to confirm whether the accommodation recommendation feature is fully implemented.


## Bug Report 2 – Blog Text Does Not Navigate to the Relevant Page

**Bug ID:** GOT-44

**Title:** Clicking on blog text does not redirect the user to the relevant blog page.

**Description / Impact:**

Users are unable to access the relevant blog page by clicking on the blog text. This affects website navigation and prevents users from accessing the blog content through the expected link.

**Steps to Reproduce:**

1. Open the website.
2. Locate the blog text.
3. Click on the blog text.
4. Observe what happens.

**Expected Result:**

The user should be redirected to the relevant blog page.

**Actual Result:**

Nothing happens when the blog text is clicked. The user remains on the current page.

**Environment:**

- Platform: Website
- Affected functionality: Blog navigation

**Severity:** 4

**Priority:** 3

**Workaround:** None identified.


## Bug Report 3 – Mobile Application Download Links Not Working

**Bug ID:** GOT-40

**Title:** Apple App Store and Google Play Store links are not functional.

**Description / Impact:**

Users are unable to access the mobile application download pages through the Apple App Store and Google Play Store links on the website.

**Steps to Reproduce:**

1. Navigate to the QR code website.
2. Locate the mobile app download section.
3. Click the Apple App Store link.
4. Click the Google Play Store link.
5. Observe the result.

**Expected Result:**

Both links should direct users to their relevant app store pages once the applications are released.

**Actual Result:**

Neither link works when clicked.

**Environment:**

- Platform: Web
- Browser: Google Chrome
- Affected functionality: Mobile application download links

**Additional Information:**

- The mobile application is still under development.
- Confirmation is required on whether the inactive links are intentional or whether they represent a defect.

**Severity:** [Insert Jira severity]

**Priority:** [Insert Jira priority]

**Status:** Requires clarification

## Bug Report 4 – Password Reset Fails Due to Reset Token Validation Error

**Bug ID:** BUG-004

**Title:** Password reset submission fails with resetToken validation error.

**Description / Impact:**

Users may be unable to complete the password-reset process because the application displays a resetToken validation error after submitting a new password.

This prevents users from successfully recovering access to their accounts.

**Steps to Reproduce:**

1. Navigate to the website's login page.
2. Select the Forgot Password option.
3. Enter a registered email address.
4. Open the password-reset email.
5. Click the password-reset link.
6. Enter a new password.
7. Click Submit.
8. Observe the error message.

**Expected Result:**

The application should validate the reset token, accept the new password and successfully complete the password-reset process.

**Actual Result:**

The application displays the following validation error:

`resetToken must be shorter than or equal to 200 characters; resetToken must be longer than or equal to 32 characters; resetToken must be a string`

The password-reset process does not complete successfully.

**Environment:**

- Platform: Website
- Browser: GoOnTrip Stage
- Affected functionality: Password reset

**Severity:** 1

**Priority:** 1

**Additional Information:**

A similar issue has already been documented by another student in Jira. This finding was also encountered during independent testing. Root cause requires investigation.
