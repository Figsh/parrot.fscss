# parrot.fscss

> A line-art parrot drawn with FSCSS. One `div`, `uri()` masks and a mouth you can control from 0 to 100.

[![FSCSS](https://img.shields.io/badge/FSCSS-%E2%89%A51.2.7-333333?style=for-the-badge)](https://fscss.devtem.org)
[![License](https://img.shields.io/badge/license-MIT-50CDAA?style=for-the-badge)](LICENSE)

## Features

- Empty `div` in the HTML, no inline SVG
- Mouth set by parameter, class or CSS variable
- Talking animation with a reduced-motion fallback
- Size and color through CSS variables

## Quick example (browser runtime)

```html
<script src="https://cdn.jsdelivr.net/npm/fscss@1.2.7/runtime.min.js" defer></script>
<style>
@import((*) from parrot)

@parrot-pack()
@parrot(.bird, 50)
</style>

<div class="bird"></div>
```

Direct CDN import:

```css
@import((*) from "https://cdn.jsdelivr.net/gh/Figsh/parrot.fscss@main/parrot.fscss")
```

## CLI build

Compile once and ship plain CSS, with no runtime on the page.

```bash
npm install -g fscss
fscss style.fscss style.css
```

`style.fscss`

```css
@import((*) from parrot)

@parrot-pack()

:root {
  @parrot-size(180px)
  @parrot-color(#141414)
}

@parrot(.bird)
@parrot-steps(.bird)

@parrot(.talker)
@parrot-talk(.talker)
```

`index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>parrot.fscss</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="bird mouth-3"></div>
  <div class="talker"></div>
</body>
</html>
```

## API

| Macro | Parameters (defaults) | Role |
|-------|-----------------------|------|
| `@parrot-pack()` | | Default tokens |
| `@parrot-size(size)` | `220px` | Width, use inside a selector |
| `@parrot-color(color)` | `#1a1a1a` | Line color, use inside a selector |
| `@parrot(st, open)` | `.parrot`, `0` | Parrot with mouth at `open` |
| `@parrot-closed(st)` | `.parrot` | Mouth at 0 |
| `@parrot-half(st)` | `.parrot` | Mouth at 50 |
| `@parrot-open(st)` | `.parrot` | Mouth at 100 |
| `@parrot-steps(st, idx, step)` | `.parrot`, `5`, `25` | Classes `.mouth-1` to `.mouth-{idx}` |
| `@parrot-talk(st, speed)` | `.parrot`, `0.45s` | Looping beak animation |

`@parrot-steps` and `@parrot-talk` add to a parrot, so call `@parrot` on the same selector too.

## Mouth steps

`idx` is the number of classes and `step` is the mouth value between them. For steps of 10:

```css
@parrot(.bird)
@parrot-steps(.bird, 11, 10)
```

This uses `count(@use())`, supported since FSCSS 1.2.3.

## Live control

```js
document.querySelector('.bird').style.setProperty('--parrot-mouth', 70);
```

## License

MIT · Built with [FSCSS](https://fscss.devtem.org)
