# Setup Guide

This guide covers the normal non-Docker setup path and the main configuration points that matter on this fork.

## Prerequisites

- Java 11 or newer
- A Discord bot token
- A Discord application with the bot invited to your server

## Discord Setup

1. Create a bot in the [Discord Developer Portal](https://discord.com/developers/applications).
2. Copy the bot token.
3. Enable the `MESSAGE_CONTENT` intent.

This intent is required for command-based bots like this one.

## Privileged Intent Notes

This fork moved from JDA 4 to JDA 6, so `MESSAGE_CONTENT` is now an important operational requirement for the classic text-command flow.

Keep in mind:

- If the bot joins more than 100 servers, this intent must be enabled in the [Discord Developer Portal](https://discord.com/developers/applications).
- `MESSAGE_CONTENT` is a privileged intent.
- Discord verification requirements become relevant as the bot grows.
- The related portal controls historically only become visible once the application is already in a fairly large number of servers.

For the broader Discord/JDA behavior, see the [JDA gateway intents documentation](https://jda.wiki/using-jda/gateway-intents-and-member-cache-policy/).

## First Configuration

The bot reads from `config.txt` using the values defined in [reference.conf](/git/MusicBot/src/main/resources/reference.conf).

The minimum settings you should care about first are:

```conf
token = "YOUR_BOT_TOKEN"
owner = 123456789012345678
prefix = "@mention"
```

Useful fork-specific options:

```conf
youtubeoauth2 = true
statusmessages = true
dblog.enabled = false
```

You may also need these for YouTube PO token support:

```conf
ytpotoken = "PO_TOKEN_HERE"
ytvisitordata = "VISITOR_DATA_HERE"
```

## Running The Bot

Build:

```bash
mvn clean package
```

Run:

```bash
java -jar target/JMusicBot-*-All.jar
```

This fork includes changes to keep source builds practical on the newer stack as well.

## YouTube Login

If YouTube playback is unreliable, enable:

```conf
youtubeoauth2 = true
```

After startup, the bot prints instructions and sends the owner a DM with the authorization flow.

Important:

- Do not use your main Google account.
- Use a burner or otherwise disposable account.

If you are starting from a clean config, this option should already exist with a default of `false`.

## YouTube PO Tokens And Visitor Data

This fork also supports explicit YouTube PO token and visitor-data configuration.

Config:

```conf
ytpotoken = "PO_TOKEN_HERE"
ytvisitordata = "VISITOR_DATA_HERE"
```

You can generate these values with:

- [iv-org/youtube-trusted-session-generator](https://github.com/iv-org/youtube-trusted-session-generator)

This is useful when normal YouTube playback is not enough and you need a more explicit trusted-session style setup.

On Linux ARM64, if automatic ChromeDriver setup fails, install matching Chromium and ChromeDriver packages from your distribution and set `chromepath` and `chromedriverpath` to the installed executable paths.

## DAVE / Voice Support

The shaded JAR (`JMusicBot-*-All.jar`) bundles the native libraries for Discord voice encryption (DAVE) and Lavaplayer playback on these platforms:

- Linux x86_64 and ARM64 (`aarch64`), both glibc and musl
- Windows x64 (`x86_64`)
- macOS

Use a 64-bit ARM Java runtime on Linux ARM64. For published container images, see the [Docker guide](docker.md#image).

A native ARM64 JVM on Windows is not supported. libdave has a Windows ARM64 build, but Lavaplayer does not ship Windows ARM64 versions of `connector.dll` and `libmpg123-0.dll`. Adding the DAVE DLL alone would not enable playback.

## Status Messages

The bot can maintain a single playback status message in the active text channel.

Config:

```conf
statusmessages = true
```

Disable it with:

```conf
statusmessages = false
```

## Analytics Logging

Playback analytics logging is off by default.

Enable SQLite logging:

```conf
dblog.enabled = true
dblog.jdbc_url = "jdbc:sqlite:musicbot.db"
```

This creates a local SQLite database file and records queue, playback, listener, and command activity.

When analytics are enabled, the `stats` command can show server, personal, track, source, and skip reports:

```text
stats server month
stats me week source:youtube
stats track
stats tracks 60d limit:20 userlist:[alice,bob]
stats listened 1y users:alice
stats reports set #music-stats monthly
stats reports now 2026-04
stats reports now 2025
```

Personal member reports are self-only unless the requester has Manage Server. Scheduled reports are Discord embeds; graphic rewind images are not generated yet.

## Windows Note

If you run the bot directly on Windows rather than in Docker, install Java first and consider a service wrapper such as [NSSM](http://nssm.cc/) if you want it to run in the background.

## Related Fork Context

This fork incorporates or builds on work related to:

- [PR-1670](https://github.com/jagrosh/MusicBot/pull/1670) for YouTube account login support
- [PR-1703](https://github.com/jagrosh/MusicBot/pull/1703) for source builds
- [PR-1772](https://github.com/jagrosh/MusicBot/pull/1772) for YouTube PO token and IP rotation work

If this fork does not fit your setup, another fork you may want to inspect is [SeVile/MusicBot](https://github.com/SeVile/MusicBot).
