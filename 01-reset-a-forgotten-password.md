# How to Reset a Forgotten Password (Windows, Microsoft Account, Active Directory)

**Applies to:** Windows 10/11 PCs. Pick the section that matches the account type.
**Time:** 5 minutes
**Skill level:** Beginner

## Before you start (always)
1. **Verify the user's identity** (employee ID, manager approval, or callback to a known number) before resetting anything.
2. Never send a new password over chat or email in plain text. Give it by phone or a secure method.
3. Set the password to **change at next sign-in** where possible.

## Option A: Microsoft account (email address like @outlook.com)
1. On any device, go to https://account.live.com/password/reset.
2. Enter the account email and choose **Next**.
3. Pick a verification method (code to a phone number or backup email) and enter the code.
4. Create a new password and sign in with it.

## Option B: Local Windows account (admin resets it)
1. Sign in with an **administrator** account.
2. Right-click **Start** > **Computer Management** > **Local Users and Groups** > **Users**.
3. Right-click the user > **Set Password** > read the warning > **Proceed** > enter the new password.
4. Alternative from an admin Command Prompt: `net user USERNAME NEWPASSWORD`
5. Sign the user in with the new password.

> Warning: resetting a local password can make the user lose saved passwords and encrypted files tied to the old one.

## Option C: Domain account (Active Directory)
1. Open **Active Directory Users and Computers** and find the user.
2. Right-click > **Reset Password** > enter a temporary password.
3. Tick **User must change password at next logon**. If the account is locked, also tick **Unlock the user's account**.
4. PowerShell equivalent: `Set-ADAccountPassword -Identity jsmith -Reset -NewPassword (Read-Host -AsSecureString)`

## Verify it worked
- The user can sign in and is prompted to set a permanent password.
- Their email and shared drives open without a password prompt.

## Escalate if
- The user can't verify their identity.
- The account was reset several times in a short period (possible account compromise, see *Handling a Suspicious Email*).
