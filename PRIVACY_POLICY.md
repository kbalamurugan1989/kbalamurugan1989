# Privacy Policy for Rail Ticket Reminder

**Last updated:** October 8, 2026

This Privacy Policy describes how the Rail Ticket Reminder Android application ("the App", "we", "us") handles information. We built this App to help Indian rail travelers track Advance Reservation Period (ARP) and Tatkal booking-window openings, and we've designed it to collect as little information as possible to do that.

## 1. Information We Do Not Collect

The App does not require you to create an account, sign in, or provide any personal details such as your name, email address, phone number, or payment information. We do not collect your location, contacts, photos, or any identifiers tied to you personally. The App does not book tickets, process payments, or access your IRCTC account — it only tracks publicly known booking-window timings and reminds you about them.

## 2. Information We Collect and How We Use It

| What | Why | Where it's stored |
| --- | --- | --- |
| The journey date you select | To calculate and display the relevant ARP/Tatkal opening times and schedule your reminders | Locally on your device only |
| Your notification preferences (e.g., whether the daily digest is turned on) | To remember your settings between app sessions | Locally on your device only |
| Current network time (read from a trusted external server's response headers) | To verify the device clock hasn't been changed, so time-sensitive booking alerts fire accurately | Used momentarily to calculate an offset; not stored as personal data and not linked to you |

None of the above is transmitted to us, stored on any server we operate, or shared with any third party. The App has no backend account system, so there is nothing for us to retain about you even if we wanted to.

## 3. External Services We Contact

To perform the time-accuracy check described above, the App contacts Google's public connectivity-check endpoint (`connectivitycheck.gstatic.com`) — the same address Android itself uses internally to test connectivity. This request does not include or transmit any personal information; we only read the generic server time from the response.

The App does not integrate any advertising, analytics, or tracking SDKs. If a future version of the App fetches holiday-calendar data from a remote source, that request will likewise be limited to publicly available calendar data and will not include personal information.

## 4. Permissions the App Requests

| Permission | Purpose |
| --- | --- |
| Internet / Network State | To perform the time-accuracy check described above |
| Schedule Exact Alarms | To fire booking-window reminders at the precise moment they matter |
| Receive Boot Completed | To re-arm your previously scheduled reminders after you restart your device |
| Post Notifications | To actually show you the reminder and daily-digest alerts |
| Wake Lock | To ensure a time-critical alert isn't delayed by the device's power-saving state |

We request each permission solely to provide the App's core functionality — none are used to collect, profile, or monitor you.

## 5. Data Storage and Retention

All data the App keeps (your selected journey date, your notification preferences) is stored locally on your device using Android's standard app-private storage. We cannot access it, and it is automatically deleted when you clear the App's storage or uninstall the App.

## 6. Data Sharing

We do not sell, rent, or share personal data with third parties, because we do not collect any to begin with.

## 7. Children's Privacy

The App is not directed at children and is not knowingly used to collect information from children.

## 8. Security

Network communication the App makes uses standard HTTPS/TLS encryption. Because the App stores data only locally on your device and operates no backend account system, there is no central database of user information that could be exposed in a breach.

## 9. Your Choices

You can disable notification or exact-alarm permissions at any time in your device's system settings. You can clear all data the App has stored by clearing the App's storage or uninstalling it from your device.

## 10. Changes to This Policy

We may update this Privacy Policy from time to time to reflect changes in the App's functionality. We will update the "Last updated" date above when we do. Continued use of the App after a change constitutes acceptance of the updated policy.

## 11. Contact Us

If you have questions about this Privacy Policy, please contact us at: **\[ergonsoft.tech@gmail.com\]**