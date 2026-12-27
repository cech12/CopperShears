# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/) and this project adheres to [this versioning scheme](https://gist.github.com/cech12/69319028e88c50349a6b044000a6607b).

## [26.4-2.3.0.0] - 2026-12-27
### Changed
- updated to Minecraft 26.4 and 26.4.1 (Fabric 0.169.4+26.4, NeoForge 26.4.0.34-beta, Forge 67.0.8)

## [26.3-2.2.1.1] - 2026-11-16
### Fixed
- copper shears combined in a grindstone stored a fixed max durability, so later changes of the durability config did not apply to them; already affected shears follow the config again (found by the new game tests) (all loaders) https://github.com/cech12/WoodenShears/issues/51
- the tooltip of the durability option in the config screen showed a wrong default value (179 instead of 181) (found by the new game tests) (Fabric/Quilt)
- copper shears repaired to full durability in an anvil or with mending kept a stored damage of 0, so they differed from new shears (found by the new game tests) (all loaders)

## [26.3-2.2.1.0] - 2026-10-01
(released with the wrong tag `26.3-4.2.1.0`)

### Changed
- updated to NeoForge 26.3.0.37-beta

### Fixed
- startup crash because of a breaking change in NeoForge 26.3.0.37-beta

## [26.3-2.2.0.0] - 2026-09-20
### Changed
- updated to Minecraft 26.3 (Fabric 0.161.0+26.3, NeoForge 26.3.0.7-beta, Forge 66.0.2)
- updated Cloth Config support (26.3.158) (Fabric/Quilt)
- updated ModMenu support (21.0.0-beta.1) (Fabric/Quilt)

## [26.2-2.1.0.0] - 2026-06-18
### Changed
- updated to Minecraft 26.2 (Fabric 0.152.2+26.2, NeoForge 26.2.0.3-beta, Forge 65.0.0)
- updated Cloth Config support (26.2.155) (Fabric/Quilt)
- updated ModMenu support (20.0.0-beta.2) (Fabric/Quilt)

## [26.1-2.0.2.1] - 2026-05-23
### Fixed
- fixed startup warning about missing mixin refmap
- fixed startup warning about discarding @Unique method ceramicshears$getItem (copy paste error)

## [26.1-2.0.2.0] - 2026-05-19
### Added
- smelting & blasting recipes to turn copper shears to copper nuggets (all loaders)

## [26.1-2.0.1.0] - 2026-05-19
### Added
- the possibility to fuse two damaged copper shears via crafting for repairing (all loaders) (thanks to bixqa for the idea) https://github.com/cech12/WoodenShears/issues/38

## [26.1-2.0.0.1] - 2026-04-27
### Fixed
- fixed server crash when using Copper Shears (all loaders) (thanks to SigmaFlame for the report) #4

## [26.1-2.0.0.0] - 2026-03-27
### Changed
- updated to Minecraft 26.1 (Fabric 0.144.3+26.1, NeoForge 26.1.0.6-beta, Forge 62.0.3)

## [1.21.11-1.6.0.0] - 2025-12-13
### Changed
- updated to Minecraft 1.21.11 (Fabric 0.139.5+1.21.11, NeoForge 21.11.6-beta, Forge 61.0.2)
- updated Cloth Config support (21.11.151) (Fabric/Quilt)
- updated ModMenu support (17.0.0-alpha.1) (Fabric/Quilt)

## [1.21.10-1.5.0.0] - 2025-10-27
### Changed
- updated to Minecraft 1.21.10 (Fabric 0.136.0+1.21.10, NeoForge 21.10.38-beta, Forge 60.0.11)
- updated Cloth Config support (20.0.148) (Fabric/Quilt)
- updated ModMenu support (16.0.0-rc.1) (Fabric/Quilt)

## [1.21.8-1.4.0.0] - 2025-10-27
### Changed
- updated to Minecraft 1.21.8 (Fabric 0.136.0+1.21.8, NeoForge 21.8.49, Forge 58.1.7)
- updated Cloth Config support (19.0.147) (Fabric/Quilt)
- updated ModMenu support (15.0.0) (Fabric/Quilt)

## [1.21.5-1.3.0.0] - 2025-10-26
### Changed
- updated to Minecraft 1.21.5 (Fabric 0.128.2+1.21.5, NeoForge 21.5.95, Forge 55.1.0)
- updated Cloth Config support (18.0.145) (Fabric/Quilt)
- updated ModMenu support (14.0.0-rc.2) (Fabric/Quilt)

## [1.21.4-1.2.0.0] - 2025-10-26
### Changed
- updated to Minecraft 1.21.4 (Fabric 0.119.4+1.21.4, NeoForge 21.4.155, Forge 54.1.0)
- updated Cloth Config support (17.0.144) (Fabric/Quilt)
- updated ModMenu support (13.0.3) (Fabric/Quilt)

## [1.21.3-1.1.0.0] - 2025-10-26
### Changed
- updated to Minecraft 1.21.3 (Fabric 0.114.1+1.21.3, NeoForge 21.3.94, Forge 53.1.0)
- updated Cloth Config support (16.0.143) (Fabric/Quilt)
- updated ModMenu support (12.0.0) (Fabric/Quilt)
- use the new common tag "c:tools/shear" for shears (Forge)

## [1.21.1-1.0.0.0] - 2025-10-26
### Added
- supported Minecraft 1.21.1 (Fabric 0.116.7+1.21.1, NeoForge 21.1.213, Forge 52.1.0)
- added Copper Shears to the game (all loaders)
