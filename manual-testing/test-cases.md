# Manual Website Testing Project

## Project Overview
Website: GoOnTrip
Testing Type: Manual Testing
Platform: Web Browser

## Testing Objectives
To evaluate the website's functionality, usability and user experience.

## Test Cases

| Test ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| TC001 | Send an invitation to one valid email address. | Invitation email is received with trip name, organiser name and working join link. Status shows Pending. | [Actual result] | [Pass/Fail] |
| TC002 | Send invitations to multiple valid email addresses. | Each recipient receives an invitation. Each appears as Pending. | - Invitation email received successfully.
- Email displayed the correct trip name and organiser name.
- Invitation link redirected the recipient to the login/register page.
- After account creation, the invitation was not automatically displayed.
- Returning to the email and clicking the link again displayed the option to join.
- User successfully joined the trip and accessed the shared itinerary. | PASS|

## Bugs Identified
N/A

## Test Summary
After registration, the recipient had to reopen the invitation email and click the link again to access the invitation.
