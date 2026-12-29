# Animal Tags (mod id `eartags`)

A Vintage Story 1.22 source mod: the game compiles `src/*.cs` itself at startup. `README.md` is for
players, so keep it short and non-technical. Technical detail goes in `docs/DEVELOPMENT.md`; read the
relevant section there before changing rendering, shapes, placement, patches or recipes.

Easy to break:

- No generic collections (`List<>`, `Dictionary<,>`) and no Harmony. The game's compiler doesn't
  reference them, and its log claims success even when the compile failed.
- Never rename item codes, the `eartags` id or the attribute keys. They are stored in people's saves.
- The behaviour must stay at index 0 in the entity patches, or metal tags stop protecting.
- A new tag material or species needs its texture codes in `patches/*-eartag-textures.json`.
- The leather, metal and shiny versions of a shape must keep identical geometry.
- No `//` comments in recipe JSON.
- A setting's default lives in `settings.json`, `configlib-patches.json` and `EarTagsConfig`.
