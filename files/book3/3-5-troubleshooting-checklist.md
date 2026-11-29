# Troubleshooting checklist

Grok Bot Visual Bible, Chapter 3.5

Work down this page in order, and stop when you find the cause. Don't reset or reinstall anything until you've tried the earlier checks.

Bot: ____________________   Routine: ____________________   Date: ____________________

## 1. Three checks to try first

- [ ] **Is it your usage?** Check your usage meter. A Bot that has stopped because your weekly pool is empty isn't broken. Reading: ______%
- [ ] **Is it a service problem?** Check the Grok Bot row at https://status.cursor.com. If there's an incident, wait. Don't reset or reinstall anything.
- [ ] **Is the Bot waiting for you?** Look in the chat for a question, an approval card, a Secure Form, or a request to take control of the computer.

If none of these explains it, fully quit the Grok Bot app and open it again. On a Mac, choose **Quit** from the menu bar.

## 2. The computer says Unreachable

If the computer card says **Unreachable** or **Couldn't reach Grok Bot's computer**, try these in order, and stop when one works:

- [ ] 1. Choose **Retry**.
- [ ] 2. Quit and reopen the app.
- [ ] 3. Open **Settings | Computer**, and choose **Update Bot's computer**.
- [ ] 4. Choose **Recover computer**, if it's offered.
- [ ] 5. Choose **Reset**, only as a last resort.

Recover and Reset can remove apps the Bots installed on the computer, and very recent changes. Don't start a second update or reset while one is running.

## 3. A sign-in has stalled

**Signing in to Grok Bot itself:**

- [ ] Keep the app open while you finish signing in in your browser.
- [ ] If the app doesn't come back to the front, click its window.
- [ ] If you're sent back to the start each time: update the app, sign out and back in, and try a private browser window.

**A Bot signing in to a website:**

- [ ] Choose **Take over**, sign in, finish any two-step code or CAPTCHA, check the page has loaded, choose **I'm done**, and tell the Bot to continue.
- [ ] Check for a passkey or fingerprint sign-in, which doesn't work on the Bot's computer.
- [ ] Check whether the website signed the Bot out after some days.
- [ ] Check whether the website blocks cloud computers.
- [ ] If the website won't load at all, try **Route traffic through this computer** under **Settings | Computer | Your computer**.

Never paste a password or one-time code into the chat.

## 4. A routine failed or didn't run

Check the routine's **Run history** in the phone app first. Failed runs show a reason. Then check:

- [ ] The routine isn't **Paused**.
- [ ] **When to run** shows the right days, time, and time zone.
- [ ] The Bot that owns it still exists.
- [ ] Every app it uses is connected, with no **Needs auth** or **Disconnected** warning in Connect apps.
- [ ] The cloud computer can reach every website it uses.
- [ ] Your weekly usage isn't used up.
- [ ] For a trigger: the email or message was new, and matched the trigger exactly.
- [ ] If you see **Automation run rate limit exceeded**: space out the schedule, or narrow the trigger.
- [ ] Before you try again after an error, right-click the error and choose **Copy request ID**.
- [ ] When it's fixed, run it again with **Test**, using safe inputs. Failed runs aren't retried for you.

If a routine hasn't run for more than 24 hours and shows no error, report it to support.

## 5. A website has changed

- [ ] Watch the Bot work on its computer to see where it goes wrong.
- [ ] Rewrite the skill step to describe the goal, not just the clicks.
- [ ] Add a check, such as "Confirm the file is dated this month. If not, stop and tell me."
- [ ] Or teach the task again with **Teach a task**.
- [ ] Use a connected app instead, if one exists.

## 6. Getting help from support

Desktop app: **Support | Send Feedback** (on a Mac, **Help | Send Feedback**), with **Include current conversation ID** selected. Phone app: **Settings | Send Feedback**. Or email support@x.ai from the email address on your Grok Bot account.

Include:

- [ ] Your account email address
- [ ] Your app version, from **Support | About | Copy version info**
- [ ] The Bot or routine name
- [ ] The exact error message, or a screenshot
- [ ] The approximate time and your time zone
- [ ] The request ID or conversation ID
- [ ] What you've already tried

Never send support a password, a one-time code, or a card number.

## Practice log

| Date | Routine | Problem found | Fix | Test after fix worked? |
|------|---------|---------------|-----|------------------------|
| | | | | Yes / No |
| | | | | Yes / No |
| | | | | Yes / No |
