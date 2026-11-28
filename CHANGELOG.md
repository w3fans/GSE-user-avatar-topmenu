# Changelog

## 0.8.14

- Release the panel's reserved screen space while autohide is active and restore it on exit, without unregistering Shell chrome. Hover reveal overlays the window without resizing it.
- Place the top-edge reveal target below the panel so it cannot intercept clicks on the revealed panel.
- Detect maximized windows on older GNOME versions and leave other extensions' panel animations alone.

## 0.8.13

- Restore the top bar when focus leaves fullscreen, even if GNOME Shell still considers the primary monitor fullscreen. The all-monitors option still extends the rule to focused fullscreen windows on secondary monitors.

## 0.8.12

- Includes the full 0.8.10–0.8.11 audit remediation
- Remove unintended patch-backup source files from the SU package
- Verify both public and SU archives against explicit allowlists before publishing, with regression tests for backups, duplicates and unsafe paths

## 0.8.11

- Includes the full 0.8.10 lifecycle, rendering, autohide, preferences and stable release remediation
- Close the remaining invalid-NVIDIA-index fallback in temperatures and descriptions
- Extract Preferences translations directly with gettext keywords instead of a regex-generated intermediate file

## 0.8.10

- Retain metric actors and keyboard focus across samples; update visible tooltip data and usage bars in place
- Cancel asynchronous file, enumeration and subprocess work per enable lifetime; reject stale GPU, RAM, power and media callbacks
- Serialize keep-awake acquisition/release, retain cookies across transient failures, and release late acquisitions after disable
- Preserve Shell panel chrome registration and original translation; use hover-driven reveal and horizontal monitor intersection
- Exclude layered/virtual disks, reset device baselines, report invalid NVIDIA indices as unavailable, and add independent network endpoint aggregation
- Add accessible metric ordering buttons, compact spacing and source diagnostics; preserve touchpad restoration settings
- Ship Slovenian and Polish core UI catalogs with English fallback and a checked catalog compilation workflow
- Expand lifecycle, persistent-rendering, failure-recovery and data-source tests; use stable/beta minor parity for both public and SU releases

## 0.8.9

- SU: fade keyboard backlight to zero over two seconds after inactivity; input cancels dimming and restores the original brightness
- Fixed GNOME 45–47 layout compatibility by detecting the BoxLayout property instead of the Clutter enum
- Publish written changelog notes for every release, identify SU assets as public personal builds, and mark SU releases as prereleases
- Fixed manual release dispatch, added push/PR validation, made required checkers fail closed, and fixed rebuilding tags from outside the repository
- Preserve the saved touchpad mapping across Reset to Defaults and clear the menu translation reference on disable

## 0.8.8

- Made SU keyboard backlight inactivity independent of Keep Awake and application idle inhibitors
- Retained keyboard, touchpad, and mouse wake-up, with timer cleanup on disable

## 0.8.7

- Fixed SU startup on GNOME 51 by obtaining the keyboard idle monitor from the backend API
- Skip idle monitor initialization when supported keyboard hardware or its helper is absent

## 0.8.6

- Added Fedora 45 / GNOME Shell 51 compatibility while retaining Shell 45–50 support
- Updated vertical metric layouts for the GNOME 51 orientation API and removed the remaining metrics destruction flag
- Added configurable keyboard backlight inactivity presets with keyboard, touchpad, and mouse wake-up in the private SU companion

## 0.8.5

- Removed the extension lifecycle boolean in favor of nulled resource state
- Explicitly cancel pending subprocesses and remove their timeout sources when
  the extension is disabled

## 0.8.4

- Fixed the Quick Settings Preferences action on GNOME Shell 50, where the API
  returns no Promise
- Added an exact-model Gigabyte G5/G6 Hardware Preferences page, cyan keyboard
  backlight controls, live fan status, firmware-auto recovery, and bounded
  full-speed tests to the private `su` companion only
- Kept every privileged hardware helper and UI module out of the public EGO ZIP

## 0.8.3

- Added exact-model Gigabyte G6 KF keyboard controls, timed full-fan tests, and CPU/dGPU fan telemetry to the private `su` companion only
- Kept the public EGO extension privilege-free and excluded unvalidated Gigabyte G5 hardware from the private control allowlist

## 0.8.2

- Replaced the unavailable Diagnostics tab icon with a clearly visible standard Adwaita symbolic icon

## 0.8.1

- Reduced release ZIP size with maximum deflate compression while preserving readable, reviewable source
- Made personal companion SHA-256 files portable by recording the ZIP basename instead of a `dist/` path

## 0.8.0

- Promoted the complete `0.7.x` beta feature set to the next even-minor stable release line
- Restored `release.sh minor` as the canonical automatic path for creating the next stable minor release

## 0.7.1

- Made published SHA-256 files portable by recording the release ZIP basename instead of a local `dist/` path
- Fixed release-asset polling under `pipefail` so a successful GitHub response is not mistaken for a failed `curl`

## 0.7.0

- Reworked hardware polling around bounded asynchronous subprocess and DBus operations so metrics and media checks no longer block GNOME Shell
- Fixed GPU utilization semantics, DRM engine time normalization, CPU/GPU sensor selection, DMI empty-slot parsing, persistent keep-awake deadlines, multi-monitor top-edge geometry, stale tooltips, top-bar metric visibility, and navigation placement
- Added network and disk throughput, GPU and NVIDIA device selection, configurable metric ordering and temperature thresholds, battery-adaptive and lock-aware polling, and keyboard-accessible System Monitor actions
- Added keep-awake presets and remaining time to both menus, animated top-edge panel reveal, account/avatar monitoring, preserved touchpad mappings, diagnostics, reset controls, and localization infrastructure
- Consolidated duplicated menu construction and state synchronization and moved reusable I/O and pure logic into focused modules with automated tests
- Unified public packaging through `package-files.txt`, added required- and forbidden-content gates, corrected GitHub Release assets, and replaced the legacy release flow with validated `su`-first publishing

## 0.6.20

- Fixed the Quick Settings username tile failing to construct because two removed self-disable controls were still referenced during synchronization

## 0.6.19

- Made metric tooltips fully opaque and explicitly raised above application windows

## 0.6.18

- Restored the unused legacy Quick Settings schema key to prevent old cached extension code from failing during an in-place update
- Set explicit compact sizes and colors for the autohide and keep-awake top-bar icons

## 0.6.17

- Removed all self-disable controls so the extension no longer interacts with GNOME's extension manager
- Made the quick settings username tile consistently show or hide only the extension's top-bar entries
- Made the System Loads Preferences page easier to find with a clearer title, visible performance icon, and earlier navigation position

## 0.6.16

- Switched CPU and RAM load indicators to GNOME theme icons instead of custom SVGs or text badges
- Uses `power-profile-performance-symbolic` for CPU and `drive-removable-media-symbolic` for RAM

## 0.6.15

- Replaced CPU and RAM top-bar SVG icons with compact text badges to avoid GNOME Shell SVG scaling/rendering ambiguity
- Kept SVG icons for swap and GPU metrics where the existing shapes render reliably

## 0.6.14

- Changed CPU and RAM metric icons from filled blocks to thin outline artwork for clearer top-bar rendering
- Slightly increased load metric icon size so chip and DIMM details remain visible at panel scale

## 0.6.13

- Renamed the CPU and RAM metric icon files so GNOME Shell does not reuse cached old icon surfaces
- Replaced the CPU and RAM artwork with simpler chip and DIMM silhouettes for clearer top-bar rendering
- Kept privileged RAM slot discovery out of the extension to stay within GNOME review guidelines

## 0.6.12

- Made the packaged CPU and RAM metric icons clearer at small top-bar sizes
- Refreshed CPU model tooltip text after async file reads complete instead of keeping the initial fallback
- Avoided permanently caching unavailable RAM hardware inventory from the first early/permission-limited read

## 0.6.11

- Addressed GNOME review feedback for version 12
- Changed extension-level signal ownership to `connectObject(..., this)` with matching `disconnectObject(this)`
- Replaced external session command spawning with GNOME Shell `SystemActions`
- Replaced the extension-disable command spawn with Shell extension-manager handling
- Consolidated repeated menu switch setup and cleanup into shared helper functions

## 0.6.10

- Switched metric SVG loading to the same `Gio.icon_new_for_string()` pattern used by established GNOME extensions
- Added built-in symbolic fallbacks for metric icons if a packaged SVG cannot be found

## 0.6.9

- Fixed packaged metric SVG icons being too dark to see on the GNOME top bar
- Kept the reviewer-friendly packaged icon files while restoring visible CPU, RAM, swap and GPU symbols

## 0.6.8

- Addressed GNOME review feedback for the rejected upload
- Moved metric artwork back to packaged SVG icon files instead of embedded SVG path strings
- Removed elevated command usage from RAM hardware detection
- Switched file content reads to cached async `Gio.File.load_contents_async()`
- Used `connectObject()` for the main Shell and metric actor signal cleanup paths
- Ensured keep-awake refresh timeout removes any existing source before creating a new one
- Updated release packaging so GNOME 45+ uploads do not include compiled schema artifacts

## 0.6.7

- Replaced plain metric hover text with tooltips that can show horizontal usage bars
- Added usage progress bars to CPU, RAM, swap, iGPU and dGPU tooltips
- Added separate options to show usage and temperature metrics in colored mode or default white mode
- Expanded the extension description to mention usage icons, temperature icons, and detailed metric tooltips

## 0.6.6

- Reworked the CPU monitor icon so it no longer resembles a settings gear
- Added no-prompt `sudo -n dmidecode -t 17` fallback for RAM type, locator, speed, and part number details
- Added DRM engine-counter fallback for iGPU usage when `gpu_busy_percent` is unavailable
- Split usage and temperature polling into separate Preferences controls and refresh timers
- Updated the extension description for publication with the current monitoring and keep-awake features

## 0.6.5

- Embedded the custom hardware icon vectors directly in the extension
- Fixed custom icons falling back to generic GNOME symbols after normal local installation
- Removed the requirement to package separate metric SVG files

## 0.6.4

- Added a purpose-built metric icon set based on CPU, DIMM, swap, and GPU hardware shapes
- Added distinct CPU-temperature and GPU-temperature icons
- Added RAM type and populated DIMM count to the memory tooltip when exposed by EDAC or readable SMBIOS
- Added detected iGPU and dGPU model information to temperature tooltips

## 0.6.3

- Prevented NVIDIA polling from probing or initializing a dormant or broken driver
- Required an already loaded NVIDIA module, control device, and initialized GPU before running `nvidia-smi`
- Added a one-minute retry delay after unavailable or failed NVIDIA checks
- Limited successful NVIDIA polling to at most once every five seconds
- Replaced packaged load icons with reliable built-in GNOME symbolic icons
- Added compact `i` and `d` markers to distinguish integrated and dedicated GPU icons

## 0.6.2

- Added a configurable polling interval for load and temperature metrics
- Added Celsius/Fahrenheit selection and optional decimal temperature values
- Added automatic keep-awake triggers for focused fullscreen apps and active MPRIS media playback
- Added selectable 15, 30, 60, and 120 minute keep-awake timers
- Made the panel sun indicator reflect manual and automatic keep-awake activity

## 0.6.1

- Added clear symbolic icons for CPU, memory, swap, integrated GPU, and dedicated GPU metrics
- Added explicit spacing around every load and temperature metric
- Added NVIDIA load, VRAM, model, and temperature detection through `nvidia-smi`
- Improved hybrid AMD and dedicated GPU classification

## 0.6.0

- Promoted the monitoring feature set from the `0.5.x` beta line to the stable `0.6.x` release line
- Increased spacing between individual metrics and added a clearer gap between load and temperature groups
- Documented the project convention that even minor versions are stable and odd minor versions are beta/development releases

## 0.5.3

- Added compact identifiers beside load columns so CPU, memory, swap, iGPU and dGPU are easier to distinguish at a glance
- Anchored load bars to the bottom so zero or low values no longer appear centered inside the column
- Reduced the default Preferences window size again to make the frame feel tighter around the settings

## 0.5.2

- Removed internal workflow notes from the public README and changelog

## 0.5.1

- Changed load metrics from text labels into compact colored capacity columns with hover details
- Added color-coded thermometer-style temperature metrics with degree-symbol values
- Reduced the default Preferences window size to avoid the overly padded feel

## 0.5.0

- Added optional top-bar columns for CPU, memory, swap, iGPU and dGPU load, with separate enable switches and left/right placement
- Added optional CPU, iGPU and dGPU temperature columns, with independent enable switches and left/right placement
- Added Shell-native hover detail boxes for metric columns

## 0.4.7

- Increased the default Preferences window size so the settings pages require less scrolling

## 0.4.6

- Expanded the extension description to mention restoring middle-click paste, primary selection copy, and three-finger middle click for GNOME 50 and Fedora 44 users

## 0.4.5

- Added the Fedora 44 desktop convenience toggles to both extension menus, not only Preferences
- Grouped menu settings into cascading submenus for Display, Desktop, Autohide, and Extension behavior so the RHS menu stays manageable

## 0.4.4

- Added GNOME Shell 50 to the supported extension versions for Fedora 44 and GNOME 50.1 systems
- Expanded the extension description in metadata and Preferences to better reflect the current feature set
- Added desktop convenience switches in Preferences for primary selection paste and three-finger middle click on touchpads

## 0.4.3

- Added separate options for displaying the username and avatar in the top bar, so each element can be shown or hidden independently
- Mirrored those new display toggles into the extension menus for quick access
- Kept the panel label readable by falling back to the hostname or username when one of the top-bar text elements is hidden

## 0.4.2

- Renamed the quick-settings click preference and menu switches so the disable-extension behavior is exposed directly as a positive option
- Kept the same underlying behavior: when that option is off, clicking the username tile hides only the top-bar entry

## 0.4.1

- Switched the right-side username tile to handle its main click action directly, so it can reliably hide the top-bar item or disable the extension based on the selected preference
- Limited maximized and top-edge autohide checks to the primary monitor, matching the intended top-bar behavior in multi-monitor setups
- Kept fullscreen autohide primary-monitor-only by default, with the separate all-monitors option still available
## 0.4.0

- Added a preference for what clicking the right-side username tile should do: hide only the top-bar item or disable the whole extension
- Mirrored that quick-settings click mode into the extension menus for easier switching
- Kept fullscreen autohide limited to the focused fullscreen window, with a separate option for applying it on all monitors

## 0.2.32

- Made the right-side username quick-settings tile follow its checked state more reliably when toggling top-bar visibility
- Added an option to limit fullscreen autohide to the primary monitor or apply it on all monitors
- Added a disable action in the Preferences window

## 0.2.31

- Fixed duplicate right-side quick settings username entries by properly destroying the quick settings tile on disable/re-enable

## 0.2.30

- Prevented duplicate quick settings username entries by always clearing any existing RHS tile before adding a new one

## 0.2.29

- Fixed GitHub release packaging so compiled GSettings schemas are no longer shipped in release artifacts

## 0.2.28

- Added GitHub Actions automation to create GitHub Releases and upload the built extension ZIP for future tags

## 0.2.27

- Limited fullscreen autohide to the focused fullscreen window so background fullscreen windows and other monitors no longer hide the top bar
- Updated the project description text for the published listing and built-in metadata

## 0.2.26

- Added a separate preference for showing or hiding the right-side quick settings username tile
- Mirrored that quick-settings visibility toggle in the left menu and quick-settings submenu

## 0.2.25

- Reworked panel autohide to release and restore GNOME's reserved top-bar space instead of only hiding the actor

## 0.2.24

- Updated the support link to the final per-extension donation page under `/bs/`

## 0.2.23

- Replaced the placeholder support link with the live idz.si donation page for Basing development

## 0.2.22

- Split top-bar autohide into separate fullscreen, maximized, and top-edge triggers on a dedicated Preferences page
- Added an About-page support section with a donation link for further development

## 0.2.21

- Extended top-bar auto-hide so it also triggers for the focused maximized window, not only true fullscreen
- Added a dedicated auto-hide status icon in the panel while that mode is enabled

## 0.2.20

- Added an option to hide the GNOME top bar whenever a fullscreen app is active
- Exposed the fullscreen auto-hide toggle in Preferences and in both extension menus

## 0.2.19

- Replaced the right-side popup row with a native quick-settings toggle
- Made the right-side item click toggle the top-bar entry, while the submenu opens from the arrow like GNOME's built-in toggles
- Switched the right-side enabled and disabled styling over to GNOME's own quick-settings colors

## 0.2.18

- Added the remaining top-bar spacing between avatar and name, and between the computer icon and hostname
- Added `Lock Screen` to the left user menu as well as the right-side submenu
- Switched the right-side active state from text color to a highlighted background

## 0.2.17

- Added safer spacing between the name, computer indicator, and keep-awake icon in the top bar
- Added a `Lock Screen` action to the right-side user submenu

## 0.2.16

- Restored the computer icon with hostname text using only plain GNOME actor properties
- Kept the top-bar presentation on the simpler, CSS-free baseline
- Highlighted the right-side user submenu label and icon when the top-bar item is enabled

## 0.2.15

- Reverted the top-bar computer indicator back to plain text hostname display
- Restored the simpler `name at hostname` layout as the stable baseline for release

## 0.2.14

- Replaced the custom avatar background-image rendering with a standard file-backed icon to avoid GNOME Shell CSS parser issues
- Restored a stable 24px avatar size in the top bar

## 0.2.13

- Removed the remaining GNOME Shell CSS warning source from the avatar inline style
- Restored missing changelog entries for the recent 0.2.10 to 0.2.12 fixes

## 0.2.12

- Moved top-bar sizing and spacing from stylesheet rules into JS actor properties

## 0.2.11

- Removed the remaining risky shell CSS properties from the stylesheet
- Added error handling for the quick-settings `Open Preferences` action

## 0.2.10

- Replaced GNOME Shell-unsafe CSS lengths with fixed pixel values

## 0.2.9

- Fixed the top-bar computer-name slot to show hostname text again while staying layout-safe
- Refreshed the right-side user submenu on hostname, keep-awake, and top-bar visibility changes

## 0.2.8

- Restored hostname text next to the computer icon in the top bar
- Added `Show computer name` and `Show in top bar` toggles to both the left user menu and the right user submenu
- Highlighted the right-side user submenu when the top-bar user item is enabled
- Updated `release.sh` to always place a versioned release ZIP in `dist/`

## 0.2.7

- Stabilized the computer-name indicator layout so enabling it no longer changes the top-bar structure
- Kept the top-bar computer indicator as a compact fixed-width icon slot

## 0.2.6

- Kept the top-bar computer-name indicator compact by showing the PC icon without expanding the top-bar text width
- Extended the About page description and author line

## 0.2.5

- Restored a clearly visible computer-name display in the top bar with icon plus hostname text
- Split Preferences into separate pages for General, Keep Awake, and About
- Improved the avatar frame styling for a more circular appearance

## 0.2.4

- Made the top-bar hostname mode more compact by using the computer icon without adding a long extra text segment
- Moved the avatar rendering toward a circular, login-style presentation
- Added a keep-awake switch to the user submenu in the top-right menu
- Kept the top bar hidden when `Show in top bar` is disabled while preserving the user submenu

## 0.2.3

- Expanded declared GNOME Shell compatibility to versions 45 through 49
- Added a helper script to build versioned ZIP assets for GitHub Releases

## 0.2.2

- Added circular avatar styling in the top bar
- Replaced the textual `at` hostname join with a computer icon plus hostname label
- Added a `Show in top bar` toggle to hide the panel item while keeping the quick settings entry
- Kept the quick settings submenu label compact by showing just the user name

## 0.2.1

- Added a top-right quick settings submenu with the user name
- Added `Open Preferences` and `Log Out` actions to that submenu
- Expanded the preferences About section with author, license, description, and version
- Reworked the README with clearer install, update, and project information

## 0.2.0

- Added keep-awake support to block the screen saver
- Added a visible active-state icon while keep-awake is enabled
- Added an option to place the panel item after `Apps` and `Places`
- Added installed-version display in Preferences

## 0.0.6

- Added installed-version display in Preferences

## 0.0.5

- Fixed GObject panel button initialization by switching to `_init(...)`

## 0.0.4

- Registered the panel button subclass with `GObject.registerClass(...)`

## 0.0.3

- Fixed preferences binding to use `Gio.SettingsBindFlags`

## 0.0.2

- Switched to the publishable UUID `user-avatar-topmenu@basing.si`

## 0.0.1

- Initial public version of the extension
