<p align="center"><img src="icon.png" width="128" alt="Lionleaf Bridge icon"></p>

# Lionleaf Bridge

Lionleaf Bridge lets an app you use, such as one that reads photos of your bookshelves, ask the Claude on your own computer to do a job. You read and allow each kind of job first. Nothing runs until you do, and one button stops everything.

## Download

| Your computer | Download version 0.3.1 | Needs |
|---|---|---|
| **Mac** | [Lionleaf-Bridge-0.3.1.zip](https://github.com/MisterCode415/lionleaf-bridge-releases/releases/download/v0.3.1/Lionleaf-Bridge-0.3.1.zip) | macOS 14 or later |
| **Windows** (test version) | [Lionleaf-Bridge-0.3.1-Setup.exe](https://github.com/MisterCode415/lionleaf-bridge-releases/releases/download/v0.3.1/Lionleaf-Bridge-0.3.1-Setup.exe) | Windows 11, or Windows 10 version 2004 or later, on an Intel or AMD processor |

**Before you try it on Windows:**

- The installer is not signed yet, so Windows will warn you that it does not know who made it.
- It has passed automatic tests, but nobody has yet run a real job with it using their own Claude account. Something may not work.

## 1. Set up Claude first

Bridge uses Claude Code, a program from Anthropic, with your own Claude account. You need a paid Claude plan, such as Pro or Max. The free plan does not include Claude Code, and the ordinary Claude app is not enough by itself.

Anthropic's [guide for new users](https://code.claude.com/docs/en/terminal-guide) shows each step with more help. In short:

**Mac:** press Command and Space, type `Terminal` and press Return. Paste this line and press Return:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows:** press the Windows key and X, and choose Terminal or Windows PowerShell. Paste this line and press Enter:

```powershell
irm https://claude.ai/install.ps1 | iex
```

When it has finished, open a new Terminal or PowerShell window, type `claude`, press Return or Enter, and sign in when your browser opens. After that you can close the window.

## 2. Install Bridge

**Mac**

1. Download the zip above and double-click it, if it did not open by itself.
2. Drag **Lionleaf Bridge** into your Applications folder.
3. Open it from there. If your Mac says it was downloaded from the internet, choose **Open**.

Bridge then has an icon in the menu bar, at the top right of the screen.

**Windows**

1. Download the installer above and open it. If your browser warns you about the file, choose to keep it.
2. If you see "Windows protected your PC", choose **More info**, then **Run anyway**. Do this only for the file from this page.
3. Follow the installer. It does not need an administrator.

Bridge then has an icon near the clock. It may be behind the small arrow there.

If Windows blocks the installer and offers no way to continue, leave your security settings as they are and ask the person who sent you here.

## 3. Connect your app

1. In Bridge, open **Settings**. Under Agents, Claude should say **Ready**. If it doesn't, finish step 1 and choose **Check again**.
2. Choose **Connect an app**, type the address you were given and sign in.
3. Open the app's page in Bridge, read the job under **Waiting for you**, and choose **Allow this job** if you are happy with it.
4. Choose **Turn on**.

Your computer has to be on and Bridge open for jobs to run.

## Good to know

- **Your plan is used.** Every job counts towards the limits of your own Claude plan. You can set how many jobs a day Bridge may run.
- **You can stop at any time.** Choose **Stop everything**. It stays off until you turn it on again.
- **You can see what happened.** **Activity** lists every job, what it was asked and what it did. The full records stay on your computer for 30 days.
- **It has limits.** Bridge gives Claude only the tools of the job you allowed, and no access to your files. It cannot promise that an app you connect is honest, so connect only apps from people you trust.

## Update or remove

Bridge does not update itself. To update, quit Bridge, download the new version from this page and install it over the old one. Your apps and settings stay.

To remove it, first choose **Disconnect** on each app's page in Bridge, which removes its key from your computer. Then quit Bridge. On a Mac, move it from Applications to the Trash. On Windows, uninstall it under Settings > Apps.

## For developers

To let your own app give jobs to Bridge, see [Connect your app to Lionleaf Bridge](docs/connect-your-app.md).

## Something went wrong?

Tell the person who sent you here what Bridge shows for the job under **Activity**.
