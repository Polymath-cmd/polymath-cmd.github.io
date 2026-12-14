# Installation

[Installation](https://polymath-cmd.github.io/installation.html) · [Privacy](https://polymath-cmd.github.io/privacy.html) · [Support](https://polymath-cmd.github.io/support.html) · [EULA](https://polymath-cmd.github.io/eula.html)

## Before you begin

Install the following prerequisites:

* A JetBrains IDE listed as compatible on the plugin's Marketplace page.
* **Node.js 20 or later**, available on your system path or configured in the plugin.
* **Compatible Java 17 or 21**, available to the local emulator.
* Enough local disk space for the extracted runner and emulator files.

The plugin bundles its runner and pinned Firebase CLI. It does not bundle Node.js or Java.

You do not need production Firebase credentials or production Firestore data. Testing uses the local Firestore emulator and demo project namespaces.

## Install from JetBrains Marketplace

Once the plugin is available on JetBrains Marketplace:

1. Open your JetBrains IDE.
2. Open **Settings/Preferences → Plugins**.
3. Select **Marketplace** and search for **Firestore Rules Workbench**.
4. Select **Install**.
5. Restart the IDE if prompted.

## Install a beta ZIP manually

If you received a beta ZIP directly:

1. Do not unzip the plugin distribution.
2. Open **Settings/Preferences → Plugins**.
3. Open the plugin settings menu and select **Install Plugin from Disk…**.
4. Select the plugin ZIP and confirm.
5. Restart the IDE if prompted.

Only install ZIPs obtained through a trusted Polymath Labs distribution channel.

## Open the workbench

1. Open the project containing your Firestore rules and scenario suite.
2. Open the **Firestore Rules Workbench** tool window.
3. Select **Version A**, normally your last committed or deployed rules.
4. Select **Version B**, normally your edited candidate rules.
5. Select your suite file.
6. Run preflight to check the local prerequisites and configuration.
7. Run a single-version test or a two-version comparison.

On first use, the plugin may need to extract its bundled runner. Allow that background preparation to finish before starting a run.

## Review results

The results distinguish ordinary authorization outcomes from failures:

* **ALLOW:** the emulator permitted the tested operation.
* **DENY:** the client observed a permission denial.
* **RULES\_COMPILE\_ERROR:** the supplied rules could not be compiled.
* **INFRASTRUCTURE\_ERROR:** the local test environment or runner failed.

For comparisons, focus first on **ALLOW → DENY** and **DENY → ALLOW** transitions, then inspect expectation mismatches and failures.

A client-observed DENY does not reliably distinguish every rules-evaluation failure from an ordinary denial. Review the supplied rules, scenario definitions, and diagnostics when investigating unexpected results.

## Free entitlement and upgrades

The current Free entitlement supports one suite with up to five scenarios, including two-version comparison. No separate Free plugin download is required.

A 30-day trial or paid licence unlocks the paid limits and features described on the Marketplace listing. Personal and Commercial licences provide identical product features.

If a suite exceeds the Free limit, reduce it to five scenarios or start a trial or purchase an eligible licence through JetBrains Marketplace.

## Updates and removal

Install updates through **Settings/Preferences → Plugins**. Review the release notes before updating.

To remove the plugin, open **Settings/Preferences → Plugins**, locate Firestore Rules Workbench, and select **Uninstall**. Removing the plugin does not delete your rules, suites, or exported reports.

## Troubleshooting

If a run does not start:

1. Confirm that Node.js 20+ is installed and accessible.
2. Confirm that a compatible Java 17 or 21 runtime is installed and accessible.
3. Confirm that the selected rules and suite paths exist.
4. Run preflight again after correcting the configuration.
5. Check whether the result is a configuration, rules-compilation, or infrastructure failure rather than an authorization result.

If the problem persists, use the support guide. Never include production credentials, secrets, customer data, or private rules in a support request; create a synthetic reproduction instead.

