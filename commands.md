# blockly-sgljs commands

## screen

### display

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/29ea457a-3a17-47d4-bee3-d4b0044067ca)

It returns the system variable with the screen handle.

### setdisplay(width, height)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/cab5e821-1f9f-4b3b-be70-70603427d419)

Sets the screen dimensions: it must be declared outside of any function.

### setfps(fps)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/d9f3d2d4-cba2-4bdb-8b5d-a19820023a38)

Sets the time at which the update function is executed.

### createsurface(width, height)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/35a94824-9d00-4bed-ad10-6058f9b4603f)

Creates a surface and returns the handle to the variable for use.

### loadsurface(filepath)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/d68f040e-e8fa-453c-b945-50e99555ea3f)

Loads an image as a surface via a web URL and returns the handle.

### blt(target, xdest, ydest, wdest, hdest, surface, xsource, ysource, wsource, hsource)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/635825aa-5263-4e8b-9f8e-0c8ae1811c7d)

Prints a portion of a surface onto another surface, which can also be the display.

### paste(target, x, y, surface, angle, zoom, alpha)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/a5b2597a-5cfb-48c4-8366-e3b1c14a5273)

Prints the image surface onto the target surface, setting the zoom, rotation, and transparency.

### hit(surfaceA, xA, yA, surfaceB, xB, yB, xA2, yA2, xB2, yB2)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/a1356ba5-c161-4e98-97e6-7c1723a097d2)

Checks the collision between two surfaces by comparing their coordinates.

### hitpp(surfaceA, xA, yA, surfaceB, xB, yB, xA2, yA2, xB2, yB2)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/68730abe-172a-44dd-a42f-e3220cc0669a)

Checks the collision between two surfaces by comparing their coordinates and also verifying the image pixels (more precise but slower).

&nbsp;

&nbsp;

&nbsp;


## graphics

### cls(target, color)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/31e96bc3-30ac-4c7d-91b6-21c654e61329)

Clears the content of the surface and fills it with the chosen color.

### putpixel(target, x, y, color)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/d4b58882-e674-48fe-bcdf-0ef90fc0f0e2)

Draws a point of the chosen color on the surface.

### getpixel(target, x, y)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/da638864-a2cf-4eb8-ba7f-024ccf70a054)

Reads the color of a point on the surface.

### line(target, xs, ys, xd, yd, color)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/9e0b4310-61c8-48b2-9f36-901007915cfd)

Draws a line on the surface.

### box(target, x, y, w, h, color)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/2b24a1fc-1f87-4de0-adfa-f9a261e6b255)

Draws an empty rectangle on the surface.

### bar(target, x, y, w, h, color)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/68c6a389-4892-426d-ac1d-07495f47d666)

Draws a filled rectangle on the surface.

### circle(target, vx, vy, r, color)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/dfed5e81-22d2-4b50-bafa-d80e89f918c2)

Draws an empty circle on the surface.

### fillcircle(target, vx, vy, r, color)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/5dfbf032-cfea-4f53-a55b-280627a7476b)

Draws a filled circle on the surface.

&nbsp;

&nbsp;

&nbsp;

## text

### setfont(font)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/77cefe55-91d9-4868-bf10-d6144f905962)

Sets the font (default is Arial).

### text(target, x, y, size, color, text)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/837c7440-6331-48bf-a2b4-7da00e879830)

Prints text on the surface.

&nbsp;

&nbsp;

&nbsp;

## mouse

### mouseX

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/a6006baf-393c-437e-9441-0ce29f990a18)

Returns the x-coordinate of the mouse.

### mouseY

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/5f1c831d-e38e-4163-a410-802a7bd3524d)

Returns the y-coordinate of the mouse.

### mouseB

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/c632f82b-7d95-49d7-b1af-a98a4fd906fe)

Returns the pressed mouse button.

&nbsp;

&nbsp;

&nbsp;

## touch

### touchX(index)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/4838786e-9b98-4105-9945-8976fce79307)

Returns the x-coordinate of the touch (supports multi-touch).

### touchY(index)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/ba154f22-6d97-49d6-a60d-15fcf3ac616e)

Returns the y-coordinate of the touch (supports multi-touch).

### touchB(index)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/f2ce9568-74cb-4ffd-b492-83a6e484401a)

Returns the touch input (supports multi-touch).

&nbsp;

&nbsp;

&nbsp;

## keyboard

### key(KEY)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/14a802b8-5a1a-4076-b2c5-f7e4d1666bed)

Returns the key state and supports multiple key presses simultaneously.

&nbsp;

&nbsp;

&nbsp;

## sound

### loadsound(filepath)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/fda0cf36-5491-4852-b2fd-d39b49be940d)

Loads a sound from the URL. Supports WAV, MP3, MP4, and Ogg Vorbis formats (formats depend on the browser).

### playsound(sound)

![immagine](https://github.com/vroby65/blockly-sgljs/assets/6366632/3cf5d35d-6967-4881-8be7-6af1d3bf256e)

Plays a sound.
