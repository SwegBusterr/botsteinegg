# DrBotstein Pelican egg

This repository publishes only the credential-free **Java 25 staging egg**. It does
not contain the DrBotstein bot source, a JAR, deployment credentials or server data.

- [Download the egg JSON](https://raw.githubusercontent.com/SwegBusterr/botsteinegg/main/egg-drbotstein.json)
- Pelican **Update URL**: `https://raw.githubusercontent.com/SwegBusterr/botsteinegg/main/egg-drbotstein.json`

## Existing staging egg

1. In Pelican, go to **Admin → Eggs** and edit the existing DrBotstein staging egg.
2. Paste the raw JSON link above into **Update URL** and save.
3. Return to **Eggs**, select that staging egg, and use **Update**. This updates
   the egg settings; it does not download a new bot JAR. Export the current egg
   privately first, and review the affected server’s Startup settings afterward.
4. Keep credentials in protected Pelican server settings. If you use colored
   console output, check that `DRBOTSTEIN_LOG_APPENDER=COLOR` is still selected.

## New staging egg

Under **Admin → Eggs → Import**, paste the link in **URL**, or download the file
and select it under **File**. File imports of this published template retain its
stable UUID. For a staging egg created earlier with a different UUID, use the
Update URL on the existing egg rather than creating a duplicate.

The template starts an existing `DrBotstein.jar`; upload an approved Java 25
Jenkins artifact separately. Use a dedicated Discord test app and test guild.
Twitch, no-mount Hype Train, and per-server dashboard writes are off by default.
Never commit real tokens, keys, passwords, databases, or configured server exports.

[Pelican’s Update URL docs](https://pelican.dev/docs/eggs/creating-a-custom-egg/#update-url)
