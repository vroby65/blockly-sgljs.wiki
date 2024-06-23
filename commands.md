# blockly-sgljs commands

## screen

display

setdisplay(width, height)

setfps(fps)

createsurface(width, height)

loadsurface(filepath)

blt(target, xdest, ydest, wdest, hdest, surface, xsource, ysource, wsource, hsource)

paste(target, x, y, surface, angle, zoom, alpha)

hit(surfaceA, xA, yA, surfaceB, xB, yB, xA2, yA2, xB2, yB2)

hitpp(surfaceA, xA, yA, surfaceB, xB, yB, xA2, yA2, xB2, yB2)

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

