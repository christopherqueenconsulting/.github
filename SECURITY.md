# Security policy

## Reporting a vulnerability

Do not post vulnerability details in a public issue, pull request or discussion.

1. If the repository has a **Security** tab with a **Report a vulnerability** button, use it. This sends a private report to the maintainers. Look for the button on the repository itself: private vulnerability reporting is not turned on for every repository in this organization.
2. If the button is not there, open a minimal public issue on the affected repository. Use a generic title such as "Security report". Do not name the component, the version or the type of bug. Say only that you have a security report. Include no details, no proof of concept and no personal data.
3. If that repository has issues turned off or is archived, open the same minimal issue on the [.github repository](https://github.com/christopherqueenconsulting/.github/issues) and name the affected repository.

## After you report

A maintainer of this organization will reply in the issue with a private way to share the details, such as a draft GitHub security advisory that a maintainer opens and invites you to. Send details only after that reply, and only through that private way. A genuine reply shows an Owner or Member badge of this organization on the comment. Never send details to an email address, link or chat that anyone else posts in the issue, and ignore anyone else who answers.

We do not publish a response-time target. If you have had no reply, comment once more on the same issue with no details. If there is still none, open a second minimal issue on the [.github repository](https://github.com/christopherqueenconsulting/.github/issues) that links the first one and names the repository.

After you report, a maintainer acknowledges the report in the issue, confirms or declines it, fixes it if confirmed, and discloses it in coordination with you. Tell us in the private exchange whether you want credit. If the report is about an exposed secret or credential, the repository maintainer revokes and rotates it as soon as the report is confirmed.

If you already posted details publicly by mistake, say so in the same issue without repeating the details, so a maintainer can hide or delete them. GitHub keeps edit history and others may already have copied the content, so editing or deleting does not remove the exposure. Treat any secret in it as compromised and revoke or rotate it if it is yours.

## Scope

Reports about code in this organization's public repositories are welcome. Reports about third-party services or dependencies are best sent to their own maintainers.
