# Install on Your Server

[Server Admins](Owner-and-Admin-Guide) · Next: [Set Up the Showroom](Admin-Showroom)

## What you need

| Item | What to use |
| --- | --- |
| Game version | Build **42.21.0** is the package minimum. Check later builds before updating your live server. |
| Main mod ID | `PZ_TSB_AstroluxStructure` |
| TSB Core | Not required |
| Banking mod | Optional; cash works without one |
| Vehicle packs | Optional; every player and the server need matching required mods |
| Test-map mod | `PZ_TSB_AstroluxTestMap` is for the single-player demo, not normal server setup |

The mod ID is the name used to **enable** the mod. It is not a numeric Steam Workshop item ID.

## Prepare the server

1. Stop the server and close test clients.
2. Back up the complete server world, its database and server settings. Keep a copy of the current mod package too.
3. Use one matching Astrolux package on the server and every client. Do not mix the older GitHub `main` files with the 0.9 beta package.
4. Keep your existing server name and world. Use a separate test-server profile when testing a fresh world.

## Install a supplied beta package

1. Copy the complete `PZ_TSB_AstroluxStructure` folder from the package's `mods` folder into the **server account's** `Zomboid/mods` folder. A host using a custom profile/cache directory may put this elsewhere; use that server's active profile.
2. Keep its `42`, `common` and metadata files together. Do not copy only the Lua files.
3. Enable `PZ_TSB_AstroluxStructure` in the server's Mods settings. Enabling it in your own main-menu Mods screen does not configure a dedicated server.
4. Give each test client the same package and required vehicle mods. A local package is not automatically distributed as a Workshop download.
5. Start the server, let it finish loading, and reconnect clients after their restart.

## If using a published Workshop package

Use the author's actual Workshop listing. Add that listing to the server's **Steam Workshop** settings and enable `PZ_TSB_AstroluxStructure` in **Mods**. On hosts with separate fields, the numeric listing ID belongs in `WorkshopItems`; the mod ID belongs in `Mods`. Preserve other installed entries.

This guide does not supply an unverified Workshop number or announce that a release is available. Use the supplied-package route until you have the published listing. Avoid duplicate local and Workshop copies of the same mod.

## Give staff the right access

Use your server's normal account-management tools to grant the trusted setup account the **admin** access level. Astrolux checks this level in multiplayer. Moderator access or client debug mode alone is not enough. Ordinary players should not see the Delivery Zone tab or admin settings.

## Keep the demo separate

The single-player challenge and saved-world ZIP are not multiplayer installers. Do not import the demo save over your live server world. Place the showroom in your own server using the [setup guide](Admin-Showroom).

The retired dealership's saved orders and balances are not migrated by this package.
