# esp-idf-lib/framebuffer

[![Build examples](https://github.com/esp-idf-lib/framebuffer/actions/workflows/build.yml/badge.svg)](https://github.com/esp-idf-lib/framebuffer/actions/workflows/build.yml)
[![Build docs](https://github.com/esp-idf-lib/framebuffer/actions/workflows/build-docs.yml/badge.svg)](https://github.com/esp-idf-lib/framebuffer/actions/workflows/build-docs.yml)
[![Validation](https://github.com/esp-idf-lib/framebuffer/actions/workflows/validate-component.yml/badge.svg)](https://github.com/esp-idf-lib/framebuffer/actions/workflows/validate-component.yml)

An RGB framebuffer and a small animation engine for ESP-IDF.

* [Documentation](https://esp-idf-lib.github.io/framebuffer/)
* [Repository](https://github.com/esp-idf-lib/framebuffer)
* [Issues](https://github.com/esp-idf-lib/framebuffer/issues)
* [Discussions and questions](https://github.com/esp-idf-lib/core/discussions)
* [Component page at the ESP Component Registry](https://components.espressif.com/components/esp-idf-lib/framebuffer)

Draw once, show anywhere. The component keeps a full 24-bit RGB canvas in RAM
and hands it to a renderer callback that you write, so the same drawing code
works with an LCD, an LED matrix, a strip of addressable LEDs or a file on the
host:

- **Display-independent.** The component knows nothing about panels, buses or
  pixel formats; the callback converts one `rgb_t` array into whatever the
  hardware wants.
- **Colour in RGB or HSV.** Pixels are `rgb_t` from the `color` component, and
  every setter has an HSV twin, which is what gradients and rainbows actually
  need.
- **Frames are atomic.** `fb_begin()` / `fb_end()` take the framebuffer lock
  for the whole frame, so a renderer running in another task never sees a
  half-drawn picture.
- **Effects are included.** Shifting, fading to black and the two-dimensional
  blur of `color` are one call each, which is enough for scrolling text,
  trailing LEDs and smooth transitions.
- **Animation is a timer, not a loop.** The `fbanimation` half calls your draw
  callback at the requested frame rate, renders the result and keeps the frame
  counter and timestamp for you.
- **Cheap.** Three bytes per pixel: 128×64 is 24 KiB, 8×8 is 192 bytes.

It is built to sit next to the rest of the effects ecosystem: [`color`](https://github.com/esp-idf-lib/color)
already brings in [`lib8tion`](https://github.com/esp-idf-lib/lib8tion) with its
fixed-point math and `fract8` helpers, and the [`noise`](https://github.com/esp-idf-lib/noise)
component adds Perlin-style noise, which is what most non-trivial animations
need. Pixels are plain `rgb_t`, so anything that produces a colour can write
into the canvas.

A complete project built on this split is
[EvLamp](https://github.com/UncleRus/EvLamp), the author's lamp firmware, where
the same framebuffer drives a device with an effects engine, a web UI and
scenes.

## Installation

```sh
idf.py add-dependency esp-idf-lib/framebuffer
```

## Memory

The buffer is allocated by `fb_init()` with `calloc()`, so it starts black, and
freed by `fb_free()`. The size is `width * height * sizeof(rgb_t)`, that is
three bytes per pixel, and it does not depend on the display: a monochrome
OLED still gets a full RGB canvas here and the renderer decides how to fold it
down.

## Usage

```c
#include <framebuffer.h>

#define WIDTH  32
#define HEIGHT 16

static framebuffer_t fb;

static esp_err_t show(framebuffer_t *fb, void *arg)
{
    // fb->data holds width * height rgb_t values, row by row
    return push_to_display(fb->data, fb->width, fb->height);
}

ESP_ERROR_CHECK(fb_init(&fb, WIDTH, HEIGHT, show));

ESP_ERROR_CHECK(fb_begin(&fb));          // take the lock
ESP_ERROR_CHECK(fb_clear(&fb));
for (size_t x = 0; x < WIDTH; x++)
    ESP_ERROR_CHECK(fb_set_pixel_hsv(&fb, x, 0, (hsv_t){ .h = x * 8, .s = 255, .v = 255 }));
ESP_ERROR_CHECK(fb_end(&fb));            // count the frame, release the lock
ESP_ERROR_CHECK(fb_render(&fb, NULL));   // hand it to the callback
```

`fb_begin()` takes the lock without waiting and returns `ESP_ERR_INVALID_STATE`
if the framebuffer is busy, which is exactly what a display task wants: skip
the frame instead of blocking the control loop. `fb_end()` increments
`frame_num` and stores `last_frame_us`, so the application can measure its own
frame rate. `fb_render()` calls the renderer under the same lock, which means
the callback may read the buffer but must not take the lock again.

Coordinates are checked: a pixel outside the buffer returns
`ESP_ERR_INVALID_ARG` instead of corrupting memory. The float variants
(`fb_set_pixelf_rgb()`, `fb_set_pixelf_hsv()`) round the position, which makes
them convenient for moving objects and sub-pixel animation.

## Effects

`fb_shift(&fb, offs, dir)` moves the whole image left, right, up or down by
`offs` pixels, filling the exposed edge with black. `fb_fade(&fb, scale)`
multiplies every pixel by `scale / 255`, so `0` clears the canvas and `255`
leaves it alone. `fb_blur2d(&fb, amount)` spreads light to the eight
neighbours: `0` does nothing, around `64` is a moderate glow, `172` is the
smoothest even spread, and larger values spread wider at the cost of flicker.

## Animation

`fbanimation.h` drives the loop for you:

```c
static fb_animation_t anim;

static esp_err_t draw(framebuffer_t *fb)
{
    ESP_ERROR_CHECK(fb_clear(fb));
    // draw the next frame
    return ESP_OK;
}

ESP_ERROR_CHECK(fb_animation_init(&anim, &fb));
ESP_ERROR_CHECK(fb_animation_play(&anim, 30, draw, NULL));
// ...
ESP_ERROR_CHECK(fb_animation_stop(&anim));
ESP_ERROR_CHECK(fb_animation_free(&anim));
```

The timer calls `draw()` and then the renderer at the requested frame rate.
`fb_animation_stop()` stops the timer and `fb_animation_free()` releases it; the
framebuffer itself stays alive and can be used by hand afterwards.

## Hardware

The component has no pins and no bus: it depends on `color` for the pixel type
and the colour conversions, and on FreeRTOS for the lock and the animation
timer. Whatever talks to the display is your renderer callback. The
`led_strip_spi`, `pixelfont` and display drivers of the project are built on
top of this split, and the example shows the smallest possible renderer.

## Example

`examples/default` creates an 8×8 framebuffer, fills it with a moving HSV
gradient and prints the first row of each frame as RGB hex triplets, since no
display is attached. It demonstrates `fb_init()`, `fb_begin()` /
`fb_end()`, the HSV setters and `fb_render()`.

## Support

For questions and discussions about the component, please use
[Discussions](https://github.com/esp-idf-lib/core/discussions)
at [esp-idf-lib/core](https://github.com/esp-idf-lib/core).

## Contributing

Please read [CONTRIBUTING.md](https://github.com/esp-idf-lib/core/blob/main/CONTRIBUTING.md)
at [esp-idf-lib/core](https://github.com/esp-idf-lib/core).
