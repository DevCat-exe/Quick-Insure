# Changelog

## [2.3.1] - 2026-12-09

### Fixed

- **Motor Insurance:** Updated tariff rates in the motor insurance premium calculator modal.

## [2.3.0] - 2026-10-02

**Overseas Mediclaim Calculator**

### New Features

- **Overseas Mediclaim:** Added Plan A and Plan C travel insurance calculations using the configured age and trip-duration tariffs, including no-cover outcomes.
- **Country entry:** Added JSON-backed country suggestions with free-text entry, Plan A destination restrictions for the United States and Canada, and clear coverage feedback.

### Improved

- **History:** Added Overseas Mediclaim filtering, saved-record display, and result details.
- **Coverage eligibility:** Validate the six-month minimum age at departure and explain age, trip-length, tariff, and Plan A destination exclusions.

## [2.2.0] - 2026-09-29

**Registration and Update Improvements**

### New Features

- **Motor registration:** Optionally enter an English registration for DHAKA-METRO or CHATTA-METRO. The class code accepts two or three letters; series and vehicle numbers are formatted as the user types.
- **Android updates:** Download the APK in-app with progress, then approve installation through Android.
- **Windows installer:** `quick_insure_windows_setup.exe` installs Quick Insure with Start Menu and optional desktop shortcuts, and it can be removed from Windows Settings.
- **Windows updates:** Update from inside the app. Writable folders are replaced in place, while installs under Program Files use the installer and a Windows permission prompt before Quick Insure reopens.
- **Release automation:** GitHub Actions publishes the signed APK, the Windows installer, and the Windows ZIP assets for version tags and provides a manual prerelease test path.

### Improved

- **History search:** Registration numbers, saved details, date formats, and plain or formatted premiums are searchable on mobile and desktop.
- **Registration details:** The number is shown separately in calculation results and saved history.
- **Mobile navigation:** Kept Home and History as the main destinations, removed the separate Settings tab, and placed dark mode on Home.
- **Phone layout:** Calculator scrolling accounts for the system navigation area and landscape phones retain the phone layout.
- **Desktop notices:** Update and save messages use a readable maximum width.
- **Release presentation:** About dialogs avoid repeating the version heading; the Windows app icon and executable metadata use Quick Insure branding.

### Fixed

- **History list:** Corrected the item index after the search/filter row to prevent out-of-range access.

### Availability

- Overseas Mediclaim remains unavailable until verified tariff data is available.

## [2.1.2] - 2026-07-02

### Added

- ⚙️ **Publishing** - Configured production release signing keys and verified Google Play Store readiness

### Changed

- 📝 **Copyright** - Updated copyright year in About dialog and drawer to 2026

### Added

- 🏥 **Home Screen** - Added Overseas Mediclaim card (Coming Soon)

### Fixed

- 🔄 **Update Checker** - Fixed bottom layout overflow on small screens by making the changelog view scrollable

## [2.1.1] - 2026-06-28

### Fixed

- 🔥 **Fire Insurance** - Corrected Sylhet earthquake rate from 0.03% to 0.3%
- 📱 **About Dialog** - Fixed changelog display and responsive constraints
- 🔄 **Update Checker** - Fixed changelog fetching from latest GitHub release

## [2.1.0] - 2026-06-27

### Added

- 🔥 **Fire Insurance Calculator** - New calculator for property insurance with zone-based risk rates
- Checkbox-based risk selection UI for Fire Insurance (Fire, Earthquake, Cyclone, Flood)
- Individual risk premium breakdown in calculation results and PDF export

### Changed

- Improved result popup to display individual risk premiums per risk type
- Enhanced history screen to properly parse and display Fire Insurance risk breakdowns
- Better responsive UI with optimized layouts

# v2.0.3 - Hotfix

This is a technical hotfix to prevent the app from crashing

## 🛠 Internal Changes

- Refactored `MainActivity.kt` to correct package namespace (`com.devcat` instead of `com.example`).
- Fixed `AndroidManifest.xml` activity registration.
- Incremented version code to **3**.

## 📦 Download

Get the update from [F-Droid / Neo Store](https://devcat-exe.github.io/devcat-fdroid-repo/repo).

# v2.0.2

## Fdroid Release!! - Check out [devcat-fdroid-repo](https://github.com/DevCat-exe/devcat-fdroid-repo)

### Fixed

- Fixed Android release signing configuration
- Fixed update issues that required uninstall/reinstall
- Ensured proper versionCode increments for seamless updates
- Proper applicationID configuration

### Improved

- Clarified update flow for external package managers (FDroid / Neo-Store)

### Permissions

- Uses **INTERNET** permission only
  - Required to check for updates and load external links
  - No background network activity

# v2.0.1

### 🐛 Bug Fixes

- **Update Checker** - Fixed crash when GitHub release has no assets
- **Sidebar** - Fixed "vv2.0.0" display to show correct version
- **Sidebar** - Now automatically closes when checking for updates
- **Snackbar** - Fixed horizontal overflow on "Checking for updates" message
- **Snackbar** - All snackbars now use consistent primary color theme
- **Snackbar** - Removed duplicate "latest version" notification

### 🎨 UI Improvements

- **About Dialog** - Increased width for better readability
- **Changelog Dialog** - Increased width for better content display
- **Result Popup** - Made fully responsive with adaptive text sizes for small screens
- **Result Popup** - Total Premium now centered and displayed vertically to prevent text truncation
- **Calculator Cards** - Fixed bottom overflow by adjusting icon size and spacing
- **Overall** - Improved spacing and sizing for phones with small screens (<380px)
- **Overall** - Reduced button padding and margins for better mobile experience

### 📱 PDF Export

- **History Screen** - Updated PDF export to match new professional format from result popup
- **Layout** - Reorganized PDF structure with better sections and formatting
- **Details** - Enhanced PDF export with improved data presentation

### 📝 Feature Updates

- **Home Screen** - Changed "Fire Insurance" card to "Health Insurance" (with heart icon)
- **Coming Soon** - Updated popup to reference Health Insurance instead of Fire Insurance
- **Risk Factor** - Corrected default risk factor from 2.45 to 2.40
- **Discount Options** - Added 30% discount option to motor insurance calculator

### ♻️ Refactoring

- **Deprecated APIs** - Removed `flutter_statusbarcolor_ns` dependency
- **Deprecated APIs** - Migrated to `SystemChrome.setSystemUIOverlayStyle()` for status bar
- **Dependencies** - Removed unused `fluttertoast` dependency

# v2.0.0

# Major Overhaul

### 🚀 Brand New Features

#### 📊 **History Tracking**

- **Complete calculation history** - Never lose your insurance calculations again!
- **Detailed view** - See all your premium breakdowns, discounts, and totals
- **Export to PDF** - Generate professional PDF reports of your calculations
- **One-tap clear** - Clean up your history with a single button press
- **Smart organization** - Automatic date sorting and categorization

#### 🎨 **UI Overhaul**

- **Calculator Cards Redesign** - Sleek new look with better proportions and spacing
- **Brand Consistent Colors** - Deep red gradients that match your brand perfectly
- **Dark Mode Perfection** - Enhanced contrast and readability in dark theme
- **Smooth Animations** - Beautiful tap feedback and transitions
- **Professional Typography** - Better font sizes and spacing throughout

#### 📱 **Motor Insurance Calculator Revamp**

- **Keyboard-Friendly** - Smart padding that adapts when keyboard appears
- **Better Layout** - Optimized for all screen sizes, especially small phones
- **Improved Inputs** - Cleaner form fields with better spacing
- **Enhanced UX** - Smoother user experience with fewer layout issues

### ✨ Major Improvements

#### 🎯 **User Experience**

- **Faster Performance** - Optimized builds and reduced layout rebuilds
- **Better Responsiveness** - Works perfectly on all device sizes
- **Enhanced Accessibility** - Improved text contrast and keyboard navigation
- **Professional Polish** - Every detail refined for a premium feel

#### 🔧 **Technical**

- **Build Optimizations** - Parallel execution, caching, and faster builds
- **Code Quality** - Fixed all deprecations and improved error handling
- **Memory Management** - Better widget lifecycle and state management
- **Stability** - Resolved all layout overflow and rendering issues

### 🐛 Bug Fixes

#### 🎨 **Visual Fixes**

- Fixed RenderFlex overflow issues on narrow screens
- Resolved keyboard interaction problems in calculator
- Corrected matrix transform deprecation warnings
- Improved text overflow handling throughout the app

#### ⚡ **Performance Fixes**

- Fixed async context usage in update checker
- Improved dropdown state management
- Enhanced error handling in all services
- Optimized widget composition for better performance

# v1.1.0

## Improvements

- Enhanced dark mode and theming across all UI, including cards and dialogs.
- Calculator cards now have white text for better readability in both light and dark modes.
- About dialog fetches and displays the changelog for the current app version, supports Markdown, and is fully scrollable.
- Update checker now shows the correct changelog and direct download button in the update popup.
- AppBar titles for calculators now use short, static display names.
- Improved error handling and user feedback throughout the app.

## Bug Fixes

- Fixed all linter and deprecation warnings.
- Fixed runtime errors related to async context usage and state management.
- Fixed text overflow and scrolling issues in dialogs and popups.

# v1.0.0

## Features

- A **Motor Insurance Calculator**.
- A **Fire Insurance Calculator** (Coming Soon).
- Added **Update Checker** to notify users of new versions

## Bug Fixes

- Fixed **Fire Calculator Card** to show a "Coming Soon" dialog.
- Removed redundant **menu button** from the app bar.
- Fixed **update checker** to show a "No Updates" notification when no updates are available.
