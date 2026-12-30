# Better Totem of Undying (UNOFFICIAL)

A Totem of Undying can do more than restore health. This port lets you tailor what happens when a player takes lethal damage.

## What changes

- Grant water breathing underwater or fire resistance when burning.
- Push nearby mobs away and clear eligible blocks when suffocating. Block removal is enabled by default. Review the exclusions before using this on a shared build server.
- Rescue players from the void near their last recorded footing. The landing point can vary.
- Adjust health, effects, cooldowns and dimension or structure exclusions. Inventory activation is opt-in.

## Installation

Use Minecraft 1.21.1, Java 21, Fabric Loader 0.16.14 or later, Fabric API and Cloth Config 15.0.140 or later. Install on the client and server. This port uses Fabric and Minecraft registry APIs directly and does not require Cerbons API.

Edit `config/better_totem_of_undying.json5` with the game stopped or use Mod Menu for local settings. If using Trinkets, install it with its dependencies on both sides.

## Alpha testing

Dedicated server checks covered totem consumption, regeneration, absorption, mob knockback, water breathing, suffocation block removal and void rescue. A separate test with Trinkets loaded verified an offhand totem on a mob. Equipped charm slots, Inventorio and client rendering remain unverified.

## Credits

Unofficial Fabric port of [Better Totem of Undying by CerbonXD](https://www.curseforge.com/minecraft/mc-mods/better-totem-of-undying). [Original source](https://github.com/CerbonXD/BetterTotemOfUndying/tree/62db3b8df93e5a323212dae6dfb7cc31d265a935) · [Port source](https://github.com/JustHari01/Better-Totem-of-Undying-1.21.1-Fabric-Port) · GPL v3.

AI tools assisted with porting, testing, icon preparation and documentation.

## Build

Use JDK 21 and Gradle 8.14.3. Run `gradle build` and find the release in build/libs. See NOTICE for changes. The checked-out branch used for the port was master at the pinned upstream commit.
