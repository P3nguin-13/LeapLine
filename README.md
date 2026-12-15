LeapLine

A multiplayer parkour game built by a three-person team in Unreal Engine 5.7.4 using Blueprints. Players learn the controls in a tutorial and then race across a randomized course.

My contribution

I built most of the movement systems, including sprinting, wall sliding and wall jumping. I also built the randomized map generator and tested movement and course generation as both host and client.
How the course works
The generator extends the course forward by choosing from tested platform offsets. A lateral offset changes which way the player has to steer. I tested jumps to either side before including them in the selection. Keeping previous platforms available lets a player who falls retry the course while the other player moves ahead.

Multiplayer debugging

A client could jump off a wall and snap back toward it. I compared the host and client views, adjusted how the jump was requested from the server and repeated the move from each side. The key check was whether both windows showed the same departure from the wall without a position correction.

Run and test
1. Clone the project and open LeapLine.uproject in Unreal Engine 5.7.4.
2. Open the gameplay map. In the Play settings, select two players, Play As Listen Server and New Editor Window (PIE).
3. Complete the tutorial in both windows. Sprint, slide against a wall and jump away on each player.
4. Compare platform positions in both windows. Let one player fall while the other advances and check that the returning player can continue.
