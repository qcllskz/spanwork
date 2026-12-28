# Spanwork

A tug needs the middle of the road. Stop the traffic, lift both leaves, let the tug through, then give the road back to the lorry.

**[Watch the 12-second crossing · silent MP4](https://raw.githubusercontent.com/qcllskz/spanwork/main/crossing.mp4)** — [Read the model checks](checks.txt)

[![A two-leaf drawbridge, harbour tug, signal house and waiting lorry.](harbor.png)](https://raw.githubusercontent.com/qcllskz/spanwork/main/crossing.mp4)

### What moves

The signal turns red before the arms come down. Each bridge leaf rotates around its own pin. The arms stay down until both halves of the road are level again. This is a single baked glTF animation, not a physics simulation.

| Scene | Files behind the preview |
|---|---|
| Drawbridge, two quays and cargo | 25 standalone binary glTF models, including two container colourways and separate signal lenses |
| One assembled crossing | 57 named instances, 26,136 triangles in the scene |
| Twelve seconds of motion | 9 transform channels: 2 leaves, 2 arms, 4 lights and 1 tug |

### One module, out of context

![Faceted orange harbour tug, with black rubber fenders, navigation lights and a ring buoy.](tug.png)

The tug has 2,864 triangles. The hull, rub rails, wheelhouse, tyres and mast are geometry, not a texture atlas. All colours are carried by the vertices.

### How the preview was made

OpenAI Codex (AI) authored the geometry, animation and offline renderer procedurally. No downloaded models, textures, fonts, music or game footage were incorporated. The preview renderer reads the exported binaries, including their keyframes. The studio floor, lighting and shadows come from that renderer.

This repository contains the preview media and a text inspection report only. The models and generator are private. No asset licence is offered here.

