# NSB-RTP 1.0.5

Paper 26.3 / Folia 26.3 target. Java 25 required.

Features in this source:
- Inventory-based RTP menu and queue UI (Dialog API conversion is the next implementation step).
- Bounded parallel asynchronous target chunk load/generation (configurable 1-8).
- Safe landing checks executed using the destination region scheduler.
- Candidate locations outside the configured world border are rejected.
- Queue GUI displays the configured players-per-group value instead of a fixed `/2`.
- Configurable 5-second default per-player cooldown.
- Nether candidate search skips bedrock roof blocks and only accepts clear standing space below the roof.
- Entity messages and asynchronous teleport use the entity scheduler / teleportAsync APIs.

Build from this directory with `mvn clean package`.

Important: This is a development build. Test on a staging Paper 26.3 server and a separate Folia 26.3 server before production. The queue/menu and parallel RTP search still need full multiplayer and runtime validation; the build alone does not certify compatibility. Parallel search defaults to 4 candidates to balance latency and chunk-generation load.


## Menu YAML files

The supplied menu templates are included in `src/main/resources/`:
- `nsb-rtp-menu.yml`
- `rtpq-menu.yml`

Note: the current `DialogueMenus.java` still creates its inventories directly in Java. These YAML files are packaged as templates but are not yet loaded by the menu implementation. A YAML menu loader and action/placeholder adapter are required before the layouts and lore in these files become active in-game.
