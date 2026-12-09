# Porting an SDL2 game to a wasmcart cart: notes for agents

For an agent turning a C/C++ SDL2 game into a wasmcart cart (`.wasc`) with
this toolkit. Copy this file into the port's own repo: it is the part that
travels. Adapted from wasmcart's language-neutral guide,
[docs/AGENTS-cart.md](https://github.com/wasmcart/wasmcart/blob/main/docs/AGENTS-cart.md).
The long form of every step below is [PORTING_GUIDE.md](PORTING_GUIDE.md).

## The loop

`WC` is a checkout of [wasmcart](https://github.com/wasmcart/wasmcart) (its
`include/` has `wasmcart.h`); `SDLWC` is a checkout of this repo.

```bash
# 0. once: build libSDL2_wc.a (and libSDL2_ttf_wc.a) into sdl2_wc/lib
EMSDK=/path/to/emsdk $SDLWC/sdl2_wc/build_sdl2_wc.sh

# 1. compile with the real SDL2 headers (compile and link are separate steps)
emcc -O2 -sUSE_SDL=2 -I$SDLWC -I$WC/include -c game_cart.c -o game_cart.o
emcc -O2 -sUSE_SDL=2 -I$SDLWC -I$WC/include -c $SDLWC/sdl2_wc/sdl2_gl_blit.c -o blit.o

# 2. link against libSDL2_wc.a, not Emscripten's SDL2
emcc -O2 -sSTANDALONE_WASM=1 -sALLOW_MEMORY_GROWTH=1 --no-entry \
    game_cart.o blit.o stub.o -L $SDLWC/sdl2_wc/lib -lSDL2_wc -sUSE_SDL=0 -o cart.wasm

# 3. pack, with the game's data, its art and the words a launcher shows
npx wasmcart-pack --wasm cart.wasm --assets assets/ --art art/ -o game.wasc \
  --title "Game Name" --description "One or two sentences on what the game is." \
  --author "Original Author; wasmcart port by You" \
  --controls dpad,a,b,start --width 640 --height 480

# 4. check what the cart still lacks (exit 0; --strict exits 1 for CI)
npx wasmcart check game.wasc

# 5. play it, and look at frames
npx wasmcart game.wasc                              # window, audio, gamepad
npx wasmcart game.wasc --frames 120 --shot out.png  # headless: 120 frames, then a PNG
```

`stub.o` is the four-line `gl4es_stub.c` a 2D-only cart needs (README, "Quick
check"). `-sUSE_SDL=0` at compile time swaps in fake headers: link only.
The pack checklist and `wasmcart check` need wasmcart 0.47.0 or later.

## Porting steps, short

1. Build the game natively first and play it: know what correct looks like.
2. Write `game_cart.c`: `wc_get_info`, `wc_init` (the game's setup up to its
   main loop), `wc_render` (one iteration of that loop). See PORTING_GUIDE.md,
   "Replace the Main Loop" and "Main Loop Inversion".
3. In `wc_init`, hand the backend the cart's buffers: `SDL_WASMCART_SetPads`,
   and `SetKeys` / `SetPointers` / `SetWheel` with `WC_FLAG_KEYBOARD` /
   `WC_FLAG_POINTER` when the game reads them (README, "Input and rumble").
4. Data files: keep them as files under `assets/` and read them through
   `wc_asset_size` / `wc_load_asset` (PORTING_GUIDE.md, "Asset API"). Do not
   embed megabytes as C arrays.
5. Saves and config: `include/wc_sdl_savefs.h` keeps the game's
   `fopen`/`fwrite` calls over the cart's save region. Never write real files.
6. Aim for zero modified upstream files: shims and the cart file sit beside
   the source (porting_game_notes.md).
7. Keep the upstream licence and credits with the port, and check the licence
   of the game's DATA before packing it: code and data often differ.

## A port is not done until

- [ ] it carries its art: `icon`, `cover`, 3 to 6 labelled `screenshots`
      (and ideally `background`, `logo`, `title`), packed with `--art art/`
- [ ] the manifest has `title`, `description` and `author` (credit upstream)
- [ ] `npx wasmcart check game.wasc` shows no `[ ]` or `[!]` lines
- [ ] you have LOOKED at frames from the packed `.wasc`, past the menu, in play
- [ ] every screen plays on a gamepad alone: menus, name entry, quit prompts.
      A keyboard-only screen in the original needs a pad mapping in the port
- [ ] `--controls` names the buttons the port reads, so on-screen pads match
- [ ] audio plays at the right pitch and speed (`--wav out.wav` dumps it)
- [ ] a save made in one run loads in the next

## Art

Launchers, play.wasmcart.org, ES-DE and RetroArch show the pictures a cart
carries. A cart without them is a blank tile. Full guide:
[docs/art.md](https://github.com/wasmcart/wasmcart/blob/main/docs/art.md).

| file in `art/` | shape | size |
|---|---|---|
| `icon.png` | square, no text, subject in the centre | 512 x 512 (min 256) |
| `cover.png` / `.jpg` | portrait 2:3, the game's name on it, large | 600 x 900 or more |
| `screenshot-1.png` ... | real play, the cart's resolution | 3 to 6 of them |
| `background.jpg` | 16:9 key art, no text | 1920 x 1080 |
| `logo.png` | the name, transparent, wider than tall | 1280 wide |
| `title.png` | the title screen as the game shows it | the cart's resolution |

- Screenshots and the title come from the running cart, never from the
  upstream project's site (a different build, a different resolution):
  `npx wasmcart game.wasc --frames 600 --shot art/screenshot-1.png`, or play
  with `--term --shot art/screenshot-2.png` and quit with `q` to keep that frame.
- Label them in `art/art.json`:
  `{"screenshots":[{"path":"screenshot-1.png","label":"The first boss"}]}`
  (with an art.json, name every file there: it replaces the by-name lookup).
- Icon, cover, background and logo: compose them from the game's own sprites,
  tiles and title art, under the same licence as the data you pack. Do not
  take box art or logos from elsewhere.
- Never commit placeholder images into `art/`: whatever is there ships.

## References

- [PORTING_GUIDE.md](PORTING_GUIDE.md): the full guide, with Common Problems
- [porting_game_notes.md](porting_game_notes.md): lessons from earlier ports
- [wasmcart SPEC.md](https://github.com/wasmcart/wasmcart/blob/main/SPEC.md): the cart ABI and manifest
- [wasmcart README, wasmcart-pack](https://github.com/wasmcart/wasmcart/blob/main/README.md#wasmcart-pack): every pack flag
