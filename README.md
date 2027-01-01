# NOTORYX Connect NJ downloads

Android test builds of NOTORYX Connect NJ, the New Jersey edition of NOTORYX Connect for radios running Meshtastic® firmware. Pick your part of the state and the app sets up the radio, channel and MQTT.

Get the latest `.apk` from [Releases](https://github.com/notoryxappdev/NJ-Meshtastic-Special-Releases/releases). For the MeshCore version, see [NOTORYX Core NJ](https://github.com/notoryxappdev/NJ-Core-Special-Releases). Both are also at [meshmayhem.org/jersey](https://meshmayhem.org/Jersey).

These are test builds. They have not been tried with a real radio yet, so don't count on them in an emergency.

Found a problem? [Open an issue](https://github.com/notoryxappdev/NJ-Meshtastic-Special-Releases/issues/new).

<!-- disclaimer:start -->
## Disclaimer

### Radio use and FCC rules

NOTORYX Connect NJ is software that controls a radio. It doesn't certify a transmitter, grant a license or decide whether a setting is legal. You are responsible for what your radio transmits. Before you transmit, check your exact radio, antenna, firmware, settings and region against the manufacturer's instructions and the rules that apply to you. The New Jersey area presets come from local mesh groups' published settings. They can go out of date, and choosing one is not proof of compliance.

- **United States, license-free use (FCC Part 15):** check the equipment authorization for your device and follow its conditions on antenna, power, installation and RF exposure. Being inside 902–928 MHz doesn't make every radio, antenna, power level, bandwidth or operating mode legal. Part 15 devices must not cause harmful interference and must accept any they receive. If the FCC tells you to stop because of harmful interference, stop until it is fixed.
- **Amateur radio (FCC Part 97):** if you operate under amateur rules instead, you need the right license and must follow the rules on bands, station identification and permitted traffic. Messages encoded to obscure their meaning are restricted, so don't assume that mesh encryption is allowed on amateur bands. SARNEG code words hide meaning too, so don't use them on amateur bands.
- **Outside the United States:** follow your own regulator. Frequencies, power, antenna limits, permitted modes and duty-cycle limits differ, so don't copy settings from another country without checking.

Official references: [FCC equipment authorization search](https://apps.fcc.gov/oetcf/eas/reports/GenericSearch.cfm), [47 CFR § 15.5 (Part 15 conditions)](https://www.ecfr.gov/current/title-47/section-15.5), [§ 15.203 (antennas)](https://www.ecfr.gov/current/title-47/section-15.203), [§ 15.247 (spread-spectrum and digitally modulated devices)](https://www.ecfr.gov/current/title-47/section-15.247) and [§ 97.113 (prohibited amateur transmissions)](https://www.ecfr.gov/current/title-47/section-97.113). This is general information, not legal advice or a ruling on your equipment.

### Privacy and limits

- **Off-grid doesn't mean anonymous.** Public channels, node names, adverts and shared positions can be seen by anyone in range, and online too if a node that hears them passes them on. Before you share an export, log or screenshot, take out private messages, node IDs, addresses, locations and keys.
- **What stays and what leaves.** There is no account, no ads and no usage analytics. Chats, nodes and settings are kept in the app's private storage. Map images and terrain lookups contact outside services, which see your IP address. Location sharing, community moderation and coverage sharing are off until you turn them on.
- **MQTT is on by default for Central and South Jersey.** It can put your node, position and channel messages on public maps. Turn it off before you tap Apply if you don't want that. The groups' channel keys are published, so those channels aren't private.
- **Testing is limited.** These are test builds and haven't been tried with a real radio yet.
- **Not for emergencies or life safety.** SOS, check-ins and alerts only reach people on the mesh who are in range. They don't contact 911 or any emergency service, and delivery is never guaranteed. Carry another way to call for help, such as a phone, a satellite messenger or a locator beacon.
<!-- disclaimer:end -->

## License and source code

NOTORYX Connect NJ is free software under GPL-3.0. See [LICENSE](LICENSE) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). To get the source code for any build, [open an issue](https://github.com/notoryxappdev/NJ-Meshtastic-Special-Releases/issues/new) here.

Meshtastic® is a registered trademark of Meshtastic LLC. This app is not affiliated with or endorsed by the Meshtastic project.
