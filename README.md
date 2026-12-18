![DeltaWerks Xenarium — a living alien aquarium for Windows. Free preview in active development. Creatures remember gestures and build with stones. Customize two starter tanks or enjoy the screen saver.](Xenarium-header.jpg)

[**Download Xenarium for Windows x64**](https://github.com/DeltaWerksHQ/Xenarium/releases/latest/download/Xenarium-Windows-x64.zip) · [Watch 36 seconds of the reef](https://github.com/DeltaWerksHQ/Xenarium/releases/download/v0.14.0/Xenarium-preview.mp4) · [Release notes and checksums](https://github.com/DeltaWerksHQ/Xenarium/releases/latest)

**Free Windows preview.** No installer, subscription or account required.

In **Open Reef**, trace a gentle gesture at the glass and see how Luma and Ember greet you. On the sand below them, Pip gathers stones, builds sculptures and sometimes falls asleep beside his work. Move a stone and watch what he does next.

## Two ways to start

- **Meet the residents.** Open Reef and Glass Tank each come furnished with a named cast. Switch tanks in **Controls**. Each keeps its own layout and residents.
- **Make your own aquarium.** Press **H** for Habitat, then choose **Blank slate → Apply**. This clears the scenery in that tank and moves everyone to **Reserve** with their names and memories intact. Place scenery by hand or use **Auto-place** with your basket. Press **G** for Lifeforms to bring a favorite back or add and name a new resident.

![In-app view of a sailfin swimming above Pip and his tide shell in Open Reef](Xenarium.jpg)

*Open Reef in the app. The header is concept artwork.*

**In development** — We’re refining the way residents interact and exploring new kinds of reef crawlers. Pip and Nori are the reef masons you can meet today.

## Start here

1. Download **Xenarium-Windows-x64.zip** from the link above. Choose **Extract All** and pick a folder you can write to.
2. Open the **Xenarium** folder and double-click **Xenarium.exe** beside **Read me.txt**. Keep the folder together.
3. Press **Tab** for the controls. Try **Lifeforms** to meet the residents or **Habitat** to rearrange the reef.

This preview is for 64-bit Windows PCs with modern 3D graphics and .NET Framework 4.8. The Windows executables do not carry a publisher certificate yet. Windows may show an unfamiliar publisher warning. Keep your security protections on. [Check the download](#check-the-download) before opening if you have any concerns.

| Key | In the aquarium |
| --- | --- |
| **Tab** | Show or hide the panel |
| **G** | Open Lifeforms |
| **H** | Open Habitat |
| **W** | Follow the reef mason with the panel closed |
| **M** | Mute or restore water ambience |
| **F11** | Switch between a window and full screen |

## Updates and Windows options

Open the same **Xenarium.exe** each time. It checks GitHub for a newer aquarium, verifies DeltaWerks’ update signature and download checksum, and opens the new version automatically. Choose **Open current version** to skip a download. If the network is unavailable, the local aquarium still opens.

Hold **Shift** while opening Xenarium to add a desktop icon, set up the silent screen saver or turn off automatic checks. Choose **Save and open** to save the update preference. For an offline first launch, create an empty file named `offline.txt` beside the launcher before opening it.

The optional shortcuts and screen saver are set up for your Windows user. Keep the extracted folder in place. In Windows Screen Saver Settings, select Xenarium, choose your wait time and review the sign-in option. The saver shows a read-only view of your tank, runs offline and leaves when you return.

## Check the download

GitHub shows a SHA-256 fingerprint beside the ZIP on the [release page](https://github.com/DeltaWerksHQ/Xenarium/releases/latest). Compare it with the result of this PowerShell command from the download folder.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\Xenarium-Windows-x64.zip
```

A match confirms your copy is identical to the uploaded ZIP. To check for malware, right-click the ZIP and the extracted folder and choose **Show more options → Scan with Microsoft Defender**, or use your own antivirus. [Windows scanning instructions](https://support.microsoft.com/en-gb/windows/experience/scan-an-item-with-windows-security)

<details>
<summary>Checks for the 0.14.0 Windows preview</summary>

DeltaWerks downloaded the [published ZIP](https://github.com/DeltaWerksHQ/Xenarium/releases/tag/v0.14.0), matched its SHA-256 to GitHub’s digest and scanned both the archive and the extracted folder locally with Microsoft Defender (security intelligence 1.467.57.0). Defender reported no threats. This result applies to that copy and scan. It does not guarantee safety.

```text
7efb8f2d5aaaad84f9407b984f2933eb837c78e9c26facfbc6835793f53d88c5
```

</details>

## Privacy and removal

Your aquariums and preferences stay on your PC under `%APPDATA%\Godot\app_userdata\Xenarium`. The app sends no analytics or saves to DeltaWerks. GitHub receives normal web requests for update checks and downloads.

If you added shortcuts or the screen saver, remove Xenarium through **Windows Settings → Apps → Installed apps** first. Then delete the extracted folder. Your local saves remain separate.

## Feedback and sharing

[Report a problem or share an observation](https://github.com/DeltaWerksHQ/Xenarium/issues). For a bug, the version, Windows version, graphics card and steps to reproduce it help. Issues are public. Please leave out personal information and save files.

Xenarium is free, closed-source software. Please share [this page](https://github.com/DeltaWerksHQ/Xenarium) with friends. The [license](LICENSE.txt) covers use and sharing. GitHub’s automatically generated source archives contain this page and its supporting files. The playable aquarium is the Windows ZIP linked at the top.
