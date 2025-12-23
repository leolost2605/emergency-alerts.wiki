# Release checklist
* Verify the versioning for the new release in Meson and AppData (i.e. if it's a x.y.patch or x.minor.z bump)
* Verify screenshots, AppData, etc.
* Verify/Add release notes to AppData

Then to release:
* Create a new github release with the tag matching the version
* Update the flatpak manifest at https://github.com/flathub/io.github.leolost2605.emergency-alerts. Usually replacing it with the up to date one from the release is enough.