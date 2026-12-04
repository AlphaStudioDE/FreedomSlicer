<p align="center">
  <img src="media/desktop-0.0.35/freedomslicer.png" alt="FreedomSlicer’s blue origami bird logo" width="720">
</p>

# FreedomSlicer — One to rule them all

**One workspace. Your choice of slicing engine, printer, and tools.**

I built FreedomSlicer because I wanted to work with different printers and slicing engines without switching apps every time. Pick your **slicing engine**, **printer**, and **print profile**. Then do the rest in one place, from arranging the model to inspecting toolpaths and exporting G-code.

This is what modularity gives you. Each engine can bring its own profiles, settings, and tools. If your favorite slicer is missing, its developer or someone in the community can build an adapter using the same SDK and module system as the existing integrations. Adding a new engine, printer, or way of working can start with one module.

## Download FreedomSlicer 0.0.35 · Desktop Preview 5

| Computer | Download |
| --- | --- |
| Windows · Intel or AMD 64-bit | [Installer](https://github.com/AlphaStudioDE/FreedomSlicer/releases/download/v0.0.35-platform.5/FreedomSlicer-0.0.35-platform-05.exe) |
| Linux · Intel or AMD 64-bit | [Debian / Ubuntu](https://github.com/AlphaStudioDE/FreedomSlicer/releases/download/v0.0.35-platform.5/FreedomSlicer-0.0.35-amd64.deb) · [AppImage](https://github.com/AlphaStudioDE/FreedomSlicer/releases/download/v0.0.35-platform.5/FreedomSlicer-0.0.35-x86_64.AppImage) |
| Linux · ARM64 | [Debian / Ubuntu](https://github.com/AlphaStudioDE/FreedomSlicer/releases/download/v0.0.35-platform.5/FreedomSlicer-0.0.35-arm64.deb) · [AppImage](https://github.com/AlphaStudioDE/FreedomSlicer/releases/download/v0.0.35-platform.5/FreedomSlicer-0.0.35-aarch64.AppImage) |
| Mac · Apple Silicon | [DMG](https://github.com/AlphaStudioDE/FreedomSlicer/releases/download/v0.0.35-platform.5/FreedomSlicer-0.0.35-mac-arm64.dmg) |
| Mac · Intel | [DMG](https://github.com/AlphaStudioDE/FreedomSlicer/releases/download/v0.0.35-platform.5/FreedomSlicer-0.0.35-mac-x64.dmg) |

[Release notes](https://github.com/AlphaStudioDE/FreedomSlicer/releases/tag/v0.0.35-platform.5) · [SHA-256 checksums](https://github.com/AlphaStudioDE/FreedomSlicer/releases/download/v0.0.35-platform.5/SHA256SUMS.txt) · [Browser demo](https://alphastudiode.github.io/freedomslicer-demo/)

**Planning to slice today? Choose Windows x64.** Slicing engines are separate Store downloads. At release time the public native catalog lists Windows x64 packages. Linux and Mac users can explore the workspace, but need a compatible engine release before slicing through the Store.

**Linux preview.** Both architectures launched in Ubuntu 24.04 virtual machines using software graphics. Local Snapmaker Orca slicing was tested on x64 with a private test catalog. Linux x64 requires an x86-64-v2 compatible CPU. For AppImage, enable execution in the file properties before opening.

**Mac preview.** Both disk images passed integrity and native library checks on macOS. The graphical workflow still needs testing. The apps are ad hoc signed and have no Apple notarization. macOS may block launch.

[Previous Windows preview](https://github.com/AlphaStudioDE/FreedomSlicer/releases/tag/v0.0.35)

![FreedomSlicer 0.0.35 with its origami bird model and vertical tool palette](media/desktop-0.0.35/workspace.png)

## Snapmaker Orca in action

**Snapmaker Orca is our most complete integration today.** Choose a printer and one of its bundled profiles, adjust settings for the whole plate or a single object, assign filaments, slice, and inspect the toolpaths layer by layer. On the **Snapmaker U1**, we’ve tested the whole LAN workflow from a model to a physical print.

The Snapmaker account page opens in its own FreedomSlicer window while **Snapmaker Control** runs in the background. The connections list labels printers by **LAN** or **Snapmaker Cloud**. **U1 Command Center** is an optional module for viewing the camera and controlling the printer. The Store also offers **PrusaSlicer 2** with bundled profiles. [Desktop module release](https://github.com/AlphaStudioDE/FreedomSlicer/releases/tag/native-integrations-desktop-20261202)

![Layer and toolpath preview of a cube sliced with the Snapmaker Orca engine](media/desktop-0.0.35/snapmaker-orca-preview.png)

## A built-in Store for independent developers

Open **Store** and download the modules you need for free. It’s a place for the modules I build and for work by independent developers. To share a module, get the **Developer Kit** from the Store, upload your package to **GitHub Releases**, and submit that version for review. Once approved, people can find and install it right inside FreedomSlicer.

![The official FreedomSlicer Store showing the available modules](media/desktop-0.0.35/store-catalog.png)

## Laser Studio takes the workspace beyond 3D printing

**Laser Studio** shows how far you can take the idea. It adds a dedicated laser engraving workspace where you can edit artwork and text, lay out a batch of parts, and preview or simulate the toolpaths. The **0.105.0** module has its own GitHub release. Availability in FreedomSlicer depends on publication in the Store. [Laser Studio module release](https://github.com/AlphaStudioDE/LaserStudio/releases/tag/laser-module-v0.105.0)

![Laser Studio previewing the engraving toolpaths for a batch of six parts](media/desktop-0.0.35/laser-studio.png)

If there’s a tool you wish your slicer had, you can build it as a module. **What FreedomSlicer can become is limited only by the imagination of the people who build for it.**

## Getting started

1. For the current printing workflow, install the Windows x64 preview and open **Store**.
2. Install **Snapmaker Orca** or **PrusaSlicer 2**, then restart FreedomSlicer.
3. Choose your engine, printer, and print profile. Import a model, click **Slice**, and inspect the toolpaths in **Preview**.

## License

FreedomSlicer and its original assets are proprietary. The public installer contains the desktop runtime. This repository hosts FreedomSlicer desktop releases and documentation. The browser demo and its public Developer Kit have a separate repository. Third-party components retain their own licenses. [FreedomSlicer license](LICENSE.txt)

