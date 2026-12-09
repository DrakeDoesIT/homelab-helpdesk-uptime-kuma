# How to Handle a Suspicious (Phishing) Email

**Applies to:** All email users, plus IT staff handling reports
**Time:** 5-15 minutes
**Skill level:** Beginner

## How to spot phishing
- **Urgent or threatening language** ("your account will be closed today")
- **Sender address doesn't match** the company it claims to be (hover over the name to see the real address)
- **Links that go somewhere else.** Hover over a link without clicking and check the real address.
- Unexpected attachments, especially `.zip`, `.html`, or Office files asking you to "enable macros"
- Requests for passwords, gift cards, payments, or sensitive information
- Generic greetings and spelling or formatting mistakes

## If you have NOT clicked anything
1. **Don't click links, open attachments, or reply.**
2. Use your email app's **Report phishing** button, or forward the email **as an attachment** to your IT or security team.
3. Delete the message.

## If you DID click a link or open an attachment
1. **Don't enter any information.** If you already did, change that password immediately from a different, trusted device.
2. Disconnect the device from the network (turn off Wi-Fi or unplug Ethernet).
3. **Tell IT right away.** Speed matters more than embarrassment.
4. Run a full antivirus scan.
5. Change the password on any account that used the same password, and make sure **MFA** is enabled (see *Set Up Multi-Factor Authentication*).
6. Watch the account for unusual sign-ins or forwarding rules.

## For IT: handling a report
1. Get the original message as an attachment so headers are preserved.
2. Check the sender address, reply-to address, and links (paste links into a URL scanner rather than opening them).
3. Search for the same message in other mailboxes and remove it if it's confirmed malicious.
4. Block the sender and domain, and add the malicious link to the blocklist.
5. If anyone clicked or entered credentials: reset the password, revoke active sessions, check for inbox rules, and confirm MFA.
6. Document the incident (what arrived, who was affected, what you did).

## Escalate if
- Someone entered credentials or ran an attachment.
- The email appears to come from an executive requesting money or sensitive data.
