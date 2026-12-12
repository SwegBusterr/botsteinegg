# DrBotstein Pelican egg

[Download egg-drbotstein.json](./egg-drbotstein.json) from GitHub while signed in
(use **Download raw file**). This is the Java 25 **staging** template, not the
bot JAR. It starts an existing `DrBotstein.jar` and downloads nothing itself.

## Import or update

1. In Pelican, open **Admin → Eggs → Import → File**, select the downloaded
   JSON, and import it. This repository is private; do not paste a raw
   GitHub URL or GitHub token into Pelican.
2. This template has a stable UUID. Pelican uses matching UUIDs to update
   the same egg on later file imports. An older egg may have a different
   UUID, in which case the first import creates a separate entry. Do not
   delete or replace the old egg or switch a running server just to import
   the new one.
3. Before updating any existing egg, export a private backup and review the
   intended staging server's Startup settings afterward. Credentials and IDs
   belong in protected Pelican variables, never in GitHub. If you use colored
   console output, verify `DRBOTSTEIN_LOG_APPENDER=COLOR` after updating.
4. Upload the reviewed Jenkins `DrBotstein.jar` only to the intended staging
   server. For a new instance, use a dedicated Discord test application and
   test guild. Importing the egg does not update the JAR or restart any bot.

The template leaves Twitch EventSub, no-mount Hype Train, and the two
per-server dashboard write options off by default. Dashboard writes need
the approved HTTPS/OAuth setup. If enabling no-mount Hype Train in
staging later, supply the private encryption key only in Pelican and leave
the grant directory blank. Do not store real secrets or a configured
server export in this repository.

See Pelican's [egg file import guide](https://pelican.dev/docs/panel/first-server/)
and [UUID-based importer](https://github.com/pelican/panel/blob/main/app/Services/Eggs/Sharing/EggImporterService.php).
