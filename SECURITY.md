# Security policy

## Reporting a vulnerability

Do not post vulnerability details in a public issue, pull request or discussion.

1. If the repository has a **Security** tab with a **Report a vulnerability** button, use it. This sends a private report to the maintainers. Look for the button on the repository itself: private vulnerability reporting is not turned on for every repository in this organization.
2. If the button is not there, open a minimal public issue on the affected repository. Use a generic title such as "Security report". Do not name the component, the version or the type of bug. Say only that you have a security report. Include no details, no proof of concept, no secrets and no personal data.
3. If that repository has issues turned off or is archived, or you cannot open an issue there, open the same minimal issue on the [.github repository](https://github.com/christopherqueenconsulting/.github/issues) and name the affected repository.

**How the details reach us.** After a minimal issue, a maintainer replies on that issue and points you to a private route: the **Report a vulnerability** button on the [.github repository](https://github.com/christopherqueenconsulting/.github/security/advisories/new), where private reporting is turned on. That reply is the acknowledgement. Send the details only through that route. Do not post details in the issue, and do not accept a request to send details in a public comment. If an exposed secret is involved, say only that one is exposed and send it privately.

## After you report

The CQC maintainers own security reports for this organization. Targets, counted from the day your report is posted:

- **Acknowledgement:** within 5 business days, as a comment on your issue or in your private report.
- **Confirm or decline:** within 30 days. We tell you which, and why if we decline. If we decline, no disclosure clock applies.
- **Disclosure:** within 90 days of confirming the report, we publish a fix or an advisory. We agree the timing with you where we can.

If you have had no acknowledgement after 5 business days, comment once more on the same issue with no details. If there is still none after 10 business days, open a second minimal issue on the [.github repository](https://github.com/christopherqueenconsulting/.github/issues) that links the first one and names the repository.

## Scope

Reports about code in this organization's public repositories are welcome. Reports about third-party services or dependencies are best sent to their own maintainers.
