# Patchboard

[Patchboard](https://github.com/sourpatchdad/patchboard) is a start page and control center for a home server.
It finds your Docker apps, shows what needs attention, and puts the fix one click away.

Open the web UI and one sheet asks for a name and your town, with the apps it found already ticked.
Everything else is set up in Patchboard's own Settings. No configuration files are needed.

Sign-in is off by default. Before you expose it beyond your home network, turn on a password
under Settings, Connections, Sign-in and keys.

TrueNAS updates the app. Patchboard sees that TrueNAS manages it and leaves updates to TrueNAS.

<!-- x-readme:warnings:start -->

**!!! WARNING !!!**

This application can be granted additional elevated permissions beyond standard containerization protections, depending on the configuration. Use at your own risk.

The following additional privileges may be enabled from installing this application:

• Docker Socket Access

• Host Networking

<!-- x-readme:warnings:end -->
