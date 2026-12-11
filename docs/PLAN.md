# Plan and design log - Retro Engine v4 core

Dated entries; the newest decisions are at the end of each section.

## The request (2026-10-17)

Chimera issue 295 asked for three cores: the Retro Engine v3, v4 and v5
decompilations. The owner asked for each to be analysed and built if it is
technically and legally sound, and for the work to stay local: nothing
pushed, no comment on the issue. One core per engine (the owner's choice).
This one plays the 2013 remasters of Sonic 1 and Sonic 2; the owner supplied
their Android APKs for testing. The Sonic CD core (chimera-core-rsdkv3) was
built first, and this one follows its design; its docs/PLAN.md has the parts
that are the same.

## Feasibility

- **Licence.** The decompilation's licence is the v3 one, word for word
  (LICENSE-RSDK.txt): copying, changing and distributing for public or
  private use, with the downloadable content off by default in any build
  given out, no use for profit, credit, no game assets, the licence with
  modified source. The core defines `RSDK_AUTOBUILD`, declares
  `commercialUse: no`, credits the authors and carries the licence. Mesa is
  MIT, stb_image MIT or public domain.
- **One thread on one clock.** As v3: the engine's main loop is one frame a
  pass (RunFrame, patch 0001). The networking code (Sonic 2's online
  two-player mode, the only other thread) is not built.
- **The picture.** The stages are drawn in software; the remasters' menus,
  3D title, pause menu and touch controls (the native objects) only through
  the engine's OpenGL 1.x renderer, and upstream's build notes say the menus
  are unplayable without it. So the core carries an OpenGL: Mesa 24.0.9's
  softpipe behind OSMesa, built for the guest and for the host from one
  pinned tarball (setup-mesa.sh, the touchHLE core's), plain C with no JIT,
  so every machine draws the same picture.
- **What a runner can test.** A test game written from scratch
  (waterbox/tests/make-test-game.py), in the v4 pack format with its files
  stored unencrypted, which the format allows; it is played with Skip Start
  Menu, having no menus. Its frames go through the OpenGL path too (the
  software screen drawn as a texture).

## How the core is built (2026-10-17)

As the v3 core (real SDL 2 in its minimal configuration; the files from
memory; the math functions, rand and the clocks answered by the core), and:

- **OpenGL** (seams.c). SDL's window is made without OpenGL (the dummy
  driver has none); SDL_GL_CreateContext makes an OSMesa context on a buffer
  in guest memory, sized as the window; SDL_GL_SwapWindow finishes the frame
  and the driver reads the picture from the buffer. GLEW is replaced by a
  header (compat/GL/glew.h): every GL function is linked in.
- **Math.** Mesa calls more of them than the engine; the wraps cover sin,
  cos, tan, the arc functions, exp, log, pow, exp2, log2, log10 and their
  float forms, for every object of the link, Mesa's included. The native
  reference links Mesa statically for the same reason.
- **Debug info** is stripped from the guest at link (Mesa's build keeps it):
  the guest is 22 MB, the package 5.9 MB.
- **The data files** are firmware by game: Sonic1.rsdk and Sonic2.rsdk, the
  game setting choosing (the System in Chimera).

## Measured (2026-10-17)

- Sonic 1 and Sonic 2, Android data: the SEGA and Christian Whitehead
  screens, the 3D title with its spinning box, the start menu (Start Game,
  save select, player select), the games' own SEGA screen and title, and the
  first zone, played with the pad. Pictured frame by frame.
- Each game, 4100 frames from power-on into the first zone: native =
  sandbox (picture, sound, frame lengths, lag, memory); rerecord (a save and
  a load before every frame) = straight; a session (a state saved at frame
  3690, loaded into a new process) = straight. State: 29 MB, most of it the
  OpenGL's textures.
- Speed: 1400 frames of the 3D title in 13 s in the sandbox (about 107
  frames a second); 4100 frames with a save and a load before each, 80 s.
- The test game: the core's tests (equivalence, rerecord, session, turbo,
  input, saves, pokes, the seed, the screen width, the render scale, the
  game choice, five refusals, the clock, the firmware names: 20, and 6 more
  on the two games) pass; the frontend tests 9; contract tests 20. (The
  first commit's message said 22 core tests; there are 20.)
- Each new test was broken on purpose and seen to fail: turbo (the OpenGL
  picture converted whatever the turbo), the seed, the render scale, the
  game choice and the firmware names. The tests shared with the v3 core
  were broken in that core.

## Windows (2026-10-17)

The package played in Chimera on Windows (the 2026-10-16 nightly, headless,
with a configuration of its own), the test game's 100 frames, through the frontend
test's witness: the memory domains after the last frame are the Linux
reference's, byte for byte. The witness now runs to a frame count rather
than a number of frames: on Windows a project opens two frames in, and a
project run pauses at the end of its movie.

## Sound effects (2026-10-17, chimera#302)

Sonic 1 and 2 played their music but no sound effects. The effects are
converted to the sound device's format with SDL, and SDL had no sample
converters: it chooses them when its audio starts, which never happens here
(the device is the core's), and on x86-64 it compiles only SSE2 ones, picked
by asking the CPU, which this build never does (SDL_CPUINFO_DISABLED). The
music needs no conversion, so it played.

Now SDL_audiotypecvt.c is compiled without `__SSE2__`, so SDL compiles its C
converters, the same on every computer, and the sound seam has SDL choose
them when the device opens. Measured on the test script's route, Sonic 1:
frames 2400 to 2700 (effects, no music) held no sound before and 144,872
samples now; the extra sound comes right after each menu press and jump. New
check `sound effects` for both games; test script all passed, frontend
tests 9/0.

## Developer menu and save data (2026-10-17, chimera#302, user-decided)

The same as the Sonic CD core's (chimera-core-rsdkv3, the same day): a
Developer Menu setting (DevMenu in the engine's settings file) with a Dev
Menu control, live only with the setting on, that the driver tells the
engine as an Escape key event; and SData.bin and SGame.bin as the Export
Save Data group, with a Save data slot that puts them back before the seal
and refuses a name the game does not keep.

Tests, on Sonic 1: `save data` (choosing the first save slot instead of No
Save Mode writes SData.bin, 32,768 bytes; given back, the save select
differs from a fresh game's; a wrong name is refused; native = sandbox) and
`developer menu` (the picture changes with the setting on, not with it off;
native = sandbox). Each failed with its part taken out. Frontend tests 9/0
(15 bindings).

## The picture handed out is in no state (2026-12-11, Chimera's turbo states check)

Chimera's Turbo seek runs frames without drawing them
(`SetRenderingEnabled(0)`) and stores states on the way. The picture handed
out (`video` in the driver's `g`) and the drawing switch (`render`) were in
memory a state holds, so a state stored on such a frame held the switch
turned off and the last picture drawn before the seek, while one stored on
the same frame played normally held the switch on and that frame's picture.
The machine was the same, but the states were not the same bytes, and
TAStudio's state history check reported them as bad. Every frame drawn
writes the whole picture again from OSMesa's buffer and nothing reads it
back, so both are now out of `g` and `ECL_INVISIBLE` (`g_video`,
`g_render`). OSMesa's buffer, which the engine draws into on every frame,
drawn or not, stays in the state. The picture's size stays in the state and
is set on every frame, as before. A state at frame 90 of the test movie,
every frame drawn, went from 9,567,168 to 9,173,952 bytes.

The owner decided that every core's test script runs Chimera's check for
this (user-decided, 2026-12-10): `engine:turbo-states` in
`tests/run-frontend.sh` plays the test movie's project and compares the
states at frames 30, 60 and 90 stored drawn and not drawn (`chimera-run
--check-turbo-states`, 11 seconds: Mesa's softpipe draws every frame of its
four runs). Before the change it named `g + 0x250` (the switch) and `g +
0x18dd80` (the picture); with `g_video` put back into the state, broken on
purpose, it failed and named `g_video`.

## Not done

- Other releases of the data (Sonic Origins, iOS, the Android Forever
  versions): not tried.
- Mods: the mod loader is off. Sonic 2's online two-player mode: not built.
- Lag: a frame counts as reading the controls unless it is a stage's load
  frame; the menus read the pad every frame.
