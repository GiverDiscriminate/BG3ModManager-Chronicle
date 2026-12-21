<a id="top"></a>

![BG3ModManager Chronicle — Baldur’s Gate 3 for Windows](assets/cover.svg)

<h1 align="center">BG3ModManager Chronicle</h1>

<p align="center">
  <strong>Read the changes to your party’s load order before export.</strong>
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#walkthrough">Walkthrough</a> ·
  <a href="#windows">Windows</a> ·
  <a href="#recipes">Recipes</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="release_note.md">Release notes</a>
</p>

> [!NOTE]
> **Unofficial project · Design preview**  
> v1.6.0 “Party Order” describes a proposed release.
> The workflows and sample data below are illustrative. No binaries are published here.

## Why Chronicle?

The party is waiting at the same camp as last week. Everyone has the same number of mods, yet one patch moved above its parent. A campaign snapshot gives the group a common reference.

**BG3ModManager Chronicle** is an independent Windows fork concept based on [LaughingLeader/BG3ModManager](https://github.com/LaughingLeader/BG3ModManager).
The original project organizes Baldur’s Gate 3 mods and exports an active load order to modsettings.lsx.

The Chronicle edition builds its workflow around **Camp snapshots**, **Order lens** and **Party roll call**.

| Project detail | Selection |
| --- | --- |
| Target | Windows 10 and 11 · x64 |
| Edition | Chronicle |
| Release plan | [v1.6.0 · Party Order](release_note.md) |
| Formats | Installer EXE · Portable ZIP |
| Source license | [MIT](https://github.com/LaughingLeader/BG3ModManager/blob/master/LICENSE) |

<a id="highlights"></a>

## What the fork adds

![Camp snapshots · Order lens · Party roll call](assets/guide.svg)

### 01 · Camp snapshots

**Attach a named load-order snapshot to a campaign milestone.**

Record module UUIDs, versions and relative order alongside the campaign name.

> Keep independent histories for solo and multiplayer playthroughs.

### 02 · Order lens

**Match modules by UUID even when the display name changes.**

Distinguish an inserted module from an inversion of two existing entries.

> Check the author’s load-order notes before accepting a suggested move.

### 03 · Party roll call

**Compare each guest list against the host snapshot.**

Group missing modules separately from order and version differences.

> Keep overrides in a separate review list outside the numbered order.

---

<a id="walkthrough"></a>

## Walkthrough

### Moonrise party review

The values and names in this example are illustrative.

| Module | Host slot | Guest slot | Review |
| --- | --- | --- | --- |
| Travel Tools | 01 | 01 | Keep the base module. |
| Camp Wardrobe | 02 | 03 | Check the parent position. |
| Wardrobe Patch | 03 | 02 | Move after its parent for this example. |
| Lantern Dye | 04 | Absent | Agree on the missing package. |

**What to check first**

Read the exported order back before continuing the campaign.

**Where the example stops**

Overrides and external script components may sit outside the visible load order.

### Try the sample

Open [moonrise.csv](assets/moonrise.csv) in a spreadsheet or text editor.
This UTF-8 file contains two example records.

```csv
module,host_slot,guest_slot,decision
CampWardrobe,02,03,review
WardrobePatch,03,02,move
```

---

<a id="windows"></a>

## Windows packages

**Planned for Windows x64 only.** These names identify the intended release assets.

| Package | Proposed asset name |
| --- | --- |
| Installer | `BG3ModManager-Chronicle-1.6.0-win-x64-setup.exe` |
| Portable | `BG3ModManager-Chronicle-1.6.0-win-x64-portable.zip` |

### Before your first session

- **Required** · Baldur’s Gate 3 launched at least once, a valid game profile and the required .NET 8 Desktop and Visual C++ runtimes.
- **Preparation** · Close the game and copy the working modsettings.lsx and campaign saves to a separate location.
- **First check** · Check the game data path, selected campaign and active player profile.

### Installer edition

Choose this for a regular setup on one PC.

1. Select the setup EXE for the version you intend to use.
2. Check the publisher and release source before opening the installer.
3. Choose the installation folder and follow the setup prompts.
4. Open **BG3ModManager Chronicle** from the Start menu.
5. Review the first-session checklist above.

### Portable edition

Choose this for a self-contained copy of the application folder.

1. Select the portable ZIP for the same release.
2. Extract the entire archive into a writable folder.
3. Keep the bundled resources alongside `BG3ModManager-Chronicle.exe`.
4. Open the application from the extracted directory.
5. Keep its local `Data` folder when moving the copy.

> [!TIP]
> Portable mode covers the application and its local preferences.
> External prerequisites and the files you work with remain separate.

### Where preferences belong

| Edition | Planned location |
| --- | --- |
| Installed | `%LOCALAPPDATA%\BG3ModManager-Chronicle\` |
| Portable | `.\Data\` |
| Exported reports | A folder you choose when saving |

---

<a id="recipes"></a>

## Session recipes

### Capture a milestone

1. Select the active campaign and verify the last working export.
2. Name the snapshot Moonrise before patch.
3. Save the host list before moving any modules.

### Reconcile a guest

1. Import the guest list into a comparison tab.
2. Resolve missing UUIDs and compare versions before rearranging rows.
3. Review the patch and parent together after the lists match.

### Check the export

1. Back up the current settings and export to the intended profile.
2. Read the written order back into the comparison tab.
3. Start the game to the main menu and check for a reset.

### Proposed shortcuts

| Shortcut | In the active workspace |
| --- | --- |
| <kbd>Ctrl</kbd> + <kbd>1</kbd> | Capture the current order |
| <kbd>Ctrl</kbd> + <kbd>2</kbd> | Highlight moved modules |
| <kbd>Ctrl</kbd> + <kbd>3</kbd> | Open the party list |
| <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>E</kbd> | Export the current review |
| <kbd>Esc</kbd> | Dismiss the open preview |

These bindings describe the proposed Windows interface.
They apply when the workspace has focus and the cursor is outside a text field.

## Troubleshooting

### Every module looks new

The wrong campaign snapshot may be selected.

**Next step** · Compare the profile label and snapshot date.

### A package has no slot

It may be an override.

**Next step** · Inspect its metadata and follow its author’s installation notes.

### Order resets at launch

A package error may have caused the game to rewrite settings.

**Next step** · Return to the working list and inspect game logs before loading a save.

<a id="faq"></a>

## Frequently asked questions

<details>
<summary><strong>Why use UUIDs instead of names?</strong></summary>

Two revisions can use different display names for the same module. A UUID supplies a stable comparison key when authors preserve it.

</details>

<details>
<summary><strong>Does a snapshot contain PAK files?</strong></summary>

It records a list and its order. Keep allowed local backups of the actual packages separately.

</details>

<details>
<summary><strong>Can my party use different versions?</strong></summary>

Check each author’s multiplayer guidance. Resolve unexplained discrepancies with the host before loading the campaign.

</details>

<details>
<summary><strong>Where can I find the original project?</strong></summary>

Visit [LaughingLeader/BG3ModManager](https://github.com/LaughingLeader/BG3ModManager).
For official downloads, follow the distribution guidance in the original repository.

</details>

---

## Release checklist

The first Windows milestone is **Party Order**.
The following checks define the proposed acceptance criteria.

- [ ] Check the game data path, selected campaign and active player profile.
- [ ] Read the exported order back before continuing the campaign.
- [ ] Compare the exported columns with [the example file](assets/moonrise.csv).
- [ ] Check the installer on a clean Windows x64 profile.
- [ ] Verify that the portable copy finds its preferences after a folder move.

### Beyond v1.6.0

Show a timeline of module moves across successive campaign milestones.

## Feedback

Use the fork’s own issue tracker for edition-specific feedback.
Keep the report small enough for someone else to reproduce.

**Include these details**

Game build, campaign type, affected UUIDs and the smallest order that reproduces the issue.

**Add the environment**

- Windows version and architecture
- BG3ModManager Chronicle version and package type
- Steps leading up to the discrepancy
- Expected result and observed result

Review attachments for account names, personal paths and unrelated data before sharing.

## Credits and licensing

The starting point for this design is [LaughingLeader/BG3ModManager](https://github.com/LaughingLeader/BG3ModManager).
Credit belongs to LaughingLeader and the upstream contributors for the original work.

**Upstream license** · [MIT](https://github.com/LaughingLeader/BG3ModManager/blob/master/LICENSE)

Retain the original copyright and MIT permission notice in copies and substantial portions of the software.

BG3ModManager Chronicle is an independent proposal.
Its name, sample data and release plan do not imply endorsement by the upstream team.

---

<p align="center">
  <a href="#top">Back to top ↑</a> ·
  <a href="release_note.md">Release notes</a> ·
  <a href="https://github.com/LaughingLeader/BG3ModManager">Original project ↗</a>
</p>
