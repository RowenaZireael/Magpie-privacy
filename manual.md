# Magpie User Manual

> **Magpie 1.21** · [Read online](https://rowenazireael.github.io/Magpie-privacy/en.html) · [Download PDF](https://rowenazireael.github.io/Magpie-privacy/Magpie_1.21_EN.pdf) · [中文版](https://rowenazireael.github.io/Magpie-privacy/)

Version 1.13 · iPhone, iPad and Mac · iOS / iPadOS 26.0 or later

Last updated: 18 October 2026

[中文版](manual_CN.md)

Magpie is a molecular visualisation and geometry-processing application for iPhone, iPad and Mac. It reads molecular coordinates and calculation outputs, provides a structure editor and local force-field optimisation, and generates quantum-chemistry input and coordinate files. Supported text wavefunctions can be used to calculate molecular orbitals locally on the device GPU. An SSH connection provides access to remote calculation directories and Multiwfn analysis.

## Contents

Feature guides: [local GPU orbitals](#111-molecular-orbitals), [orbital grid and backend settings](#113-local-gpu-settings-and-remote-routing), [CUBE sharing](#114-share-an-orbital-cube), [high-resolution PNG export](#46-export-a-png-image), [3D model and animation export](#45-export-3d-models-and-animations), and [settings](#13-settings).

1. [General use and first steps](#1-general-use-and-first-steps)
2. [Files and folders](#2-files-and-folders)
3. [Connecting to a server](#3-connecting-to-a-server)
4. [Viewing and measuring structures](#4-viewing-and-measuring-structures)
5. [Building and editing molecules](#5-building-and-editing-molecules)
6. [Force-field optimisation](#6-force-field-optimisation)
7. [Generating input and coordinate files](#7-generating-input-and-coordinate-files)
8. [Calculation results](#8-calculation-results)
9. [Trajectories](#9-trajectories)
10. [CUBE surfaces](#10-cube-surfaces)
11. [Molecular orbitals and Quick ESP](#11-molecular-orbitals-and-quick-esp)
12. [Terminal and interactive Multiwfn](#12-terminal-and-interactive-multiwfn)
13. [Settings](#13-settings)
14. [Common questions](#14-common-questions)

## 1. General use and first steps

### 1.1. Working environment

Local is Magpie's on-device file area. Structure viewing, editing, force-field optimisation, input generation, CUBE rendering, calculation-result analysis and supported molecular-orbital calculations run locally. An SSH host adds a remote file browser and Terminal. Quick ESP and interactive Multiwfn require the server's Multiwfn installation; molecular orbitals can use Local GPU or Remote Multiwfn as described in section 11.

The workspace consists of a file browser, a document area and Results. On iPhone, files and results share a switchable left sidebar; on iPad, Results uses a bottom drawer. The Molecular Orbitals list and terminal panels open alongside the document. Controls are named as they appear in the app throughout this manual.

Atom numbers shown in Magpie start at 1. Geometry controls use Å for distances and degrees for angles. Generate converts the numbering and units into the selected program's input syntax.

### 1.2. Open a structure

1. Choose **Local** on the server selection screen.
2. Tap the import button in the file browser and choose an XYZ, MOL2, CIF or PDB file from Files.
3. Tap the imported file to open its structure.
4. Drag with one finger to rotate, pinch to zoom, and drag with two fingers to move the view.
5. Tap the ruler to measure distances and angles, or the pencil to edit the geometry.

### 1.3. Build a molecule

1. Enter Local and choose **New 3D Model**.
2. Use **Add atom** or **Add group** to place atoms and fragments.
3. Connect the atoms and adjust their positions.
4. Tap the play button in the editor toolbar to optimise the structure.
5. Open **Generate**, choose **XYZ** or **MOL2**, enter a file name and tap **Save**.

Choose XYZ for coordinates, or MOL2 to retain the structure's bond information.

### 1.4. Review a calculation

Import a supported calculation output file and open it. Use **Results** to switch between the structure trajectory, calculation details, convergence plots, vibrations and analysis. For ORCA IRC and scan calculations, keep the accompanying coordinate and trajectory files beside the main output.

### 1.5. Example: a first coordinate file

Choose New Text File and enter the following XYZ record:

```text
3
Water
O   0.000000   0.000000   0.000000
H   0.758602   0.000000   0.504284
H  -0.758602   0.000000   0.504284
```

Save it as `water.xyz` and open it from the file list. The first line is the atom count; the second is a comment; each remaining line gives an element and its Cartesian coordinates in Å. This file can be used to try the measurement, editor and Generate controls without a server connection.

## 2. Files and folders

### 2.1. File formats

| Type | Formats | Use |
| --- | --- | --- |
| Molecular coordinates | `.xyz`, `.mol2`, `.cif`, `.pdb` | View, measure, edit and generate new files |
| Calculation input | Supported quantum-chemistry input formats, including `.inp`, `.gjf` and `.com` | Open the geometry; use Open as Text to edit the input itself |
| Calculation output | Text output from supported quantum-chemistry packages, commonly `.out` and `.log` | Structures, energies, optimisation, vibrations, IRC, scans and electronic excitations |
| Volumetric data | `.cub`, `.cube` | Molecular orbitals, WFN Analysis, Interaction and ESP surfaces |
| Trajectory | Multi-frame `.xyz`; `.dcd` with a reference XYZ | Play a sequence of structures |
| Local GPU wavefunction | `.mwfn`, `.fchk`, `.fch`, `.molden`, `.wfn`, `.wfx` | Calculate supported real molecular orbitals locally; also open supported remote text files |
| Additional remote wavefunction | `.gms`, `.chk`, `.gbw` | Requires server Multiwfn; CHK and GBW also need their converters |
| Text | `.txt`, `.text`, `.md`, `.csv`, `.tsv` | Read and edit text |
| Images | PNG, JPEG, HEIC / HEIF, GIF, BMP and TIFF | Preview, zoom and pan |

XYZ files, including multi-frame trajectories, accept element symbols, atomic numbers 1–118, or mixed notation in the element column. Supported Cartesian input blocks also accept atomic numbers; generated coordinates continue to use element symbols. MOL2 reading distinguishes common lowercase GAFF atom types from similarly named elements using the atom name and type.

### 2.2. Navigate and organise

Tap a folder to enter it. The **../** row at the top returns to the parent folder. The path field lets you jump to a directory; **Filter files** narrows files while keeping folders visible for navigation. Hidden entries still follow Show Hidden Files. Opening or closing a file refreshes the current directory automatically; use **Refresh** to check for new remote calculation output at any time.

Long-press a file, or right-click with a pointer, to open its menu:

- **Open as Text** opens the raw contents of an input, output or other text-based file.
- **Copy** selects an item to copy; use **Paste** in the destination directory to create the copy.
- **Rename** changes the file name.
- **Delete** removes the selected item after confirmation.
- **Export File** saves a copy through the system file interface.
- **Download to Local** copies a remote file into Magpie's on-device workspace.

Use **New Folder** to create a directory. Drag a file onto a folder to move it there, or onto **../** to move it up one level. **Settings → File Browser → Show Hidden Files** includes names beginning with a period.

Folder menus also provide **Rename**, **Export Folder**, and, for remote folders, **Download to Local**. Folder downloads and exports retain subfolders, empty folders, hidden files and binary contents. Download to Local keeps existing items by assigning a unique name to the new copy.

### 2.3. Import from Files or another app

The import button copies files into the directory currently open in Magpie. In Local, the destination is on the device. In Remote, the files are uploaded to the open server directory. An existing file is kept and the imported copy receives a unique name.

You can also share a compatible file from another app and choose Magpie. It opens in Local. If you were connected to a server, Magpie disconnects and imports the shared file into the Local root; if you were already in Local, it uses the current folder. DCD files are imported for later attachment to an XYZ structure. Import wavefunction files using Magpie's own import button.

### 2.4. Edit text

Choose **New Text File**, or use **Open as Text** on an existing file. Edit the contents and use the checkmark **Save** button in the document header. **Save As** creates a separate file in the current directory. Saved text uses Unix line endings, suitable for calculation inputs and shell scripts.

### 2.5. Drag files and folders between apps

1. Open Local or connect to an SSH server, then navigate to the destination directory.
2. Drag files or folders from Files or another app into the Magpie workspace. You can drop into the workspace even when the sidebar is hidden.
3. Magpie copies them into the directory open when you drop. In SSH, this uploads the contents to the server. Existing items are kept under their original names; incoming copies receive unique names.
4. To copy items out, drag a file or folder from Magpie to an app that accepts it. Remote items are downloaded for delivery; the source remains in place.

Whole-folder transfers preserve the directory structure. Uploads and downloads show progress. Cancelling an outward drag does not start an export download. Dragging a file onto a folder within Magpie moves that file; dropping it on a non-target workspace area cancels the drag.

After an incoming drop, Magpie opens the last supported top-level file; folders are imported without opening. DCD files remain available for attachment to a reference XYZ. With GPU-Accelerated Orbitals enabled, supported text wavefunctions can open in Local or Remote without Multiwfn. Other remote wavefunction formats require Multiwfn; local CHK and GBW cannot be parsed.

Individual `.cub` / `.cube` files support up to **2 GiB**. Other transferred files and complete folder trees retain the **512 MiB** limit; a CUBE inside a folder does not raise the folder's total allowance. Symbolic links are not followed. For GOAT and other results with companion files, transferring their containing folder helps preserve matching names.

### 2.6. Copy and paste

1. Long-press or right-click a file and choose **Copy**. In Local, you can also copy a folder.
2. Navigate to the destination directory and choose **Paste** from the file-browser menu. You can also choose Paste from a folder’s context menu to copy directly into that folder.
3. Paste again to create another copy. Existing items are kept; each new copy receives a unique name when needed.

Copy and Paste work within the current Local or SSH connection. Switching connections clears the copied item. For transfers between SSH and Local, use Download to Local or the import controls described above.

## 3. Connecting to a server

### 3.1. Add an SSH host

1. Return to the server selection screen and add a host.
2. Enter a **Name**, **Host**, **Port** and **Username**. The default SSH port is 22.
3. Choose an authentication method and enter or import its credentials.
4. Tap **Save**, then select the host card to connect.
5. Complete the host-key and authentication prompts. The remote browser opens at the account's home directory.

| Authentication method | What to enter |
| --- | --- |
| Password | The account password |
| Password + Passcode | The password and, optionally, a current passcode; further prompts appear during authentication |
| Private Key | Import an OpenSSH private key file |

When editing an existing host, leaving the password blank keeps the saved password. The saved private key stays in place until another key file is imported. Long-press the host card to edit its settings.

For a server that asks you to approve a push notification and then press Enter, approve the notification, leave the response field empty and tap **Continue**.

The back-to-server-list button disconnects the current server. Local files remain available from the Local card.

### 3.2. Prepare Multiwfn

Install Multiwfn on the server and make it available in its shell environment. For the two binary wavefunction formats, specify the paths to the corresponding conversion programs in the Multiwfn settings:

| Wavefunction | Converter path to configure |
| --- | --- |
| `.chk` | `formchk` |
| ORCA `.gbw` | `orca_2mkl` |

Supported text wavefunctions can use the local GPU without Multiwfn. Other remote formats and Quick ESP use Multiwfn. Put remote analysis sources in a writable calculation directory. XYZ extraction and MWFN conversion run from that source directory and write exports into separate temporary directories. Configure converter paths in the Multiwfn settings; absolute helper paths are useful when analyses run in temporary directories.

### 3.3. Multiwfn Prewarm Command

Open the host editor, expand **Advanced**, and enter a **Multiwfn Prewarm Command** when the server needs an environment setup or a foreground resource allocation before running Multiwfn.

Use a single-line shell command that loads the required environment or enters the allocation shell. Include the resource and queue options used by your cluster. The command must complete its setup without further interactive input and keep the session in the foreground.

The prepared environment is shared by interactive Multiwfn, Molecular Orbitals and Quick ESP. It is separate from the ordinary Terminal. Closing a Multiwfn analysis keeps the environment ready for the next one; disconnecting ends it. If an allocation expires, reconnect to prepare a new environment.

For example, if the Multiwfn executable is installed in `/opt/Multiwfn`, the following prewarm command adds that directory to the analysis environment:

```sh
export PATH=/opt/Multiwfn:$PATH
```

Replace the directory with the installation path on the server. A cluster allocation command belongs in the same field when Multiwfn is to run on an allocated compute node; its queue, time and resource options are those of the cluster.

### 3.4. Switching apps, locking the screen and reconnecting

With an SSH connection open, switching apps or locking the device requests temporary background execution to keep the shared connection and its readers active. The system decides how much background time is available; this is not an indefinite connection guarantee.

When Live Activities are enabled and available, a Lock Screen card displays the magpie and **SSH connected**. The activity is removed when you return to Magpie, disconnect, change servers or the background time expires. The card does not extend the system's background time.

On return, Magpie checks the original connection through SFTP. A healthy connection keeps the existing shell. If it has failed, Magpie updates the connection status, retains ordinary terminal history and provides manual-reconnect guidance. The check waits while a file transfer is active.

For long calculations, use the server's normal job scheduler or session-management tools. The Live Activity is a connection indicator, not a guarantee that a remote job will survive a lost SSH session.

## 4. Viewing and measuring structures

### 4.1. Scene controls

| Action | Gesture or control |
| --- | --- |
| Rotate the view | One-finger drag |
| Zoom | Pinch |
| Pan | Two-finger drag; pointer scrolling also pans |
| Set the rotation centre | Tap an atom outside editing and measurement modes |
| Fit the structure again | **Reset view**, the circular-arrow button |
| Rotate continuously | Auto-rotation button |
| Measure | Ruler button |
| Edit geometry | Pencil button |
| Red–blue stereo view | Glasses button |

Outside editing and measurement modes, tap an atom to make it the centre of subsequent view rotation. The atom is highlighted. Tap another atom to change the centre, or use **Reset view** to return to the overall structure centre and reset the view.

The glasses button enables a red–blue anaglyph for matching 3D glasses. Adjust the red and blue intensity sliders to balance the two images. Surface overlays are not displayed in red–blue mode.

On iPhone, switch the left sidebar between files and Results using its toolbar control, and drag the divider to resize it. Opening a molecule selects Results; opening text or an image selects files. Hide the sidebar from its toolbar and restore it with **Show Sidebar** in the document header. On iPad, use the header's Results button for the bottom drawer and drag panel dividers to adjust the workspace. The iPhone molecular workspace uses landscape orientation; Terminal and Multiwfn use portrait orientation.

### 4.2. Measurements

Enable the ruler, then tap atoms in order:

- Two atoms: distance in Å.
- Three atoms, A–B–C: angle at B.
- Four atoms, A–B–C–D: dihedral angle about B–C.

Tap a selected atom to remove it from the measurement. Double-tap empty space to clear the selection. Measurements leave the coordinates unchanged. When scrubbing a trajectory with the same atom count and element order, selected atoms remain selected and the values update for the current frame.

### 4.3. Bonds

MOL2 files retain their explicit bond information. For coordinate-only structures, Magpie determines connections and bond orders from the geometry and local chemical environment. Aromatic, amide and resonant bonds share a partial-double visual style while retaining their separate chemical meanings.

In **Settings → Molecule Viewer**, **Show Hydrogen Bonds** is on by default. It displays suitable hydrogen contacts as pale pink dashed lines. The structure needs explicit hydrogen atoms; these contacts are for display and leave the structure’s bond assignments unchanged.

**Dynamic Bonds** is off by default. Enable it to update connections and bond orders from the current geometry during trajectory and vibration playback. With it off, Magpie uses the reference bonds. With Dynamic Bonds off, multi-frame XYZ and DCD trajectories use the final frame’s connections and bond orders throughout playback. Geometry Editor uses the bonds you edit.

### 4.4. Element appearance and workspace behaviour

All 118 elements have assigned colours and display radii. The colours aid identification; they are not a measurement of emitted light. Display sizes broadly follow reference covalent radii, with a compact hydrogen display. These visual sizes do not change coordinates, inferred bonds or force-field parameters. Large structures use automatic rendering optimisations. When zooming deeply into a large structure, nearby atoms and bonds fade to reveal the interior; this does not remove atoms from the document.

The interface retains its dark appearance regardless of the system theme. On iPad, use the sidebar divider to resize the file browser, including while GOAT charts are open. Auto-rotation, trajectory playback and vibrations continue while scrolling the file list or result panels; presentations and leaving the app can still pause the scene.

### 4.5. Export 3D models and animations

Tap **Export 3D model**, the square-and-up-arrow button on the molecular canvas, and choose a format. Set the view, surface opacity and bond-display options before exporting.

| Format or menu option | Exported content |
| --- | --- |
| **GLB (glTF 2.0)** | The current molecular structure and displayed surfaces as a static 3D model |
| **USDZ** or **USDZ → Current Frame** | The current structure and displayed surfaces as a static 3D model |
| **USDZ → Animation** | The loaded trajectory as a 3D animation |
| **USDZ Animation** | The active molecular vibration, model rotation, or their combination |

For a trajectory, open a multi-frame document and choose **USDZ → Animation**. To export a vibration, select a mode in Results and start **Play Vibration** first. To export a rotating model, turn on auto-rotation first. While rotation or vibration is active, the USDZ menu offers animation export; stop them to export a static USDZ. An active vibration takes priority over the loaded trajectory.

After preparation, choose **Save to Files**, AirDrop or a compatible app in the system share interface. On iPad, sharing opens in a compact popover anchored to the export button; on iPhone, it opens in a system sheet. Exports retain molecular and surface colours and transparency. Displayed surfaces stay fixed relative to the molecule during trajectory and vibration animations and rotate with the whole model. Dynamic Bonds and Show Hydrogen Bonds also apply to animations. Lighting and material appearance depend on the app used to view the exported model. GLB and USDZ do not include the screen-space Constant outlines; use PNG when you want an image of that appearance.

### 4.6. Export a PNG image

1. Set the view, material, surface opacity and desired frame.
2. Stop auto-rotation, trajectory playback and vibration playback; **Export image** is unavailable while any of these is running.
3. Tap **Export image**, the photo-and-down-arrow button beside or below Export 3D model.
4. After preparation, use **Save Image**, **Save to Files**, AirDrop or a compatible app in the system share interface.

The PNG keeps the canvas aspect ratio, has a **6000-pixel longest edge**, and includes **1000 dpi** metadata and a Display P3 colour profile. It renders the current scene at output resolution, including displayed surfaces and Constant outlines. Controls, measurement text, selection marks and Pencil previews are omitted.

Ordinary PNGs have a transparent background. Red–blue PNGs have an opaque black background and retain the current stereo intensities; surface overlays are absent in this mode. Version 1.13 improves surface occlusion, transparency, lighting and outline consistency with the canvas. For the closest appearance, composite a transparent PNG over the same background colour as the canvas; other backgrounds and colour-compositing behaviour can change its appearance.

## 5. Building and editing molecules

Tap the pencil to enter **Geometry Editor**, or start with **New 3D Model**. Editing starts from the displayed frame, so a trajectory frame can be used as the starting geometry for a new calculation.

### 5.1. Select and move atoms

Choose **Select atoms**. Tap atoms one by one for an ordered selection, drag a rectangle for a group selection, or double-tap to select all atoms.

- **R** rotates the selected atoms.
- **T** translates the selected atoms.
- Drag in the scene after choosing R or T to apply the transformation.
- Tap the active transform again, or press Esc, to leave that transform mode.

These operations change the selected coordinates. Ordinary scene rotation changes only the viewing angle. Tap an active editor tool again to return to view mode.

### 5.2. Add or replace an atom

1. Choose **Add atom**.
2. Tap the element symbol to open the periodic table and choose an element.
3. Choose **Bond Order**: Single, Partial Double, Double or Triple.
4. Tap empty space to add an unconnected atom, or drag out from an existing atom to add a bonded atom.

While Add atom is active, tapping an existing atom replaces its element. Dragging from one existing atom to another creates a bond. If they are already bonded, repeating the drag cycles Single → Double → Triple → Single; a Partial Double becomes Double.

### 5.3. Add a group or ring

Choose **Add group**, then select from **Functional Groups** or **Structures** in **Group / Structure**. Functional groups can be placed in empty space, attached by dragging from an existing atom, or substituted for a terminal atom such as hydrogen. Structures are placed as complete standalone templates in empty space; they do not use drag attachment or terminal-atom replacement.

For example, to build phenol, place **Benzene** on a new canvas, change the fragment choice to **Hydroxyl**, and tap one of the ring's terminal hydrogen atoms. The hydroxyl group replaces that hydrogen and attaches to the ring. Optimise the resulting structure, then save it with Generate.

### 5.4. Edit or remove a bond

In Select atoms mode, select two atoms and long-press the selection. The menu provides **Add Bond** or **Delete Bond**, the bond-type choices, and **Delete Atoms**. With a larger selection, use Delete Atoms to remove the selected atoms.

### 5.5. Change a bond length, angle or dihedral

Tap the atoms in order rather than box-selecting them. The matching geometry button appears in the editor toolbar.

| Ordered selection | Control | Moving side |
| --- | --- | --- |
| A, B | Bond Length | The A side moves; B stays fixed |
| A, B, C | Angle | A moves around B |
| A, B, C, D | Dihedral | The A side rotates about B–C |

Choose the control and adjust its slider. Distances are shown in Å and angles in degrees. Bond angles can be adjusted continuously from 0° to 360°, including through a straight-line geometry and across repeated drags. Dihedral angles range from −180° to +180°. Use **Reset view** after extending a structure beyond the visible area.

Tap the active geometry control again to return to Select while keeping the selected atoms and their order. R and T are unavailable without a selection or while editing is locked.

### 5.6. Keyboard shortcuts

| Key | Action |
| --- | --- |
| R | Rotate selection |
| T | Translate selection |
| Esc | Leave the active transform |
| Delete | Delete selected atoms |
| Command–Z | Undo |
| Shift–Command–Z | Redo |

### 5.7. Save the edited structure

Open **Generate** from Geometry Editor and save the geometry as an input or coordinate file. Save before leaving the editor: **Stop editing** returns to the original document, rather than writing the edited coordinates back into the source file.

### 5.8. Apple Pencil

On compatible iPad and Apple Pencil hardware, activate Add atom or a group/structure tool:

- **Hover** previews placement before contact. Elements preview the replacement position; functional groups preview the attachment atom; structures preview the complete template. The preview does not modify the molecule.
- **Double-tap the Pencil body** in active Add atom mode to cycle Single → Partial Double → Double → Triple → Single.
- **Squeeze** opens the periodic table in element mode, or the Group / Structure menu in fragment mode. Squeeze again to dismiss it.

Hover, double-tap and squeeze each require hardware that supports that feature. Pencil editing actions are unavailable while optimisation locks editing. Touch and pointer editing remain available without Pencil. Adding atoms and fragments is more responsive for all input methods, including when extending large structures.

## 6. Force-field optimisation

### 6.1. Optimise a structure

1. Open **Settings → Geometry Editor → Force Field** and choose **UFF** or **MMFF94s**. UFF is the default.
2. Return to Geometry Editor and prepare the atoms and bonds.
3. Tap the editor toolbar's play button, **Optimize geometry**.
4. Watch the geometry relax. You can rotate, pan and zoom the view during optimisation.
5. Let the optimisation converge, or tap pause to accept the displayed geometry.
6. Use **Generate** to save it.

One optimisation is one undo step. To adjust atoms or bonds, pause the optimisation first. Stopping the editor while an optimisation is still running cancels that run.

Both force fields use the current structure and bond assignments. Separate molecules on the same canvas are optimised together, including their intermolecular interactions. For transition-metal coordination structures, choose UFF. MMFF94s supports recognised fused aromatic systems, including larger valid structures, but requires a chemically valid topology. UFF reports an error for elements without supported parameters rather than substituting parameters.

### 6.2. Optimise part of a structure

Enable **Settings → Geometry Editor → Freeze Selected Atoms**. Select the atoms that should remain fixed, then start the optimisation. The selection is captured when you press play; the remaining atoms are free to move. Turn the setting off to return to full-structure optimisation.

### 6.3. Default formal charges

Magpie assigns formal charges for force-field atom typing from the displayed elements, bonds, explicit hydrogens and recognised aromatic or resonance groups. An atom with no bonds uses the following ion-family defaults:

| Isolated atom | Default formal charge |
| --- | --- |
| Alkali metal, such as Li, Na or K | +1 |
| Alkaline-earth metal, such as Be, Mg or Ca | +2 |
| Chalcogen, such as O, S or Se | −2 |
| Halogen, such as F, Cl, Br or I | −1 |

Thus, an unconnected Na atom is treated as Na⁺ and an unconnected Cl atom as Cl⁻. These family defaults apply to unbonded atoms; bonded main-group atoms are assigned charges from their local bonding environment. For example, nitrogen with four single bonds is assigned +1, while oxygen with only one single bond is assigned −1. Hydrogens contribute to this valence count when they are present in the displayed structure.

Transition-metal centres use preset oxidation states for force-field typing, including in coordination structures. The defaults for the first three d-block series are:

| Elements | Default oxidation state |
| --- | --- |
| Cu, Ag | +1 |
| Mn, Fe, Ni, Zn, Ru, Pd, Cd, Pt, Hg | +2 |
| Sc, Y, Cr, Co, Rh, Ir, Au | +3 |
| Ti, Zr, Hf | +4 |
| V, Nb, Ta, Tc | +5 |
| Mo, W, Os | +6 |
| Re | +7 |

The assigned formal charges describe the topology supplied to the force field. **Charge** and **Mult** in Generate set the total charge and multiplicity of the quantum-chemistry input; they do not change these force-field assignments. Each optimisation uses the current structure, so adding hydrogens or changing bond orders updates the charge assignment on the next run.

## 7. Generating input and coordinate files

**Generate** creates a file from the current editor geometry. It opens with ORCA selected; use **Format** to choose a supported quantum-chemistry input format or an XYZ, MOL2, CIF or PDB coordinate file.

### 7.1. Supported quantum-chemistry input formats

1. Choose the program package and **Job**.
2. Set **Functional** and **Basis**. The method menu also includes non-DFT choices; the available controls follow the selected method.
3. Enter **Charge**, **Mult**, **Mem GB** and **Cores**.
4. Set the job-specific options, dispersion and solvation as needed.
5. Review the generated text, enter the file name and tap **Save**.

Mem GB is the total memory setting. For ORCA, Magpie divides it by the core count when writing `%maxcore`. **Additional keywords** adds keywords to the generated input. ORCA provides independent **AuxJ** and **AuxC** menus for applicable methods. Both selections can be used together; **AutoAux** is a global option and is written only once. The generated preview shows the resulting keywords.

The implicit-solvent lists include more common solvents and retain the selected solvent when switching between supported programs. Choose the solvation model and solvent, then check the preview; **None** disables the solvent selection.

| Job | Purpose |
| --- | --- |
| SPE | Single-point energy |
| OPT | Geometry optimisation |
| FREQ | Frequency calculation |
| OPT+FREQ | Optimisation followed by frequencies |
| TS | Transition-state optimisation |
| IRC | Intrinsic reaction coordinate |
| Scan | One- or two-dimensional relaxed scan |
| TDDFT | Electronic excited states |
| AIMD | ORCA molecular dynamics |
| GOAT | ORCA conformational sampling |

For IRC, choose Both, Forward or Backward and set the path controls. For TDDFT, set **Excited states** to the number of roots to request.

Saving from Local writes into the current Local folder. Saving while connected to SSH writes into the current remote directory. Generate prepares the file; run the calculation with the server's normal program or scheduler commands in Terminal.

### 7.2. Relaxed scans

The following procedure uses ORCA as an example.

1. Select **Job → Scan** and choose **Dimensions → 1D** or **2D**.
2. Set the coordinate type to Bond, Angle or Dihedral.
3. Enter the atom numbers in the displayed order. Magpie's atom numbering starts at 1.
4. Set the start, end and point count.
5. For a 2D scan, define Coordinate 2 independently.

An ordered selection of two to four atoms in the editor can prefill Coordinate 1 for a 1D scan. Select Scan as the job explicitly. Bond coordinates use Å; angle and dihedral coordinates use degrees.

For an ORCA bond scan between atoms 1 and 2 from 0.9 to 1.3 Å, enter:

| Field | Value |
| --- | --- |
| Dimensions | 1D |
| Coordinate type | Bond |
| Atom numbers | 1, 2 |
| Start | 0.9 |
| End | 1.3 |
| Points | 9 |

This defines nine positions, including both endpoints, separated by 0.05 Å. The generated block uses ORCA's zero-based indices:

```text
%geom
  Scan
    B 0 1 = 0.9, 1.3, 9
  end
end
```

In a 2D scan, the two coordinates define a grid; for example, 9 points on Coordinate 1 and 7 on Coordinate 2 specify 63 coordinate combinations.

### 7.3. Edit the generated text

The text below the controls is editable. After you make a manual edit, it is kept instead of being regenerated by later setting changes. Tap **Reset** to discard manual text changes and rebuild from the current controls. Reset keeps all selected options and the filename. Changing Format starts a new template.

### 7.4. Coordinate export

- **XYZ** stores element symbols and Cartesian coordinates.
- **MOL2** includes atoms and chemical bond information, including aromatic and amide assignments.
- **CIF** and **PDB** provide coordinate files for workflows using those formats.

These exports use the current structure, not the complete trajectory or calculation output. To keep an original multi-frame file, use **Export File** in the browser.

For the structure and block syntax of ORCA inputs, see the [ORCA 6 input reference](https://www.faccts.de/docs/orca/6.0/manual/contents/structure.html).

### 7.5. ORCA molecular dynamics

In Generate, choose **ORCA → Job → AIMD**. Set the electronic-structure method and the dynamics controls.

| Control | Meaning | Default |
| --- | --- | --- |
| Time step (fs) | Integration time step | 1 fs |
| Steps | Number of MD steps | 1000 |
| Initial temp. (K) | Temperature used to initialise velocities | 298.15 K |
| Thermostat | CSVR, NHC, Berendsen or None | CSVR |
| Bath temp. (K) | Thermostat target temperature | 298.15 K |
| Time constant (fs) | Thermostat coupling time | 100 fs |
| Trajectory Format | XYZ or DCD | XYZ |
| Stride | Write a trajectory frame every N steps | 1 |

**Keep center of mass** controls the centre of mass during the simulation.

#### 7.5.1. Cell walls

Under **Cell wall**, choose None, Cube, Rectangular, Sphere or Ellipsoid. Enter the dimensions in Å and the wall spring constant in kJ/mol/Å². These are non-periodic harmonic walls.

With a wall selected, **Center geometry at origin** moves the geometry's arithmetic centre to the origin in the generated input. It leaves the editor coordinates unchanged. This is a preparation step, separate from Keep center of mass during the run.

#### 7.5.2. Output files

For an input named `sample.inp`:

- XYZ output uses `sample_traj.xyz`.
- DCD output uses `sample_traj.dcd` and a reference structure, `sample.xyz`.

After running the calculation, refresh the remote folder. Open the XYZ trajectory directly, or open `sample.xyz` and attach `sample_traj.dcd` as described below.

#### 7.5.3. Example: write a DCD trajectory

With a structure open in Geometry Editor, choose ORCA and AIMD, then use these settings:

| Control | Value |
| --- | --- |
| File name | `sample.inp` |
| Time step (fs) | 0.5 |
| Steps | 2000 |
| Initial temp. (K) | 298.15 |
| Thermostat | CSVR |
| Bath temp. (K) | 298.15 |
| Time constant (fs) | 100 |
| Trajectory Format | DCD |
| Stride | 10 |
| Cell wall | None |
| Keep center of mass | Off |

The simulation length is 1 ps and the coordinate output interval is 5 fs. Generate writes the following MD block alongside the chosen electronic-structure settings and coordinates:

```text
%md
  Timestep 0.5_fs
  Initvel 298.15_K
  Thermostat CSVR 298.15_K Timecon 100_fs
  Dump Position Format XYZ Stride 0 Filename "sample.xyz"
  Dump Position Format DCD Stride 10 Filename "sample_traj.dcd"
  Run 2000
end
```

After the calculation, open `sample.xyz` and load `sample_traj.dcd` from Results. Detailed MD command definitions are in the [ORCA 6 molecular-dynamics reference](https://www.faccts.de/docs/orca/6.0/manual/contents/detailed/moldyn.html).

### 7.6. ORCA GOAT conformational sampling

1. Open a structure in Geometry Editor and choose **Generate → ORCA → Job → GOAT**.
2. Select **Mode**: standard GOAT, ENTROPY, EXPLORE, REACT, DIVERSITY or COARSE.
3. Set **Workers**, **Max. global iterations**, **Temperature** and **Energy window** as needed.
4. Review the generated input and save it. Run the sampling calculation using your ORCA installation; Magpie prepares inputs and analyses results rather than running ORCA on the device.
5. Keep the final output and matching `.finalensemble.xyz` together for result viewing.

Workers, Temperature and Energy window can be left blank as **Default**; their keywords are omitted so ORCA uses its defaults. The input temperature is separate from the temperature slider used to explore result populations. COARSE requires fragment definitions to be completed in the editable preview.

Supported settings can be recovered from GOAT inputs and output echoes. Imported non-default advanced settings are retained in the preview even when they have no dedicated form control. Switching to Gaussian changes the GOAT job back to OPT.

### 7.7. ORCA TDDFT and spin–orbit coupling

1. In Generate, choose **ORCA → Job → TDDFT** and set **Excited states**.
2. For a closed-shell singlet calculation, set **Additional spin states** to **Triplets** to include triplet states. The default is **None**.
3. Turn on **SOC** to request spin–orbit coupling. This also includes Triplets. SOC is off by default, and these singlet–triplet options are available for closed-shell singlet references.
4. Save the input, run the calculation with ORCA, then open the output in Magpie to inspect the spectra, transitions and SOC results.

## 8. Calculation results

Open a supported calculation output and show **Results**. The panel menu follows the data recorded in the calculation. On iPad, drag the Results drawer upward to give tables and plots more room.

### 8.1. Details and optimisation

**Details** contains **Info**, **Thermo** and **Convergence** tables. Use them for the program and job information, charge and multiplicity, energies, thermochemical quantities and convergence criteria.

For an optimisation, use the trajectory controls to inspect individual steps. The convergence plots show how the reported criteria change through the optimisation and highlight the current step.

### 8.2. Vibrations

Choose **Vibrations**, select a mode from the frequency menu, then tap **Play Vibration**. The arrows move between neighbouring modes. **Displacement Amplitude** changes the size of the displayed motion. Frequencies are shown in cm⁻¹; negative frequencies identify imaginary modes in the output.

For ORCA QM/MM outputs, motion is mapped to the displayed real QM atoms and link atoms remain stationary. Modes with negligible real-QM motion appear disabled under **Unavailable Modes**; playback and navigation use **Available Modes**. If none are available, **No QM Motion** appears and playback is disabled.

### 8.3. IRC and one-dimensional scans

Choose **IRC** or **Scan** in Results to view the energy profile and its linked trajectory. Tap a point on the curve to display that geometry. Relative energies are shown in kcal/mol.

Keep ORCA's companion files in the same folder as the main output. Magpie reads the available IRC paths, combined scan coordinates and numbered or trajectory XYZ files when assembling the results.

### 8.4. Two-dimensional scans

Tap **2D Scan** in the Results header to open the potential-energy surface.

- **Surface** shows a rotatable 3D energy surface for a complete grid.
- **Contour** shows the two scan coordinates and the energy contours.
- **Top view** and **Reset view** adjust the 3D presentation.
- Selecting a point in the contour view links it to the corresponding molecular frame.

The axes use the scan coordinates and relative energy in kcal/mol. Incomplete grids use the contour view, with gaps retained where calculation points are missing.

Ordinary sample markers are smaller and less opaque on dense grids so they obscure less of the surface or contours. The selected point remains prominent; all sample points remain available.

### 8.5. UV–Vis and orbital transitions

For a TDDFT or other supported excited-state output, **UV-Vis** displays the absorption spectrum against wavelength in nm. The displayed FWHM (full width at half maximum) gives the peak width used for spectral broadening.

**Transitions** lists the excited states, orbital pairs, spin labels and contribution percentages reported or derived from the output. This is separate from the Molecular Orbitals sidebar, which generates spatial orbitals from a wavefunction file.

### 8.6. GOAT conformer ensembles

Place the GOAT `.out` and its matching `.finalensemble.xyz` in the same Local or Remote directory, then open the `.out`. For example, keep `sample.out` with `sample.finalensemble.xyz`. The output supplies the final conformer table; the ensemble supplies the geometries. Initial optimisation trajectories and intermediate search ensembles are not substitutes for the final ensemble.

In **Conformation**, use the conformer menu or slider, or select a bar in either chart. The 3D structure and both chart selections change together. ORCA conformer numbering starts at **0**, independently of Magpie's atom numbering.

- **Population** shows percentages and **Relative energy** uses kcal/mol.
- On iPad, population is on the left and energy on the right; on iPhone, population appears above energy.
- **Temperature** defaults to 298.15 K for each newly opened document and ranges from 0 to 500 K. Changing it recalculates normalised Boltzmann populations from relative energies and reported degeneracies without changing the selected conformer.
- At 0 K, only the lowest-energy conformer or tied lowest-energy conformers receive population, weighted by degeneracy.
- Original percentages from the output remain in Details as **ORCA population**. Recalculated values can differ slightly because the output energies are rounded. Moving the slider neither reruns GOAT nor changes the saved results.

If the final table and ensemble are missing, damaged or inconsistent, Magpie displays a GOAT-specific error. Check that both files come from the same completed calculation and retain their matching names.

### 8.7. Spin–orbit coupling (SOC)

Open an ORCA output containing SOC results. In **UV-Vis**, the original and SOC-corrected spectra appear one above the other when both are available. Drag horizontally to pan or pinch horizontally to zoom the wavelength range; the plots remain aligned. Trackpad zoom is also supported. **Reset** restores the initial range, and vertical scrolling moves through the Results panel.

Choose **SOC** to see the coupling table, sorted by strength in cm⁻¹, and the linked singlet–triplet energy diagram. Select a table row to highlight its two states and their connection. The diagram includes S0 and displays energies in eV. **Transitions** provides the orbital contributions for the reported excited states. The available tabs and plots follow the data present in the output.

## 9. Trajectories

### 9.1. Multi-frame XYZ

Open the XYZ file and select **Trajectory**. Tap Play, drag the Frame slider to inspect a particular structure, and adjust **Speed** in frames per second. Enable **Settings → Molecule Viewer → Loop Trajectory Playback** to repeat the sequence.

Loading prepares the trajectory's bonds before displaying the document, so large trajectories may take longer to open. Playback uses the original frames without interpolation.

The document opens at its final frame. The initial playback speed is set from the number of frames; use Speed to change it. See [Bonds](#43-bonds) to choose fixed or dynamic bonding.

### 9.2. DCD with a reference XYZ

1. Put the DCD and its reference XYZ in the same Local or Remote folder.
2. Open the single-frame XYZ.
3. In Results, tap **Load trajectory (.dcd)** beside Details.
4. Choose the matching DCD file.
5. Loading finishes at the final DCD frame with playback paused and the speed set for the new frame count. Use the Trajectory controls to play or inspect the frames.

The XYZ supplies the element identities and atom order; the DCD supplies the changing coordinates. Use the XYZ written with the trajectory so that both have the same atom count and ordering. Magpie reads standard ORCA-style DCD coordinate trajectories; fixed-atom compressed and four-dimensional variants need conversion before import.

To reuse a frame, pause at that frame, enter Geometry Editor and choose Generate.

## 10. CUBE surfaces

Open a `.cub` or `.cube` file and choose a mode in **CUBE Visualization**.

| Mode | First CUBE | Second CUBE | Display |
| --- | --- | --- | --- |
| Molecular Orbital | Orbital values | — | Positive and negative orbital lobes |
| WFN Analysis | A signed scalar field, such as a Fukui function or spin density | — | Positive green and negative blue surfaces |
| Interaction | The field defining the surface | The field used for colouring | A blue–green–red coloured surface |
| ESP | Electron density | Electrostatic potential | Potential mapped onto a density surface |

### 10.1. A single-field surface

Open the CUBE, choose Molecular Orbital or WFN Analysis, then adjust the Surface controls in Results. WFN Analysis displays the data already contained in the CUBE; generate that field in your analysis program first.

### 10.2. A coloured surface

1. Open the CUBE that defines the surface geometry.
2. Choose Interaction or ESP.
3. When Magpie asks for the colouring CUBE, tap the second file in the browser.
4. Adjust the isovalue and appearance after the pair loads.

For ESP, open the density CUBE first and the potential CUBE second. For Interaction, use the surface and colouring fields produced by the same analysis. Keep both fields in the same molecular coordinate system.

### 10.3. Surface controls

- **Iso Value** selects the value at which the surface is drawn.
- **Render Quality** changes the surface sampling quality; the default is **Ultra**.
- **Surface Opacity** makes the surface more transparent or opaque.
- **Settings → Molecule Viewer → Surface Material** chooses **Constant**, **Lambert**, **Satin**, **Glossy** or **Toon**. Lambert is the default.

Lower the render quality while adjusting a large surface, then raise it for closer inspection.

CUBE surface generation now uses the GPU for Molecular Orbital, WFN Analysis, Interaction and ESP. The former GPU Cube Acceleration switch has been removed. **GPU-Accelerated Orbitals (Beta)** in Analysis controls wavefunction-to-orbital calculation, a separate operation from extracting a surface from an existing CUBE.

Use [Export 3D model](#45-export-3d-models-and-animations) to save the displayed molecule and surface as GLB or USDZ.

### 10.4. ESP colour scale

The scale runs from blue at the minimum through white at the midpoint to red at the maximum. Values are in atomic units. Tap an endpoint to edit it; on iPad the fields are edited inline, while iPhone uses a separate prompt.

**Auto** fits the range to the potential values sampled on the currently displayed density surface. After changing Iso Value, tap Auto again to fit the new surface. To compare several structures using the same colours, enter the same minimum and maximum for each. White marks the middle of the chosen range and represents zero only for a symmetric range.

For example, a minimum of −0.030 and a maximum of +0.030 a.u. place zero at white. With −0.020 and +0.040 a.u., white represents +0.010 a.u. Values below or above the chosen limits use the endpoint colours.

### 10.5. Save CUBE data to Local

For remote CUBE files, choose **Save** for a single field or **Save Both** for a paired surface. Select an existing Local folder or create a new one. Both files are needed to reopen an Interaction or ESP pair.

## 11. Molecular orbitals and Quick ESP

Molecular orbitals can be calculated on the device GPU from supported text wavefunctions, or through a remote Multiwfn installation. Quick ESP requires remote Multiwfn.

### 11.1. Molecular orbitals

1. In **Settings → Analysis**, leave **GPU-Accelerated Orbitals (Beta)** enabled for local calculation.
2. Open **Local** and select the bundled **methanol.mwfn** example, or import a supported wavefunction. You can also open a wavefunction from an SSH directory.
3. Tap **Molecular Orbitals** in the workspace header.
4. Browse energies, occupations and HOMO / LUMO labels; unrestricted wavefunctions have separate α and β columns.
5. Select an orbital to display its surface. The selection status identifies **Local GPU** or **Remote Multiwfn**.
6. Adjust **Iso Value**, **Render Quality** and **Surface Opacity** in Results.

Local GPU supports common real molecular Gaussian-basis `.mwfn`, `.fchk` / `.fch`, `.molden`, `.wfn` and `.wfx` files, including supported Cartesian and pure s–g functions. Complex/spinor, periodic and higher-angular-momentum inputs are not supported locally. WFN/WFX files may omit virtual orbitals; only the actual orbital list is shown.

The initial preparation prioritises HOMO−3 through LUMO, then completes HOMO−5 through LUMO+2 where these orbitals exist. Double-tap a more distant orbital to prepare uncached orbitals between it and the nearby cached region of the same spin. Ordinary selection and range preparation retain your current isovalue and opacity. Use **Orbital Energy Unit** in Settings to choose a.u. or eV.

### 11.2. Quick ESP

1. Open a remote wavefunction with Multiwfn available.
2. Tap **Quick ESP** beside Molecular Orbitals.
3. Multiwfn generates electron-density and electrostatic-potential CUBEs. Magpie displays the coloured surface and fits the initial colour range.
4. Adjust the isovalue or enter a common colour range for comparisons.
5. Choose **Save Both** to keep both CUBEs in a Local folder, or **Skip** to continue viewing without saving.

Quick ESP remains available with remote Multiwfn even if molecular-orbital evaluation uses Local GPU. It is unavailable in Local or on remote connections without Multiwfn. Reopen saved density and potential CUBEs through the ESP pairing workflow to inspect the result offline.

### 11.3. Local GPU settings and remote routing

| Setting | Meaning |
| --- | --- |
| **GPU-Accelerated Orbitals (Beta)** | On by default. Enable local orbital calculation; turn off to use the existing remote Multiwfn workflow where available. Local wavefunctions require it to be enabled. |
| **WFN File Size threshold (MB)** | Default **10 MB**, using decimal MB. With remote Multiwfn available, a supported text input strictly smaller than the threshold can be downloaded for local calculation. Changing this value affects subsequent opens. |
| **Grid Points per Axis** | Default **120**, accepted **16–360**. Its cube is a nominal total-point budget; actual X/Y/Z counts adapt to molecular shape with equal spacing and can slightly exceed that budget after endpoint rounding. |

Local inputs and supported remote text inputs without Multiwfn bypass the size threshold. Remote CHK/GBW always require Multiwfn and their configured converters. With Multiwfn available, larger or binary inputs first display extracted geometry, then may be converted to MWFN. Magpie uses local calculation if the converted file is below the threshold and compatible; otherwise it retains Remote Multiwfn. An already-large MWFN is not repeatedly converted. A valid current local snapshot can be reused.

Increase the grid setting for finer orbital sampling, at the cost of computation, memory, storage and CUBE export size. **Render Quality** controls surface extraction from the sampled grid and is a separate setting. The local grid surrounds molecular and basis centres with 6 Bohr of padding per face; very diffuse or Rydberg orbitals can extend beyond this region. Increasing the point setting refines spacing without enlarging that padding.

When you change the grid with the orbital sidebar open, Magpie recalculates the selected orbital first, then prepares the frontier window. The existing surface remains until its replacement is ready; selection, isovalue, opacity and Render Quality are retained. The Iso Value slider is temporarily unavailable while local MO computation is active and becomes available again afterwards.

Computed grids use a bounded RAM cache and temporary disk storage. Local orbital and remote analysis caches each have a 3 GB disk allowance; old entries can be evicted and recomputed. These allowances are not a total app-memory limit or permanent storage. Share results you want to retain.

### 11.4. Share an orbital CUBE

Select an orbital, then use its **CUBE sharing button in the Molecular Orbitals sidebar**. In the system share interface, choose Save to Files, AirDrop or a compatible app. The exported name follows `<wavefunction name>_<native orbital index>.cub`; spin channels retain distinct source indices.

Local GPU results are written as standard CUBE data, while remote results reuse the generated CUBE. There is no separate Save to Local button for molecular orbitals. To keep an exported orbital in Magpie, save it through the system interface and import the CUBE into Local. A saved CUBE can be reopened without the original wavefunction or a server connection.

## 12. Terminal and interactive Multiwfn

### 12.1. Terminal

While connected to SSH, open **Terminal** from the workspace header. It starts in the current remote directory. Use it to run commands, submit calculations and inspect the server's output. Close the panel with its × button when finished, then refresh the file browser to see new files.

Use mouse or trackpad dragging to select terminal text, then copy with the context menu or **Command–C**. **Ctrl–C** interrupts the foreground command rather than copying. **Esc** is delivered to terminal applications such as vi. Selection remains available as new output arrives.

Mouse-wheel and two-finger trackpad scrolling move through ordinary shell history. In full-screen terminal applications such as vi, scrolling is sent to the application using its supported mouse or cursor-key behaviour.

For background session behaviour and reconnecting after locking the device, see [Switching apps, locking the screen and reconnecting](#34-switching-apps-locking-the-screen-and-reconnecting).

### 12.2. Interactive Multiwfn

Select a remote analysis file and open **Multiwfn** from the header. The panel contains the program's terminal output and shortcut buttons for recognised menu options.

Tap a numbered option or enter the response directly in the terminal. Continue through Multiwfn's menus as you would in an SSH session. The restart button starts the analysis again for the selected file. Use the program's exit command or close the panel to end the analysis; the prepared environment remains available until you disconnect.

Remote Multiwfn orbital calculations, Quick ESP and interactive Multiwfn share the Multiwfn environment. Finish or close the current analysis before starting another of these tools. The ordinary Terminal is a separate session.

## 13. Settings

| Section | Setting | Use |
| --- | --- | --- |
| Molecule Viewer | Viewer Background | Choose the canvas background |
| Molecule Viewer | Lighting Intensity | Adjust the main light |
| Molecule Viewer | Fill Light | Adjust illumination in shaded areas |
| Molecule Viewer | Show Hydrogen Bonds | Display hydrogen contacts as dashed lines; on by default |
| Molecule Viewer | Dynamic Bonds | Update connections and bond orders during trajectory and vibration playback; off by default |
| Molecule Viewer | Atom & Bond Material | Choose Constant, Lambert, Satin, Glossy or Toon for atoms and bonds; default Lambert |
| Molecule Viewer | Surface Material | Choose the surface material independently from the same five options; default Lambert |
| Molecule Viewer | Loop Trajectory Playback | Repeat trajectories |
| Geometry Editor | Force Field | Choose UFF or MMFF94s |
| Geometry Editor | Freeze Selected Atoms | Hold the selected atoms fixed in the next optimisation |
| File Browser | Show Hidden Files | Show dot-prefixed files and folders |
| Analysis | GPU-Accelerated Orbitals (Beta) | Calculate supported molecular orbitals on the device GPU; on by default |
| Analysis | WFN File Size threshold (MB) | Remote backend selection threshold; default 10 MB; see section 11.3 |
| Analysis | Grid Points per Axis | Local orbital grid setting; default 120, accepted 16–360; actual axes adapt to molecular shape |
| Analysis | Orbital Energy Unit | Choose a.u. or eV |

Constant gives flat shading with visible contour outlines, Lambert diffuse lighting, Satin soft highlights, Glossy stronger highlights, and Toon stepped light and shade. Atom & Bond Material and Surface Material are saved independently. Existing saved preferences are retained when updating the app.

About shows the app version. Credits and Open Source Software list the scientific software, libraries and their notices, including Jmol as a reference for some element colours.

## 14. Common questions

### 14.1. Where did my generated file go?

Generate saves into the current browser directory. Look in Local if you were working locally, or refresh the remote directory if you were connected to a server. CUBE Save / Save Both uses the Local folder chosen in its destination picker. Orbital CUBE sharing and PNG/3D exports use the destination chosen in the system share interface.

### 14.2. How do I keep an edited structure?

Use Generate before stopping the editor. Choose MOL2 to keep the bond assignments, or XYZ for coordinates. Use Open as Text when the task is to change the original input file rather than create a new geometry file.

### 14.3. Why is there no DCD button?

Open the single-frame reference XYZ first and show Results. The DCD attachment button appears for that structure. Put the DCD in the same folder.

### 14.4. Why are vibrations, spectra or scan points missing?

Open the main calculation output containing those results. A coordinate file contains geometry rather than frequency or excitation data. For ORCA IRC and scans, include the companion files in the same directory and refresh the folder before reopening the output.

### 14.5. Why will a wavefunction not open?

For Local, enable **GPU-Accelerated Orbitals (Beta)** and use a supported `.mwfn`, `.fchk` / `.fch`, `.molden`, `.wfn` or `.wfx` file. Local CHK and GBW are binary and cannot be parsed. Remote CHK/GBW and other unsupported inputs require Multiwfn; check `formchk` or `orca_2mkl`, a writable source directory and the prepared environment. Reconnect if a cluster allocation has ended. Unsupported local basis or wavefunction semantics require conversion or a supported remote workflow.

### 14.6. What should I change when force-field optimisation reports an error?

Inspect the displayed elements, bonds and hydrogens. Correct an unintended bond or bond order in Geometry Editor, then try again. Use UFF for transition-metal coordination. MMFF94s can optimise recognised aromatic and resonance structures, but an isolated generic Partial Double bond needs a defined chemical bond assignment.

### 14.7. Why does a surface look empty or unusually coloured?

For an empty surface, lower Iso Value. For a paired surface, check the order of the two CUBE files. For ESP, tap Auto to fit the displayed surface, or restore the numerical range used for the comparison.

### 14.8. A file is too large to import

Individual `.cub` / `.cube` files support up to **2 GiB**; other imports and complete folder trees retain **512 MiB**. Folder transfers do not follow symbolic links. CUBE files support up to **64,000,000 grid points** and one scalar dataset per file. Available device memory can still limit large surfaces. Lower the local orbital grid setting, regenerate a coarser CUBE, or export a shorter trajectory when needed.

### 14.9. Report an issue

Use the repository's [Issues page](https://github.com/RowenaZireael/Magpie-privacy/issues). Include the Magpie version, device and system version, file type, the steps that reproduce the problem, and the error text. A small example file or screenshot helps reproduce it.

### 14.10. Why did SSH disconnect while the device was locked?

Background execution is temporary and system-controlled. Return to Magpie and let it check the connection; reconnect manually if it reports a failure. Retained terminal history does not mean the old shell is still running. See [section 3.4](#34-switching-apps-locking-the-screen-and-reconnecting).

### 14.11. Why will GOAT results not open?

Open the final GOAT output and keep the matching `.finalensemble.xyz` beside it. Check that the conformer count, element order and energies belong to the same calculation. Do not substitute an optimisation trajectory or an intermediate ensemble. See [section 8.6](#86-goat-conformer-ensembles).

### 14.12. Why is Export image unavailable?

Stop auto-rotation, trajectory playback and vibration playback. Wait for any current export or share presentation to finish, then use Export image.

### 14.13. Why is Quick ESP missing, or a LUMO not listed?

Quick ESP requires remote Multiwfn even when molecular orbitals use the local GPU. WFN/WFX files may contain occupied orbitals only; Magpie shows the orbitals actually present and does not invent missing virtual orbitals or a LUMO.


