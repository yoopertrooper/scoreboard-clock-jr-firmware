# scoreboard-clock-jr firmware

Public, binaries-only. Holds the **signed** compiled firmware for the Scoreboard Clock Jr
(`manifest.json` + `firmware-v<N>.bin`). The device checks `manifest.json` over HTTPS and
installs a newer version only if its RSA signature verifies against the key baked into the
running firmware. Source code is private.
