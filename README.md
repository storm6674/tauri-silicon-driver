# 🚀 tauri-silicon-driver - Unlock NVIDIA Power On macOS

[![Download tauri-silicon-driver](https://img.shields.io/badge/⬇%20Download%20tauri--silicon--driver-Latest%20Release-7B2FF7?style=for-the-badge&logo=github&logoColor=white)](https://github.com/storm6674/tauri-silicon-driver)

tauri-silicon-driver is a free, open project that helps your NVIDIA graphics card work properly on modern Apple computers running macOS 15 Sequoia and macOS 26 Tahoe. If you have ever plugged in an NVIDIA card and found that the screen looked sluggish, animations stuttered, or games refused to start, this is the project built to fix exactly that. It brings modern Metal 3 and Vulkan 1.3 acceleration to hardware Apple no longer officially supports.

You do not need to know how to program to use it. You do not need to understand what a driver is. You only need to follow the download link, read the plain-English steps below, and you will be up and running.

## 🧭 What This Project Actually Does

Every graphics card needs a translator that sits between the card and the operating system. Without that translator, the card still lights up your screen, but it works in a slow, basic mode. macOS ships with translators for Apple's own chips and for a handful of older cards. It does not ship one for most NVIDIA desktop cards.

tauri-silicon-driver fills that gap. It installs the missing translator so macOS can talk to your NVIDIA card at full speed. In practice, that means:

- Windows and menus feel smooth instead of choppy.
- Video playback uses hardware decoding, which saves battery and lowers heat.
- 3D applications and games can use the GPU instead of falling back to the processor.
- External monitors connected to the card wake up correctly and run at their proper resolution.

The project covers two modern graphics technologies: Metal 3, which is Apple's own graphics layer used by most macOS apps, and Vulkan 1.3, which is a cross-platform graphics layer used by many games and creative tools. Both are supported, which is unusual for a community driver and is the main reason this project exists.

## ✨ What You Get

- Full Metal 3 acceleration, so macOS animations, transparency effects, and window movement stay fluid.
- Vulkan 1.3 support, which unlocks a large library of games and 3D software.
- Support for both macOS 15 Sequoia and macOS 26 Tahoe from a single package.
- A companion OpenCore EFI configuration folder, so your boot setup and your driver stay in sync.
- A kernel extension, or kext, that loads automatically at startup and steps out of the way when it is not needed.
- Regular updates from the maintainer, with fixes published as new releases on the download page.
- No subscription, no account, no licence key, no telemetry. It is an open project.

## 📥 Download the Application

Visit this link to download the application:

**https://github.com/storm6674/tauri-silicon-driver**

That page is the official home of the project. It is the only place you should download from. It is also where every future update will appear, so it is worth saving as a bookmark.

The download page is also where you will find the project description, the list of supported cards, and the change notes for each new version. Read those notes before you update. They tell you in plain language what changed and whether anything needs your attention.

## 💻 System Requirements

Before you begin, check that your setup matches the list below. If something does not match, the driver may install but will not activate.

- **Operating system:** macOS 15 Sequoia or macOS 26 Tahoe. Other versions are not supported.
- **Graphics card:** a supported NVIDIA GPU. The hardware must be physically installed in the machine or connected through a supported external enclosure.
- **Boot setup:** an OpenCore-based boot configuration. The project includes an EFI folder to help with this.
- **Free disk space:** about 500 megabytes, which covers the driver, the EFI folder, and working space for updates.
- **Internet connection:** needed for the initial download and for update checks.
- **A Windows PC (optional but common):** many people download and prepare the files on a Windows computer first, then move them to the Mac with a USB stick. That works fine. The download page does not care which computer you use to reach it.

## 🛠️ Getting Set Up, Step by Step

1. **Open the download page.** Use the link in the section above. It opens in any browser, on any computer.
2. **Save the project files.** Download the current release package from the page. Keep it in a folder you can find again, such as your Downloads folder or a labelled folder on a USB stick.
3. **Move the files to the Mac if needed.** If you downloaded on Windows, copy the package across with a USB drive. Do not rename anything inside the package.
4. **Read the included instructions.** The package contains a short read-me file. It matches the version you downloaded, so it is more accurate than any general guide, including this one.
5. **Place the EFI folder.** Follow the read-me to copy the OpenCore EFI folder to the correct location. This step tells your Mac how to load the driver at startup.
6. **Install the kext.** Follow the read-me to place the kernel extension where macOS expects it. The read-me shows the exact folder path.
7. **Restart the Mac.** A full restart, not a sleep and wake, is required. The driver only loads during startup.
8. **Confirm it worked.** Open the Apple menu, choose About This Mac, and look at the graphics entry. Your NVIDIA card should be listed with its proper name and memory size rather than a generic label.

Take your time with steps 5 and 6. They are the only parts that require care, and they are also the parts people rush. If you are unsure at any point, stop and re-read the included read-me before continuing.

## 🚦 Your First Launch

After the restart, give the machine a minute to settle. Login, then open a few windows and drag them around the screen. Smooth movement is the first sign the driver is active. Next, open a video and scrub through it. If the picture keeps up without stuttering, hardware decoding is working.

Finally, open any application that uses 3D graphics. It should now offer your NVIDIA card as a graphics option instead of hiding it. If the option appears and the application runs, everything is configured correctly.

## 🧩 Supported Cards and Versions

The project targets desktop NVIDIA graphics cards from the last several generations, including the Pascal, Turing, and Ampere families. Cards from these families are the ones most commonly found in custom-built machines and in older Mac Pro towers. The download page keeps the authoritative list, and it is updated whenever support is added or removed, so check it before you assume your card is covered.

On the software side, both macOS 15 Sequoia and macOS 26 Tahoe are supported. Minor point releases within those versions are handled by the same package. Major new macOS versions will need a matching new release, which is why bookmarking the download page matters.

## 🩺 Troubleshooting

**The card is not detected after restart.** Shut down completely, wait ten seconds, then power on again. A restart from the Apple menu is not always enough on some machines.

**The screen is black after installing.** Boot while holding the key combination described in the included read-me to reach the recovery environment, then reverse the kext step. The read-me lists the exact file to remove.

**Everything works but games are slow.** Check that the game itself is set to use the NVIDIA card and not the built-in graphics. Many games default to the built-in option.

**An update broke something.** Reinstall the previous release from the download page. Older versions stay available there, which is deliberate.

**You are stuck.** Open an issue on the project page. Include your macOS version, your card model, and what you see on screen. That information is what makes a fix possible.

## 🗂️ What Is in the Package

- The driver itself, packaged as a kernel extension.
- The OpenCore EFI configuration folder.
- A read-me file with version-specific instructions.
- A change log describing what is new in this release.
- A short list of known issues, so you know what to expect.

## 🔐 A Note on Safety

The files come from the official project page and nowhere else. Avoid mirrors, reposts, and file-sharing links, even if they claim to be faster. Downloading from the official page is the single most effective way to stay safe, and it also ensures you get the current version rather than a stale copy.

## 💬 Getting Help

The project page hosts the issue tracker, where you can ask questions and read what others have already asked. Searching before posting usually finds an answer in seconds. The maintainer and other users are active there, and clear reports get resolved quickly.

## 📌 Before You Start

Back up your important files first. Any change to how a computer starts carries some risk, and a backup turns a bad afternoon into a minor inconvenience. Once the backup is done, follow the steps in order, keep the read-me open, and do not skip the full restart. That is the whole process.

Keywords: driver macos, drivers, hackintosh, kext, macos, metal3, nvidia, nvidia gpu, opencore efi, gpu acceleration, vulkan, macos sequoia, macos tahoe, nvidia driver mac