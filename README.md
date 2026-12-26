# Rustfang Showroom

Open **index.html** in a modern WebGL 2 browser. All 23 machines and 23 alternate chassis
(46 appearances), their portraits and both forms are included.
The showroom works offline. It has no account, campaign data, radio downloads or server dependencies.

## Drivers on foot

[Open Vivi’s Reef Ripper alternate](https://docdamage.github.io/Rustfang-Showroom/#sawtooth/driver?alt=1).
Switch between **Driver** and **Machine**. Choose an original or ALT portrait and use **T** in Driver view
to cycle three signature kits and three shared kits. The first move previews the selected driver's signature strike.

![Vivi and the driver rack](screenshots/driver-showroom.jpg)

## Screenshots

![Ash Marauder robot preview](screenshots/showroom-robot.jpg)

![Ash Marauder transforming to vehicle](screenshots/showroom-vehicle.jpg)

## Controls

- Select an original or ALT portrait, or press the left and right arrows to change appearance.
- All alternates are available to preview without a game profile or unlock.
- Choose Factory paint or preview any of the six prize paints. The share link includes the selected finish.
- In Machine view, press T to transform. Select a move to demonstrate it. Play all runs the filtered list for the current form.
- Drag to orbit. Use the wheel or the + and − controls to zoom. R toggles spin.
- Pause with Space and replay with Enter while the canvas has focus. Cycle speed for slow motion.
- H hides the controls for capture. H or Escape restores them.
- Share a fighter or move using the address in the browser while that preview is active.

The showroom uses the playable versions of each character. Some attacks start with a charged meter,
a practice opponent or a prepared airborne state. Arena interactions and campaign encounters stay in the game.

## Host on GitHub Pages

Put the **contents** of this folder in the root of a repository, with index.html at the top level.
In Settings → Pages, select Deploy from a branch, your branch and /(root), then save.
No build command or external asset host is needed. Keep both license files with the app.

## Acknowledgements

Rustfang is distributed under [MIT](LICENSE). The bundled Three.js r170 renderer and geometry utilities
are covered by [their MIT license](THREE-LICENSE.txt).
