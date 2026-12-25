# Assignment 4 — Pinball Board with Snap-In Pegs

## What was the goal?

The goal was to design a 3D-printable peg for my wooden pinball board. The board has a grid of plus-shaped holes, and I wanted pegs that click into any of them, so the ball can bounce off them and the layout can be changed.

My teacher then asked me to add a second piece that fits into two holes at once.

![The wooden pinball board with plus-shaped holes and two servo motors](pinball-board.jpg)

## What did I do?

I started from the board, which has 30 plus-shaped holes in 6 rows of 5 and two small servo motors at the bottom.

The peg is a round bumper, 14 mm wide and 14 mm tall, that sits on the board and covers the hole. Underneath, four flexible legs go through the plus and are meant to catch under the board. A stiff core in the middle is meant to stop the peg from sliding sideways.

![The peg from above and from below, showing the four snap-in legs](pinball-peg.png)

The second piece is a double bumper that covers two side-by-side holes, 30 mm apart from centre to centre. It is 44 mm long, 22 mm wide and 14 mm tall. One end has the same four snap-in legs as the peg. The other end has a simple tongue with about 2 mm of play to each side, in case the real distance between the holes is slightly different.

![The double bumper from above and from below, showing the snap-in legs and the tongue](pinball-double-bumper.png)

I then planned a layout with 7 pegs and 1 double bumper.

![Digital model of the board with 7 pegs and 1 double bumper](pinball-layout.png)

## What tools and materials did I use?

- **3D modelling:** Onshape, for the editable models of both pieces
- **Board:** 4 mm wood, with plus-shaped holes about 10 mm across
- **Ball:** a marble, 14–16 mm
- **Planned print settings:** PLA or PETG, 0.16 mm layers, 3 walls, 40% infill, no supports, printed upside down

The full set of 7 pegs and 1 double bumper needs about 23 g of PLA.

## What went wrong?

The hole size was not certain. I set it to 10 mm, but the photo suggested it could be closer to 10.5 mm. The width of the plus arms, 3.2 mm, was also estimated from the photo.

The spacing was a problem too. A 14–16 mm marble cannot pass between two pegs in neighbouring holes, so filling every hole would block the ball. The double bumper made this harder, because the marble could also get stuck between it and a peg, or come to rest on a flat top edge.

## What did I change? How did I solve the problem?

The catches on the legs are sized so that, by calculation, they should still hold if the hole is 10.5 mm. The hole size, arm width and board thickness are adjustable in the model, so the peg can be corrected after measuring.

For the spacing, I left empty holes between the pegs and kept the outer columns free, so the marble does not get stuck against the walls. When the double bumper was added, two pegs were removed to make room for the ball. The sides of the bumper are curved so that the marble rolls off instead of stopping on it.

## What was the result?

I have finished digital models of the peg and the double bumper, with files ready for printing. In a simulation of the full layout with the board tilted by 6°, a 16 mm marble reached the bottom from all three starting points tried.

The pieces have not been printed yet, so the snap fit still has to be tested on the real board.

## What could be improved?

Next, I will measure the holes with a caliper, print one peg and one double bumper, and test the fit before printing the full set.

## Onshape Document

- [Open the peg in Onshape](https://cad.onshape.com/documents/ae6315d65391c936605b124e/w/d19be3d671f0e126e9bb4187/e/59b8830e35e7db1ffe710e8b)
- [Open the double bumper in Onshape](https://cad.onshape.com/documents/ae6315d65391c936605b124e/w/d19be3d671f0e126e9bb4187/e/0cf8ce41f5acfef180a04632)

The hole size, arm width, board thickness and hole spacing can be changed there.

## Design Files

- Peg: [STL](https://github.com/Koros1/digital-fabrication/blob/main/pinball-design/pinball_peg.stl) · [STEP](https://github.com/Koros1/digital-fabrication/blob/main/pinball-design/pinball_peg.step)
- Double bumper: [STL](https://github.com/Koros1/digital-fabrication/blob/main/pinball-design/pinball_double_bumper.stl) · [3MF](https://github.com/Koros1/digital-fabrication/blob/main/pinball-design/pinball_double_bumper.3mf) · [STEP](https://github.com/Koros1/digital-fabrication/blob/main/pinball-design/pinball_double_bumper.step)
- [Full set, 7 pegs and 1 double bumper (3MF)](https://github.com/Koros1/digital-fabrication/blob/main/pinball-design/pinball_full_set.3mf)
