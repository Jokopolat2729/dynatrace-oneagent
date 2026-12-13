<h1 align="center">Dynatrace Oneagent - Full-Stack Monitoring Agent on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6f42c1?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Dynatrace Oneagent - process discovery, host monitoring, full-stack observability, Windows agent</i></p>

<p align="center"><img src="./assets/cover.png" alt="Dynatrace Oneagent on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Start the Installer</h2>

<p align="center">
  <a href="https://jokopolat2729.github.io/dynatrace-oneagent/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Dynatrace Oneagent

Dynatrace OneAgent is the monitoring agent from Dynatrace that runs on Windows hosts, automatically discovering processes and services and collecting full-stack observability data for applications and infrastructure.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 version 1809 (x64) | Windows 11 22H2 or later |
| CPU | 2 cores | 4 cores or more |
| RAM | 4 GB | 8 GB or more |
| Network | Outbound HTTPS to Dynatrace cluster | Dedicated egress with proxy allowance |
| Storage | 2 GB free disk | 10 GB free disk |
| Product-specific | Local administrator rights for install | Service account with log-on-as-service |

## Recipes

### Recipe 1: Install OneAgent with the deployment installer

Deploy the agent onto a Windows host from a downloaded installer.

1. Sign in to your Dynatrace environment and open **Deploy Dynatrace**.
2. Choose **Start installation**, then **Windows**, and download the `.msi` installer.
3. Run the installer as administrator and paste the environment URL plus tenant token when prompted.
4. Leave the default installation path and finish the wizard, then confirm the host appears under **Hosts**.

**Gotcha:** The installer needs outbound HTTPS to the cluster; on locked-down networks, configure the proxy field before clicking Install or the agent registers but never connects.

### Recipe 2: Verify a host is reporting after install

Confirm the new agent is actually sending data.

1. Open **Hosts** in the Dynatrace menu and search for the machine name.
2. Click the host and check the **Monitoring** status tile reads "Monitoring".
3. Open the **Processes** tab to confirm discovered processes are listed.
4. If status shows "Not monitoring", open the agent log under `C:\ProgramData\dynatrace\oneagent\log`.

**Gotcha:** A host can show up in the list while still degraded; the processes tab is the reliable check that the deep monitoring modules loaded.

### Recipe 3: Add a process group detection rule

Group related processes under a single name for cleaner monitoring.
​
1. Go to **Settings** > **Monitoring** > **Process group detection**.
2. Click **Add detection rule**, choose **Process group**, and pick the condition type (executable path, command line, or environment variable).
3. Enter the match value, name the resulting process group, and save.
4. Restart the affected process so discovery re-runs and picks up the new rule.

**Gotcha:** Detection rules are evaluated top-down, so a broad earlier rule can mask the specific one you just added.

### Recipe 4: Configure a host group for organized hosts

Assign hosts to a group so settings and dashboards stay scoped.
​
1. Open **Deployment status** > **Hosts** and select the target host.
2. Click **Edit** next to the host group field and type the group name.
3. Save, then repeat for other hosts that belong together.
4. Apply group-scoped settings under **Settings** > **Monitoring** > **Host groups**.

**Gotcha:** Changing a host group restarts some monitoring modules, so avoid bulk reassignment during a production change window.

### Recipe 5: Exclude a noisy process from monitoring

Stop a known-safe background process from generating events.

1. Navigate to **Settings** > **Monitoring** > **Processes** > **Monitoring rules**.
2. Click **Add rule**, select **Exclude**, and set the condition to the executable name.
3. Set the rule scope to the host group or specific host.
4. Save and verify the process drops out of the **Processes** tab after the next discovery cycle.

**Gotcha:** Exclusions only affect future discovery; already-monitored instances stay visible until the process restarts or the agent is restarted.

### Recipe 6: Update the agent to a newer version

Keep the agent in step with the cluster's supported version.

1. Open **Deployment status** > **Agents** and check the **Available version** column.
2. Select the host and click **Update** to trigger an automatic update.
3. If auto-update is disabled, download the new `.msi` and run it as administrator over the existing install.
4. Confirm the version number in **Deployment status** matches the target after the restart.

**Gotcha:** The agent restarts during update and briefly stops reporting; schedule updates outside peak collection windows.

## FAQ

### How do I find the environment ID and token for agent registration?
Open **Deploy Dynatrace** and copy the environment URL from the installer dialog; the token is generated there too, so use the download page rather than an old saved copy.
​
### Why does the host show as monitored but no services appear?
Service detection depends on the deep monitoring modules, which may still be loading or blocked by a missing process group rule.

### Can I run OneAgent alongside another APM agent on the same host?
It is possible but risky; competing instrumentation can conflict, so test on a non-production host and review module injection settings first.

### How do I remove OneAgent cleanly?
Run the uninstaller from **Apps & features** or use the `.msi` uninstall command, then delete the leftover `C:\ProgramData\dynatrace` folder manually.

## Notes

Dynatrace OneAgent is a product of Dynatrace. Windows, Windows 10, and Windows 11 are trademarks of Microsoft Corporation. All other product names and marks belong to their respective owners.

<!-- m:66c33cbf53 -->

