# EZ Sign Writer

Target: Santek EZ Sign 4.2-inch, four colors, 400 × 300. Hardware compatibility is unverified.

## First test

Register an App ID with NFC Tag Reading. Create `Applications/Configurations/EPaperNFCDemo-local.xcconfig` with bundle ID, team ID and provisioning profile name as required by the upstream project. Keep signing settings local. Open `Applications/EPaperNFCDemo.xcodeproj` in Xcode, select a physical iPhone, build and run. Test a display refresh using the upstream demo.

## Integration plan

Accept exact four-color PNGs in landscape or portrait. Add a custom URL scheme accepting a validated Drive file ID, download over HTTPS, preview and initiate NFC writing. Verify portrait rotation on hardware. Preserve upstream MIT license and existing working web launcher until testing succeeds. Add App Intents later.
