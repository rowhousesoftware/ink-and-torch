# Ink & Torch

Battle maps for tabletop games, with a room key and a VTT file.

It's a hosted MCP server, so there's nothing to install. This repo is just the listing. The server code isn't here.

## Add it

Connector URL: `https://maps.rowhousesoftware.com/mcp`

In Claude: open Settings, then Connectors, then Add custom connector. Paste the URL.

In Claude Code:

```
claude mcp add -t http ink-and-torch https://maps.rowhousesoftware.com/mcp
```

## Tools

- `make_map`: Draws a battle map on a square grid and gives you the picture and a link.
- `room_key`: Gives a short note for each room, for the game master to read.
- `vtt_file`: Gives a VTT file with the walls and doors set, for Foundry or Roll20.
- `list_map_types`: Lists the map types and styles, and which are free.
- `pro_status`: Says what Pro adds and checks a Pro code.

## Free and paid

Free: dungeon, cave, tavern or forest maps. You get the first three rooms of each key. Pro is $9 one time. It adds more map types, bigger maps, more floors, the whole room key and print PDFs.

## Sign in

None. It's open. No key and no sign in.

## Help

- Site: https://maps.rowhousesoftware.com
- Email: support@rowhousesoftware.com

Made by [Rowhouse Software](https://rowhousesoftware.com).
