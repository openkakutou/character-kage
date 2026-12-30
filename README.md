# Kagé

An original fighter for Ikemen GO and [OpenKakutou](https://github.com/openkakutou): a lynx ninja who is never where he
was. Fast and fragile (900 of life), with shadows that strike with him.

`kage/` is the character: copy that folder into `chars/`. Checked in Ikemen GO v1.0.0. His rules use maps, a
`TargetAdd`, a `RemapSprite` and functions such as `Lerp`, which MUGEN does not have: he is not made for it. The files spell his name `Kage`.

Kagé is made with the assistance of AI: the 3D model comes from an image-to-3D service (Meshy), the poses, the moves and
the rules were written with an AI assistant (Claude) and are reviewed by a person.

Every move is in [`doc/animations`](doc/animations/README.md), every picture with its number in [`doc/sheets`](doc/sheets).

<img src="doc/animations/0-stance.gif" width="24%" title="stance">
<img src="doc/animations/20-walk.gif" width="24%" title="walk">
<img src="doc/animations/100-run.gif" width="24%" title="run">
<img src="doc/animations/191-intro.gif" width="24%" title="intro">
<img src="doc/animations/200-jab.gif" width="24%" title="claw">
<img src="doc/animations/210-cross.gif" width="24%" title="long claw">
<img src="doc/animations/220-strong-punch.gif" width="24%" title="both claws">
<img src="doc/animations/420-uppercut.gif" width="24%" title="rising claws">
<img src="doc/animations/230-low-kick.gif" width="24%" title="low kick">
<img src="doc/animations/240-middle-kick.gif" width="24%" title="front kick">
<img src="doc/animations/250-high-kick.gif" width="24%" title="high kick">
<img src="doc/animations/450-sweep.gif" width="24%" title="sweep">
<img src="doc/animations/1000-seal.gif" width="24%" title="sign of the teleport">
<img src="doc/animations/1200-rake.gif" width="24%" title="flurry">
<img src="doc/animations/1310-pounce.gif" width="24%" title="pounce">
<img src="doc/animations/1320-rake.gif" width="24%" title="on the enemy">
<img src="doc/animations/1100-wall.gif" width="24%" title="on the wall">
<img src="doc/animations/1120-dive.gif" width="24%" title="diving claws">
<img src="doc/animations/810-throw.gif" width="24%" title="throw">
<img src="doc/animations/3030-strong-punch.gif" width="24%" title="last blow of the super">

`kage/kage-3d.def` is Kagé in 3D, for OpenKakutou only: the same moves, times, hit boxes and two colours, with the model
in place of the pictures of the body. The effects and the portraits stay pictures, and the shadow that takes the blow of the decoy stands as in the stance. Thrown by another character that shows it
with its own numbers (5000 to 5072), the 3D version shows its 2D pictures.

## Special moves

Six buttons, as in Street Fighter: x, y, z are the punches and a, b, c the kicks, each from the fast and weak to the slow
and strong. Facing right:

| Move | Command |
|---|---|
| Throw | forward or back + y or z, close to the enemy: over his head and away, that way |
| Teleport | down, down-back, back + a kick: light, behind the enemy; medium, far from it; strong, above it. Once the sign begins, only a throw takes him |
| Shadows | down, down-back, back + a punch: one, two or three shadows for six seconds. When he strikes standing, each strikes in its turn, if his blow lasts long enough: all three follow a medium or a strong one, the first alone a light claw. Together they land one blow, and two more for each shadow. They go when he is hit |
| Flurry | down, down-forward, forward + a punch: four claws, then both, which throw the enemy up |
| Pounce | down, down-forward, forward + a kick: a leap, the stronger the farther; it lands on the enemy and claws it |
| Diving claws | the same in the air: down and forward onto the enemy, then off it |
| Wall jump | in the air, against the edge of the screen, away from it: twice before he lands |
| Decoy | forward, down-forward, down, down-back, back + a punch, with a tenth of a level of power: the next blow hits a shadow, and he strikes from behind |
| Taunt | start: a little power |
| Super | twice down, down-forward, forward + a punch, with a full level of power: he runs through the enemy, his shadows strike it, and he comes back for the last blow |

The normal moves, with the tick the blow lands on (60 a second) and the damage:

| | Light | Medium | Strong |
|---|---|---|---|
| Standing punch | claw: 3, 22 | long claw: 5, 54 | both claws: 12, 90 |
| Standing kick | low kick: 3, 27 | front kick: 6, 56 | high kick: 8, 88 |
| Crouching punch | claw: 3, 20 | long claw: 5, 50 | rising claws: 7, 80 |
| Crouching kick | kick: 3, 22 | long low kick: 5, 48 | sweep: 9, 74 |
| Air punch | claw, 24 | long claw, 56 | both claws, 84 |
| Air kick | knee, 26 | straight kick, 58 | round kick, 84 |

## Change it

| File | What it holds |
|---|---|
| `kage/kage.def`, `.cns`, `.cmd` | identity, rules of the moves, commands |
| `kage/kage-3d.def` | the 3D version: the files of the 2D one, with `kage-3d.air` and `kage.glb` |
| `source/moves.json` | the poses of each move |
| `source/actions.json` | the pictures of each action, their times and their hit boxes |
| `source/effects.json` | the effects: which one of the Effekseer packs, its number here, its size and its ticks |
| `source/numbers.json` | the number of each picture on the review sheets, which never changes |
| `doc/` | the numbered sheets and the animated pictures, made again with every version |
| `kage/kage.sff`, `.air`, `.snd`, `kage-3d.air`, `kage.glb` | made from `source/` by `character-maker`, a tool of the project that is not public yet, never by hand (last made with v0.9.0) |

The `.sff`, the `.air` and the `.snd` are kept here so that every version can be played: the detailed 3D model
the pictures are drawn from is not in the repository, `kage.glb` is the light one of the 3D version.

## Versions

A version is a tag and a section of `CHANGELOG.md`: patch for a picture or a rule corrected, minor for a new move, major
when matches recorded with the character no longer play the same on purpose.

## Licence

Kagé is given under [Creative Commons Attribution 4.0](LICENSE) (CC BY 4.0): play it, share it, change it, even in
something sold, as long as you credit it, for example "Kagé, by OpenKakutou (https://github.com/openkakutou/character-kage)",
and say what you changed.

The 3D model was made by the project's owner with a paid Meshy account, whose terms (section 3.2) give the output to its
owner.

Two things in it come from others, who gave them away under CC0:

- the movements start from clips by Quaternius;
- the effects are made with [Effekseer](https://effekseer.github.io/), from packs by tktk and the Effekseer project.
  `source/effects.json` names the effect behind each number.

Thank you to them.
