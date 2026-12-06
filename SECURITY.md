# Security policy

Every ZeroAlloc-Net library follows the [security policy of the product line](https://github.com/MarcelRoozekrans/product-line/blob/main/SECURITY.md). GitHub shows this page in every repository of the organization that has no `SECURITY.md` of its own. A repository's own policy may add to it but not weaken it.

## Reporting a vulnerability

Please do not report a vulnerability in a public issue. Report it privately through GitHub: open the affected repository, go to the **Security** tab and choose **Report a vulnerability**.

If the repository shows no **Report a vulnerability** button, open a public issue there only to ask for a private channel, and leave out every detail of the vulnerability. If the repository has issues turned off, open that issue in the [product-line repository](https://github.com/MarcelRoozekrans/product-line/issues) instead and name the affected repository in it. The maintainer then turns on private reporting for the affected repository and replies on the issue.

Include what you found, the affected package and version, and the steps to reproduce it.

## What happens next

* You get a confirmation of receipt within 5 working days.
* You get a first assessment, including severity, within 15 working days.
* The aim is to fix the issue and disclose it together with you within 90 days, sooner for critical findings.
* You are credited in the advisory if you want to be.

## Supported versions

* The latest release of each package receives security fixes.
* After a new major version, the previous major still receives fixes for critical and high findings for 6 months. After that, only the latest release.

## Scope

Good-faith research that follows this policy is welcome. Third-party services, volumetric denial of service, and bypassing a guardrail on your own machine, where you already control the process, are out of scope; the [shared policy](https://github.com/MarcelRoozekrans/product-line/blob/main/SECURITY.md#out-of-scope) has the details.
