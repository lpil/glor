# Glór

[![Package Version](https://img.shields.io/hexpm/v/glor)](https://hex.pm/packages/glor)
[![Hex Docs](https://img.shields.io/badge/hex-docs-ffaff3)](https://hexdocs.pm/glor/)

A library for playing audio files in the browser!

```sh
gleam add glor@1
```
```gleam
import glor

pub fn main() -> Nil {
  let player = glor.new("https://my-website.com/my-sound-effect.mp3")
  glor.play(player)
}
```

Further documentation can be found at <https://hexdocs.pm/glor>.

## What does the name mean?

Glór is a Gaeilge word meaning voice or sound. It's pronounced
[like this](https://www.focloir.ie/media/ei/sounds_ogg/glo_xr_m.ogg).
