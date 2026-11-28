_Updated with Claude Opus 5.5 (Nov 2026). The AWS Elastic Beanstalk instructions that used to be here (`eb deploy`) are retired: webcdi.org moved to Google Cloud on 2026-11-19._

# Deploying changes

Deploys are automatic from GitHub; nobody deploys from their own computer.

1. Open a pull request against `master`. CI runs the test suite; the browser
   (Selenium) suite runs nightly and can be run by hand from the Actions tab.
2. Merge when CI passes (one pull request at a time).
3. GitHub Actions builds the image and deploys it to **staging** (a private
   copy of the site behind Google sign-in): it runs migrations, reloads
   instrument data if any instrument files changed, deploys, and
   smoke-tests.
4. The **production** deploy (webcdi.org) then waits for approval in the
   GitHub `production` environment (currently Mike Frank or Mika Braginsky).
   Once approved it deploys the same image to production the same way and
   rolls back automatically if the smoke test fails.

If several merges are waiting, cancel the older production runs and approve
the newest one.

Details (infrastructure, jobs, monitoring, operating production):
[deploy/README.md](https://github.com/langcog/web-cdi/blob/master/deploy/README.md).
