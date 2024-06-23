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

## graphics

cls(target, color)

putpixel(target, x, y, color)

getpixel(target, x, y)

line(target, xs, ys, xd, yd, color)

box(target, x, y, w, h, color)

bar(target, x, y, w, h, color)

circle(target, vx, vy, r, color)

fillcircle(target, vx, vy, r, color)

## text

setfont(font)

text(target, x, y, size, color, text)

## mouse

mouseX

mouseY

mouseB

## touch

touchX(index)

touchY(index)

touchB(index)

## keyboard

key(KEY)

## sound

loadsound(filepath)

playsound(sound)

