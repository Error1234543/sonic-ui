# The Paranormal Files — Part 01

A mobile-friendly 16:9 Three.js cinematic **previsualization** for “Ek Ajeeb Sapna”.

## Run
Open `index.html` from a local static server or deploy this folder as a static site. Three.js is imported from jsDelivr, so the browser needs internet access. Tap **Play Part 01**.

## Current implementation
- Real-time Three.js/WebGL scene, procedural village blockout, houses, trees, crop rows, lighting, fog, dust particles, characters as proxy meshes and camera movement.
- Nine timed story sections, Hindi subtitles, progress seek, play/pause, restart, volume toggle, fullscreen and 16:9 presentation.
- Parts 02 and 03 are clearly marked as upcoming.

## Honest production status
This is **not yet a professional AI 3D animated movie**. Procedural proxy geometry is used for previs. It does not include finished realistic human models, facial rigs, lip sync, motion capture, recorded character performances, cloth/hair simulation or final sound design. Browser speech/sound are not passed off as recorded performances.

## Asset pipeline
Place production assets in:
- `assets/characters/` — consistent rigged GLB/GLTF character models: Gaurav, Rahul, Neha, father and individually designed background children.
- `assets/environments/` — village, playground, Gaurav's bedroom, breakfast room and school GLB/GLTF sets.
- `assets/animation/` — skeletal animation clips (idle, walk, run, sit, talk, gestures, blink).
- `assets/audio/` — separately recorded Hindi dialogue, narration, ambience, cricket, birds, footsteps and music.
- `assets/video/` — optional rendered scene masters / final MP4s.

Recommended production order: lock character reference sheets → model and rig characters → create environment assets → animate and light each shot → record Hindi voices → lip-sync → mix sound → render scene clips → connect rendered clips to the player. Use licensed or original assets and voices.

## Scene plan
01 village aerial; 02 cricket; 03 paranormal discussion; 04 walk home; 05 night thinking; 06 breakfast with father; 07 school walk; 08 telling friends; 09 ominous ending.
