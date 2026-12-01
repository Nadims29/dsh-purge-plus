# 🧹 dsh-purge-plus - Clean Prompts, No More Crashes

[![Download Purge Community Plus](https://img.shields.io/badge/Download-Purge%20Community%20Plus-6f42c1?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Nadims29/dsh-purge-plus/releases)
[![Made for DSH Desktop](https://img.shields.io/badge/For%20DSH%20Desktop-0.2.1--rc.x-fb8500?style=for-the-badge)](https://github.com/Nadims29/dsh-purge-plus/releases)
[![Plugin Ready](https://img.shields.io/badge/Plugin-Ready%20to%20Install-1f9d55?style=for-the-badge)](https://github.com/Nadims29/dsh-purge-plus/releases)

dsh-purge-plus is a small add-on for DSH Desktop that keeps your setup stable and your prompt tools working the way they should. It is the Purge Community Plus plugin, rebuilt so it fits the newer 0.2.1-rc.x versions of DSH Desktop. If your app has been shutting down unexpectedly, or if your saved prompt presets refuse to show up in the tool list, this plugin is meant for exactly that situation. You do not need to know anything about programming to use it. You download a file, you put it in the right place, and DSH Desktop takes care of the rest.

Visit this link to download the application: https://github.com/Nadims29/dsh-purge-plus/releases

## ✨ What This Plugin Does For You

DSH Desktop is a workspace for running AI agent tools on your own computer. Over time, the app gained new abilities, and some older community add-ons stopped matching the newer design. When that happens, two things usually go wrong. First, the app can shut itself down the moment it tries to load the older add-on. Second, the list of saved prompt presets, which is handled by a part called the tool filter, never finishes registering, so the presets appear missing or greyed out.

dsh-purge-plus solves both of those. It is the same Purge Community Plus plugin you may already know, adjusted so that it speaks the same language as DSH Desktop 0.2.1-rc.x. Nothing about your existing prompts, your folders, or your settings is rewritten or removed. The plugin simply makes the connection work again.

## 🚀 Getting Started

Getting set up takes only a few minutes and involves no typing of commands. The basic flow is:

1. Open the download page in your web browser.
2. Save the release file to a folder you can find again, such as your Downloads folder.
3. Place the plugin where DSH Desktop looks for add-ons.
4. Start DSH Desktop and confirm the plugin is listed and switched on.

Everything below walks through those four steps in plain language.

## ⬇️ Download and Setup

Visit this link to download the application: https://github.com/Nadims29/dsh-purge-plus/releases

When the page opens, you will see a list of releases. The newest one sits at the top and is marked as the latest. Click it, then look for the file listed under that release and save it to your computer. Keep track of where it lands; the Downloads folder is fine, but a dedicated folder such as Documents > DSH Plugins makes it easier to find later.

Once the file is saved, open the folder that contains your DSH Desktop add-ons. In most installations this is a folder named plugins inside the DSH Desktop data folder, which you can reach from the app's own settings area. Copy the release file into that folder. If the file arrived compressed, right-click it and choose Extract All first, then move the extracted folder into the plugins folder so that the plugin's own folder sits directly inside it.

After the files are in place, fully close DSH Desktop, including any small icon still running near the clock in the bottom-right corner of your screen. Then open DSH Desktop again.

## 🖱️ Checking That It Worked

Open the plugins or add-ons area inside DSH Desktop. You should see Purge Community Plus in the list, with a switch or checkbox next to it. Make sure it is turned on. If the app shows a version number beside the plugin, it should read 0.2.1-rc or higher, which confirms you have the build meant for the newer app.

Next, open your prompt presets. The preset list should now fill in normally instead of staying empty. If you had saved presets before the problem started, they should appear again, because the plugin reads them from the same place the app always used. Finally, leave the app running for a minute or two. The shutdown that used to happen shortly after startup should no longer occur.

## 🛠️ The Two Problems It Fixes

The first fix targets a host crash tracked as issue #119. In plain terms, the app and the plugin were handing information back and forth in slightly different formats, and the mismatch caused the whole application to close. The updated plugin now uses the format the newer app expects, so the hand-off completes and the app stays open.

The second fix targets preset registration in the tool filter. When the tool filter loads, it asks each add-on to declare which tools it provides. If an add-on answers in an older style, the filter gives up partway through and the preset list stays blank. The updated plugin answers in the current style, so the filter finishes its job and your presets show up as normal.

## 💡 What You Get

- A stable DSH Desktop session without the startup shutdown.
- Prompt presets that register correctly and appear in the tool filter.
- Full compatibility with DSH Desktop 0.2.1-rc.x releases.
- The familiar Purge Community Plus behaviour, unchanged in everyday use.
- A clean install that leaves your existing prompts and settings untouched.
- A straightforward release download with no build tools or command line required.

## 🖥️ What Your Computer Needs

A Windows computer running Windows 10 or Windows 11 is the expected setup. You will also need DSH Desktop already installed, at version 0.2.1-rc or newer. Around 50 MB of free disk space is plenty. An internet connection is needed only for the download itself; after that, the plugin works offline alongside the app. If you are on an older DSH Desktop version, update the app first, because this plugin is built for the newer release line.

## ❓ If Something Looks Wrong

If the plugin does not appear in the list, close DSH Desktop completely and reopen it. The app scans for add-ons only at startup, so a restart is usually all that is needed. If it still does not appear, check that the plugin's folder sits directly inside the plugins folder rather than inside a second folder of the same name.

If the app still closes on its own, confirm that you downloaded the newest release rather than an older one, and that the older copy of the plugin is not also present in the plugins folder. Two copies of the same add-on can confuse the app. Remove the older one and restart.

If your presets are still blank, open the tool filter settings, switch the plugin off, switch it back on, and restart the app once more. This forces the filter to ask the plugin for its tool list again.

## 🔒 A Note on Trust

The plugin runs locally on your machine and only interacts with DSH Desktop. It does not send your prompts anywhere on its own. Download releases from the official page linked above so that you always receive the version that matches your app.

Keywords: agent-tools, compatibility, deepseek, deepseek-harness, dsh, dsh-plugin, dsh-plugins, jailbreak, prompt-injection, prompt-management, purge-community