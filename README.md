# Devoid Of Freedom

A top-down hack and slash I made in 2 days. You fight your way through enemies to reach the goal, switching between three weapons that each have their own main and alt attack.

[![Devoid Of Freedom gameplay](gameplay.gif)](https://imgur.com/6KR1e24)

That's only a short piece of it. You can watch the [full clip on Imgur](https://imgur.com/6KR1e24), and the rest of my game clips are in [my portfolio album](https://imgur.com/a/anand-gopal-portfolio-xwT8Q2M).

## Controls

| Key | Does |
|---|---|
| WASD | Move |
| Left Shift while moving | Dash |
| Mouse | Aim |
| Left click | Attack |
| Right click | Alt attack |
| 1, 2, 3 | Switch weapon |
| F | Flashlight on and off |

## What's in it

The player always faces the mouse. I cast a ray from the camera onto the ground plane and rotate toward wherever it lands.

Dashing uses charges. You get 3, and they refill one at a time every couple of seconds, with a little loading icon on the HUD while that's happening.

Each weapon only deals damage during the frames of its swing. Animation events turn the hitbox on and off, so you can't just walk into an enemy and hurt it. One slot is a gun that fires actual bullets instead.

Hits knock enemies back in the direction your weapon was moving. Knock one into a wall and it takes an extra 30 damage, so slamming them around the room is a big part of fighting.

Enemies have a detection zone. Walk into it and they chase you, and once you're close enough they stop and attack. If you sneak up and hit one with a melee weapon from outside its range, it still figures out where you are and comes after you.

The player and every enemy have their own health bar, and both flash for a moment when they get hit.

## Built with

Unity 2020.3.4f1 and C#. All the scripts are in `Assets/Scripts`.
