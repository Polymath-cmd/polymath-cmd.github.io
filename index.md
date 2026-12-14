# Firestore Rules Workbench
[Installation](https://polymath-cmd.github.io/installation.html) · [Privacy](https://polymath-cmd.github.io/privacy.html) · [Support](https://polymath-cmd.github.io/support.html) · [EULA](https://polymath-cmd.github.io/eula.html)


**See who gains or loses access when your Cloud Firestore Security Rules change.**

Firestore Rules Workbench is a proprietary JetBrains plugin and command-line tool for developers who need to compare the authorization behaviour of two Firestore Security Rules versions before deployment.



## What it does

The workbench executes saved identities, authentication claims, document fixtures, and operations against two rules versions using the official local Firestore emulator. It then reports:

* **ALLOW → DENY** transitions: access removed by the candidate rules.
* **DENY → ALLOW** transitions: access granted by the candidate rules.
* Expectation mismatches between the scenario definition and observed behaviour.
* Rules-compilation and infrastructure failures separately from ordinary test outcomes.

A typical comparison uses the last committed or deployed rules as **Version A** and the edited candidate rules as **Version B**.

## Why use it

A rules change can unintentionally lock users out or grant access too broadly. Instead of manually repeating every request under each identity, you can rerun a saved scenario suite and review the tested changes in one place.

The workbench is designed for:

* Reviewing rules refactors before deployment.
* Checking authorization behaviour after adding roles or custom claims.
* Repeating regression scenarios during development.
* Generating comparison results for local review or paid CI workflows.

## How it works

1. Supply two Firestore Security Rules files.
2. Supply a suite describing identities, claims, fixtures, document paths, queries, and operations.
3. Run the suite locally against each rules version.
4. Review changed outcomes, expectation mismatches, and typed failures.

Fixtures are seeded separately from scenario evaluation. Evaluated scenarios do not use a privileged security-rules-disabled context.

**Important:** results cover only the supplied scenarios and fixtures. A passing or unchanged suite does not prove that an application is secure or that untested access paths are safe.

## Local by design

* Uses the local Firestore emulator and demo project namespaces.
* Does not require production Firebase credentials.
* Does not require production data.
* Does not deploy rules.
* Has no telemetry enabled by default.

See the privacy policy for details.

## Requirements

* A compatible JetBrains IDE.
* **Node.js 20 or later.**
* **Compatible Java 17 or 21.**
* Sufficient disk space for the bundled runner and local emulator files.

The runner and pinned Firebase CLI are bundled with the plugin. Node.js and Java are not bundled.

See the installation guide.

## Free and paid use

The current Free entitlement includes one suite with up to five scenarios, including single-version runs and two-version comparison.

The 30-day trial and paid licences unlock unlimited suites and scenarios plus paid export and CI capabilities. Personal and Commercial licences unlock the same product features; they differ in who purchases and manages the licence.

## Independent product

Firestore Rules Workbench is developed by **Polymath Labs**. It is an independent product and is not affiliated with or endorsed by Google or JetBrains. Firebase, Cloud Firestore, JetBrains, and related marks belong to their respective owners.

## Need help?

Visit [Support](https://polymath-cmd.github.io/support.html) for setup help, troubleshooting, and safe bug-reporting instructions.

