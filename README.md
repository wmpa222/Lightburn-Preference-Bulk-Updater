# Lightburn-Preference-Bulk-Updater
Powershell deployment tool to bulk update Lightburn user preferences

A Windows PowerShell GUI utility for distributing a configuration file to the **Default Windows user profile** and **existing user profiles** across computers in an Active Directory organizational unit (OU).

## Why I built this: LightBurn in a computer lab

I manage a lab of computers that use **LightBurn**. Keeping LightBurn preferences consistent across shared workstations is challenging because its settings are stored in a per-user `prefs.ini` file, rather than in one machine-wide configuration.

In my lab, I couldn't find another practical way to distribute that `prefs.ini` file to all the existing user profiles and the Default Windows profile. Changing preferences manually on every computer, and again for every person who has already signed in, takes too much time.

I built this utility so I can **configure LightBurn once, select the updated `prefs.ini`, and deploy it across the lab**. It copies the file to both:

- **Existing user profiles**, so people who have already used a workstation receive the updated preferences.
- **The Default user profile**, so newly created Windows profiles can inherit the same starting preferences.

The file is sent over the network **once per computer**, then copied locally to each profile. This avoids redundant transfers and makes future LightBurn preference changes much easier to roll out.

Although LightBurn motivated the project, the utility can also distribute other per-user application configuration files.

## How it works

1. Select a source configuration file using the GUI.
2. Enter the Active Directory OU containing the target computers and click **Discover Computers**.
3. Select the computers to update.
4. Specify the destination path relative to each Windows user profile.
5. Click **Deploy to Selected Computers** and confirm.
6. Review the per-computer and per-profile results in the deployment log.

The file is **transferred only once per target computer** using PowerShell Remoting. The remote computer then copies that staged file locally into:

- `C:\Users\Default\<relative destination>` for profiles created in the future.
- `C:\Users\<username>\<relative destination>` for existing profile folders.

The temporary staged file is removed after deployment. Existing destination files are overwritten.

### Example: LightBurn preferences

Set the destination to:

```text
AppData\Local\LightBurn\prefs.ini
```

This produces destinations such as:

```text
C:\Users\Default\AppData\Local\LightBurn\prefs.ini
C:\Users\Alice\AppData\Local\LightBurn\prefs.ini
C:\Users\Bob\AppData\Local\LightBurn\prefs.ini
```

The script creates missing destination directories when necessary.

## Requirements

- Windows PowerShell 5.1 on a domain-connected Windows administrative workstation.
- Active Directory PowerShell module (RSAT).
- Permission to query the target OU.
- Administrative rights on the target computers.
- PowerShell Remoting (WinRM) enabled and reachable on target computers.

## Run

Open **Windows PowerShell as Administrator** and run:

```powershell
powershell.exe -STA -ExecutionPolicy Bypass -File ".\Deploy-FabLabPrefs.ps1"
```

> The example script name can be changed to match the filename in this repository.

## Configuration

- **Active Directory OU:** Enter the OU's distinguished name, such as `OU=Workstations,OU=Lab,DC=example,DC=com`. The search includes enabled computer accounts in that OU and its child OUs.
- **Source file:** Browse to the configuration file you want to distribute.
- **Destination:** Enter a file path relative to the user profile, under `AppData\Roaming`, `AppData\Local`, or `AppData\LocalLow`.
- **Computers:** Review and check the targets before deployment.

For a public or reusable version, replace any organization-specific default OU with a generic value before publishing.

## Important behavior and limitations

- **Test on one computer first.** The deployment overwrites existing preferences files and may reset user-specific settings.
- **Default profile:** Updating `C:\Users\Default` is intended to seed *newly created* profiles. Test the behavior with the application and Windows image in use; it does not retroactively update users who already have profiles.
- **Existing profiles:** The script enumerates directories under `C:\Users` (excluding common public/legacy junction folders), not Windows' authoritative profile registry. Unusual profile layouts or redirected profiles may not be covered.
- **No ongoing synchronization:** A later change to the source file requires another deployment.
- **Application behavior:** Some applications may overwrite preferences when running or on exit. Deploy when the application is closed where practical.
- **Offline or inaccessible computers:** These will fail and must be retried later.
- **One network transfer per computer:** The file is staged once per target, then copied locally to its user profiles. It is not transferred separately for each user.
- **Not a backup tool:** Back up important user preferences before overwriting them.

## Publishing and security

Do not commit real preferences files if they contain personal information, tokens, license details, or other sensitive settings. Avoid publishing internal hostnames, OU structures, deployment logs, or credentials. Review the script's default OU and destination path before sharing publicly.

## License
MIT

Add a license file if you want to define how others may use and modify the project.
