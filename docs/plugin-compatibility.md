# Plugin download compatibility

The image runs Minecraft 26.3 and Java 25. Paper supports 26.3, and every Modrinth plugin here has a release for it; 26.4.1 lacked stable Paper builds and several plugins on 30 December 2026. ViaBackwards lets clients on older versions, such as 26.2, join. Modrinth downloads require a release advertising the requested Minecraft version, successful HTTP responses, and the published SHA-512 checksum. There is no automatic fallback to the latest release for another Minecraft version.

FancyNpcs is pinned to Modrinth version CS2OAZwQ (2.13.1). Raise Java and this pin together: releases built for a newer Java than the image can interrupt Paper plugin discovery and cause secondary missing-dependency errors.

EssentialsX is explicitly pinned to B0EYVC8h (2.22.1). Explicit pins are compatibility exceptions and must pass the same server smoke tests. Keep them under review when upgrading Minecraft or Java.

CI queries registered plugin versions over RCON and rejects disable events; download and remapping log lines alone do not establish successful loading. Here-strings avoid early-closing grep pipelines reporting SIGPIPE under pipefail.

Delivery and acceptance: https://linear.app/seventwo/issue/ST-528 and https://github.com/lumo-minecraft/lumo-server/pull/29.

BlueMap 5.x requires vertical bounds inside `render-mask`; top-level `min-y` and `max-y` cause configuration loading to fail. CI requires the BlueMap HTTP endpoint to respond, since an enable log line and plugin registration can survive an asynchronous load failure.

During initial world generation, RCON can return an empty plugin-version reply while the plugin remains active. CI retries empty replies at most five times; nonempty missing-plugin replies and disable events still fail immediately.
