# Manual Website Testing Project

## Project Overview
Website: GoOnTrip
Testing Type: Manual Testing
Platform: Web Browser

### TC001 – Send an Invitation to One Valid Email Address

**Test Case ID:** TC001  
**Feature:** Group Invitations  
**Acceptance Criteria:** AC1 – Send invitations by email  
**Priority:** High  
**Test Type:** Functional Testing  
**Status:** PASS

**Preconditions:**
- The organiser has an active account.
- A trip has already been created.
- A valid email address is available for the invitation.

**Test Steps:**

1. Log in to the website as the group organiser.
2. Open an existing trip.
3. Navigate to the invitation feature.
4. Enter one valid email address.
5. Send the invitation.
6. Open the recipient's email inbox.
7. Verify that the invitation email has arrived.
8. Check that the email contains the correct trip name, organiser name and invitation link.
9. Click the invitation link.
10. Verify that the recipient is redirected to the login or registration page.
11. Create an account using the invited email address.
12. Return to the invitation email and click the link again.
13. Select the option to join the trip.
14. Verify that the recipient has successfully joined the trip.
15. Check that the shared itinerary is accessible.

**Expected Results:**
- The invitation should be sent successfully to the valid email address.
- The recipient should receive an email containing the correct trip name, organiser name and a working invitation link.
- The invitation status should display as Pending.
- The invitation link should redirect unauthenticated users to the login or registration page.
- After authentication, the recipient should be able to access and accept the invitation.
- Once accepted, the recipient should be added to the trip and have access to the shared itinerary.

**Actual Results:**
- Invitation email was received successfully.
- The correct trip name and organiser name were displayed.
- The invitation email contained a working link.
- The invitation status displayed as Pending.
- Clicking the link redirected the recipient to the login or registration page.
- After creating an account, no automatic invitation notification was displayed.
- The recipient had to return to the email and click the invitation link again.
- The invitation page then displayed the option to join the trip.
- The recipient successfully joined the trip.
- The shared itinerary was accessible after joining.

**Test Result:** PASS

**Additional Observation:**

After creating an account, the recipient was not automatically redirected to the pending invitation or shown an invitation notification. They had to return to their email and click the invitation link again to continue.

This did not prevent successful completion of the invitation process, but it is worth noting as a potential usability improvement.
