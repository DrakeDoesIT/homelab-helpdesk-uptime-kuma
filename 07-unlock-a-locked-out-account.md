# How to Unlock a Locked-Out User Account (Active Directory)

**Applies to:** Windows domain accounts. Requires permission to manage users in Active Directory.
**Time:** 5-10 minutes
**Skill level:** Beginner/Intermediate

## Symptoms
- "The referenced account is currently locked out and may not be signed into."
- The user's password is correct, but they can't sign in.

Accounts lock after too many wrong password attempts (the limit is set by the organization's policy).

## Steps
1. **Verify the user's identity** first.
2. Open **Active Directory Users and Computers** and search for the user.
3. Right-click the user > **Properties** > **Account** tab.
4. Tick **Unlock account** and click **OK**.

PowerShell alternative:

```
Unlock-ADAccount -Identity jsmith
```

5. Ask the user to sign in again.

## Find out why it happened (so it doesn't repeat)
Common causes:
- An **old password saved** on a phone, laptop, or mapped drive that keeps retrying
- A service or scheduled task running under the user's account
- The user recently changed their password and one device still has the old one

How to check: on the domain controller, look in **Event Viewer** > **Windows Logs** > **Security** for **Event ID 4740** (account locked out). It lists the computer that caused it.

Then update the password on that device or app.

## Verify it worked
- The user signs in and stays signed in for 15 minutes without getting locked again.

## Escalate if
- The account locks again right away (something is still sending a bad password).
- Lockouts come from a computer the user doesn't use (possible attack on the account, report to security).
