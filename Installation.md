# Installation

AI Proofreader is made of **two plugins that must be installed together**:

| Plugin | Type | Folder in Moodle | Repository |
|---|---|---|---|
| AI Proofreader | Activity module | `mod/aiproofreader` | [moodle-mod_aiproofreader](https://github.com/bapool/moodle-mod_aiproofreader) |
| AI Proofreader Report | Local plugin | `local/aiproofreaderreport` | [moodle-local_aiproofreaderreport](https://github.com/bapool/moodle-local_aiproofreaderreport) |

Each plugin declares the other as a dependency, so **put both folders in place before running the Moodle upgrade.** Moodle then installs them together in a single pass.

---

## Before You Begin

Make sure you have:

- Moodle **4.5 or later**
- Site administrator access
- A working **AI provider** under *Site administration → General → AI → AI providers*, with the **Generate text** action enabled. AI Proofreader sends all of its AI requests through Moodle's AI subsystem.
- Cron running regularly. The plugins use scheduled tasks for AI processing, cleanup, and optional PII redaction.

> **Tip:** Test on a sandbox or staging site before installing on production.

---

## Option 1: Install with Git (recommended)

Git makes future updates a one-line command. From your Moodle root directory:

```bash
cd /path/to/moodle

git clone https://github.com/bapool/moodle-mod_aiproofreader.git mod/aiproofreader
git clone https://github.com/bapool/moodle-local_aiproofreaderreport.git local/aiproofreaderreport
```

Set ownership so the web server can read the files. The example below uses `www-data`, the Ubuntu/Debian default. Adjust for your system.

```bash
chown -R www-data:www-data mod/aiproofreader local/aiproofreaderreport
```

Then complete the install using **Finish the Install** below.

---

## Option 2: Install from ZIP Files

1. Download each repository as a ZIP from GitHub (**Code → Download ZIP**).
2. Unzip both files.
3. **Rename the folders.** GitHub ZIPs unpack with names like `moodle-mod_aiproofreader-main`. Moodle requires the exact plugin folder names:
   - `moodle-mod_aiproofreader-main` → `aiproofreader`
   - `moodle-local_aiproofreaderreport-main` → `aiproofreaderreport`
4. Copy the folders into place:
   - `aiproofreader` → `/path/to/moodle/mod/`
   - `aiproofreaderreport` → `/path/to/moodle/local/`
5. Set file ownership as shown in Option 1.

Then complete the install using **Finish the Install** below.

> **Using Moodle's built-in plugin installer?** (*Site administration → Plugins → Install plugins*) Upload one ZIP at a time and expand **Show more…** to set **Rename the root directory** to the correct folder name. Because the two plugins depend on each other, the installer may report a missing dependency on the first upload. Placing both folders manually (Options 1 or 2) avoids this.

---

## Finish the Install

Use either method.

**Web browser:** Log in as a site administrator and go to *Site administration → Notifications*. Moodle detects both plugins. Click **Upgrade Moodle database now**.

**Command line:**

```bash
cd /path/to/moodle
sudo -u www-data php admin/cli/upgrade.php
```

Both plugins should be listed and installed in the same run.

---

## Verify the Installation

1. *Site administration → Plugins → Plugins overview*: both **AI Proofreader** and **AI Proofreader Report** appear with no warnings.
2. *Site administration → Plugins → Activity modules → AI Proofreader*: the settings page opens.
3. *Site administration → Reports → AI Proofreader Report*: the report opens.
4. In a test course, turn editing on and click **Add an activity or resource**. **AI Proofreader** appears in the list.

---

## Recommended Next Steps

Right after installing, review these settings. Details are on the [[Configuration]] page.

- **Default AI instructions** set the base proofreading philosophy and response format for every activity on the site.
- **Student grade level source** pre-fills each new activity's grade level. It defaults to *None* (grade 9).
- **Image input (vision model)** stays off unless you have an OpenAI-compatible vision model endpoint.
- **Surveys** are off by default. Turn them on in AI Proofreader Report's settings if you're collecting research data.
- **Report scope** in AI Proofreader Report's settings sets which student groups the reports cover.

---

## Upgrading

Always upgrade **both plugins together**, since each one requires a matching version of the other.

**Git:**

```bash
cd /path/to/moodle
git -C mod/aiproofreader pull
git -C local/aiproofreaderreport pull
sudo -u www-data php admin/cli/upgrade.php
```

**ZIP:** Replace both folders with the new versions (renamed as above), then visit *Site administration → Notifications*.

Check the [Changelog](https://github.com/bapool/moodle-mod_aiproofreader/blob/main/CHANGELOG.md) before upgrading for any new settings or behavior changes.

---

## Troubleshooting

| Problem | Likely cause / fix |
|---|---|
| "Unmet dependencies" or a missing-plugin warning | One plugin folder is missing or misnamed. Confirm both `mod/aiproofreader` and `local/aiproofreaderreport` exist with exactly those names. |
| Plugin not detected at all | Folder still has the GitHub name (e.g., `moodle-mod_aiproofreader-main`). Rename it. |
| Feedback never appears / stays "pending" | Confirm cron is running and an AI provider with **Generate text** enabled is configured. |
| Image input not working | The vision endpoint's host may be on Moodle's cURL blocked hosts list (*Site administration → General → Security → HTTP security*). |

Still stuck? Open an [Issue](https://github.com/bapool/moodle-mod_aiproofreader/issues) with your Moodle version, plugin versions, and any error messages. Turn on Developer debugging to capture the full error.

---

← Back to [[Home]] · Next: [[Configuration]] →