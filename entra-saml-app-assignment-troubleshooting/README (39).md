# Microsoft Entra ID SAML App Assignment Troubleshooting

**Author:** Farhan Muntasir  
**Repository name:** `entra-saml-app-assignment-troubleshooting`  
**Lab application:** `Enterprise-IAM-SAML-Lab01`

## Scenario

A lab user could authenticate to Microsoft Entra ID but was denied access to an enterprise SAML app with **Assignment required?** set to **Yes**. The exercise was to diagnose the denial, restore app access through a security group, and verify the outcome in the interactive sign-in logs.

## Evidence and results

| December 1, 2026 (UTC) | Observation |
| --- | --- |
| 17:37:33 | Interactive sign-in failed with `AADSTS50105`. The failure reason identified a missing app assignment. |
| 17:52:18 | Interactive sign-in succeeded for the same user and app. |
| 17:52:42 | Second successful interactive sign-in. |
| 17:53:20 | Third successful interactive sign-in. |

The failed event matched the browser error by timestamp and correlation ID. **Authentication details** showed a previously satisfied authentication step, while **Basic info** showed the overall failure. The logs verify that the Entra-side denial was resolved. The group membership and app assignment screens can be checked to confirm the exact grant path.

The browser separately reported `ERR_CONNECTION_REFUSED` at `https://127.0.0.1:5000/acs`. End-to-end SAML login remains pending until the Flask app receives and accepts the response.

## Reproduce the lab

1. Open the test app's **Properties**. Set **Assignment required?** to **Yes** and copy the **User access URL**.
2. Open that URL in an InPrivate or Incognito window and sign in as an unassigned test user. The user should have neither a direct app assignment nor direct membership in a group assigned to the app.
3. Open the app's **Sign-in logs → User sign-ins (interactive)**. Match the failed event to the browser error using the timestamp and correlation ID. In **Basic info**, record the status, code, and reason.
4. Add the test user as a direct member of the `Finance-App-Users` security group. In the app's **Users and groups → Add user/group**, select the group and click **Assign**. Keep the assignment requirement enabled.
5. Retry the same URL as the same user in a fresh private window. Check for **Success** in a new interactive event. Confirm the local Flask app opens after processing the SAML response.

## Troubleshooting and why each check matters

| Symptom | What to check |
| --- | --- |
| `AADSTS50105` | Verify the security group appears under the app's assignments and the test user is a direct member. |
| Authentication step succeeded, overall sign-in failed | Read **Basic info → Failure reason**. The authentication step and the app authorization decision can have different outcomes. |
| Entra success, browser connection refused | Start the Flask project on the machine running the browser. On Windows, run `Test-NetConnection 127.0.0.1 -Port 5000` to check whether TCP port 5000 is reachable. |
| TCP reachable, callback still fails | Confirm Flask is serving HTTPS on port 5000 and that its SAML endpoint matches the configured Reply URL. Retry from the User access URL to obtain a fresh SAML response and inspect the Flask log for the POST to `/acs`. |

## Interview Q&A

**How did you determine the cause of the denial?**  
I matched the browser error to the interactive event and used the failure reason for `50105` to identify a missing app assignment.

**Why use a security group?**  
It lets the IAM team grant or remove access through group membership while preserving the app's assignment requirement.

**What evidence shows the Entra issue was resolved?**  
The same lab user and enterprise app produced three successful interactive events after the initial failure.

**Why can Entra log success while the application still does not open?**  
The browser still needs to connect to the application's Assertion Consumer Service. In this lab, the loopback connection was refused before Flask could process the SAML response.

**How would you prove end-to-end success?**  
I would match a fresh Entra success event with the Flask callback and verify an authenticated page opens for the test user.
