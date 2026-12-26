# <span style="color:#FF6B00">Changelog</span>

<!--
Template for a new release entry (copy below the heading, fill in, uncomment):

## v[Version] - YYYY-MM-DD

### Added
- Added

### Fixed
- Fixed

### Changed
- Changed

### Removed
- Removed
-->

## v20261226 - 2026-12-26

### Fixed

- Fixed a WLED light changing to its Dim-To-Warm color when it is dimmed, after
  its color was set outside Control4 or the driver restarted.
- Fixed a malformed network reply giving Find Controllers a wrong MAC address,
  port or host name for a WLED controller.
- Fixed brightness changes on a WLED light losing their fade when its default
  color rate differed from its default brightness rate.
- Fixed keypad buttons linked to a WLED light keeping their old LED colors after
  the colors were changed in Composer.
- Fixed a WLED light showing a color temperature a few Kelvin off after the
  light was changed outside Control4 or set to a nearby color temperature.
- Fixed a WLED light turning off when its fade from off was stopped, or its
  color was set, right after the fade began.
- Fixed a WLED light jumping to the end of its fade when a button is held during
  it. The light now dims on from where it is and stops where the button is
  released.
- Fixed a WLED light turning off again on a Toggle press that should turn it on,
  when it is in a load group that keeps its loads in sync.
- Fixed keypad buttons linked to a WLED light not lighting their LEDs as the
  light turns on and off.
- Fixed a WLED controller with ten or more segments listing Segment 10 and up
  before Segment 2 in its connections.
- Fixed keypad buttons linked to a WLED preset's Button Link not lighting their
  LEDs while the preset shows.
- Fixed a WLED driver update leaving its old network connections behind on the
  Control4 controller.

<!-- #ifdef OSS -->

- Fixed the Prerelease Update Channel installing an older release when a newer
  beta was out.
- Fixed Update Drivers going back to an older release after Update Channel was
  set to Production.
- Fixed a failed driver update leaving the driver file empty or cut short. The
  old driver file now stays in place.

<!-- #endif -->

## v20261127 - 2026-11-27

### Added

- Added Control4 load groups to the WLED and WLED Segment lights. Each joins a
  load group and follows the group's level, ramps and sync.

### Fixed

- Fixed a WLED or WLED Segment light coming on at a removed brightness preset's
  level when that preset was its on mode.
- Fixed a color preset from the Color Agent lighting a WLED or WLED Segment
  light in the light's own color preset with the same number.

## v20261117 - 2026-11-17

### Added

- Added the WLED and WLED Segment drivers
- Added a Control4 light with color and white, fades, Color On Mode and
  Dim-To-Warm
- Added Advanced Lighting Scenes and keypad button links with LEDs
- Added WLED's effects, palettes, presets and playlists to programming and the
  Extras menu, with preset cycling from keypads
- Added a light for each segment, with the WLED Segment driver
- Added finding controllers on the network, and following a controller when its
  address changes
- Added live updates when the WLED app, a button or another system changes the
  controller
  <!-- #ifdef DRIVERCENTRAL -->
- Added a Support Code property, Cloud Monitoring and a Diagnostics Snapshot
  action
  <!-- #endif -->
