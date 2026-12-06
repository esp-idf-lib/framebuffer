framebuffer: RGB framebuffer component
======================================

An RGB canvas in RAM and a small animation engine. The drawing code does not
know what shows the picture: ``fb_init()`` takes a renderer callback, and the
callback receives the whole ``rgb_t`` array to push to an LCD, an LED matrix, a
strip of addressable LEDs or anything else.

- the component knows nothing about panels, buses or pixel formats;
- pixels are ``rgb_t`` from the ``color`` component, with HSV twins for every
  setter, which is what gradients and rainbows need;
- frames are atomic: ``fb_begin()`` / ``fb_end()`` hold the lock for the whole
  frame, so a renderer in another task never sees a half-drawn picture;
- shifting, fading and the two-dimensional blur of ``color`` are one call each;
- ``fbanimation`` calls the draw callback at the requested frame rate and keeps
  the frame counter and timestamp;
- three bytes per pixel: 128×64 is 24 KiB, 8×8 is 192 bytes.

It is built to sit next to the rest of the effects ecosystem: ``color`` already
brings in ``lib8tion`` with its fixed-point math and ``fract8`` helpers, and the
``noise`` component adds Perlin-style noise, which is what most non-trivial
animations need. Pixels are plain ``rgb_t``, so anything that produces a colour
can write into the canvas. A complete project built on this split is
`EvLamp <https://github.com/UncleRus/EvLamp>`_, the author's lamp firmware,
where the same framebuffer drives a device with an effects engine, a web UI and
scenes.

The buffer is allocated by ``fb_init()`` with ``calloc()``, so it starts black,
and freed by ``fb_free()``. The size is ``width * height * sizeof(rgb_t)`` and
does not depend on the display: a monochrome OLED still gets a full RGB canvas
here, and the renderer decides how to fold it down.

Drawing a frame
---------------

.. code-block:: c

    static framebuffer_t fb;

    static esp_err_t show(framebuffer_t *fb, void *arg)
    {
        return push_to_display(fb->data, fb->width, fb->height);
    }

    ESP_ERROR_CHECK(fb_init(&fb, 32, 16, show));

    ESP_ERROR_CHECK(fb_begin(&fb));
    ESP_ERROR_CHECK(fb_clear(&fb));
    ESP_ERROR_CHECK(fb_set_pixel_hsv(&fb, 0, 0, (hsv_t){ .h = 0, .s = 255, .v = 255 }));
    ESP_ERROR_CHECK(fb_end(&fb));
    ESP_ERROR_CHECK(fb_render(&fb, NULL));

``fb_begin()`` takes the lock without waiting and returns
``ESP_ERR_INVALID_STATE`` when the framebuffer is busy, which is what a display
task wants: skip the frame instead of blocking the control loop. ``fb_end()``
increments ``frame_num`` and stores ``last_frame_us``. ``fb_render()`` calls the
renderer under the same lock, so the callback reads the buffer but must not
take the lock again.

Coordinates are checked: a pixel outside the buffer returns
``ESP_ERR_INVALID_ARG`` instead of corrupting memory. The float setters round
the position, which makes them convenient for moving objects and sub-pixel
animation.

Effects
-------

``fb_shift()`` moves the image by a number of pixels in one of four directions
and fills the exposed edge with black. ``fb_fade()`` multiplies every pixel by
``scale / 255``, so ``0`` clears the canvas and ``255`` leaves it alone.
``fb_blur2d()`` spreads light to the eight neighbours: ``0`` does nothing,
about ``64`` is a moderate glow, ``172`` is the smoothest even spread, and
larger values spread wider at the cost of flicker.

Animation
---------

.. code-block:: c

    static fb_animation_t anim;

    ESP_ERROR_CHECK(fb_animation_init(&anim, &fb));
    ESP_ERROR_CHECK(fb_animation_play(&anim, 30, draw, NULL));
    /* ... */
    ESP_ERROR_CHECK(fb_animation_stop(&anim));
    ESP_ERROR_CHECK(fb_animation_free(&anim));

The timer calls ``draw()`` and then the renderer at the requested frame rate.
Stopping the animation leaves the framebuffer alive and usable by hand.

Hardware
--------

The component has no pins and no bus: it depends on ``color`` for the pixel type
and the conversions, and on FreeRTOS for the lock and the animation timer.
Whatever talks to the display is the renderer callback. The ``led_strip_spi``,
``pixelfont`` and display drivers of the project are built on this split.

 .. doxygenfile:: framebuffer.h
 .. doxygenfile:: fbanimation.h
