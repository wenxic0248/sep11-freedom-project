# Entry 2
##### 12/20/2026

### Content
We start the coding process now and now im trying to make the game using kaboom it's pretty hard to use kaboom but im seeing progress like over time as i slowly start adding more and more features 1 by 1 like movement or even adding in the characters as a whole even add blocks even though the size for the blocks are pretty bad but learning using [kaboom website](https://kaboomjs.com/) and this video [video](https://www.youtube.com/watch?v=4OaHB0JbJDI) helped me learn more code about kaboom which some of them will be very important in my game that im going to create which is going to be a math platformer, and over winter break i would like to work backwards on the bugs/ mistakes that im making on my code because currently the scaling on my blocks are very strange and also the collision of my blocks just doesn't make any sense right now so i got to fix that part too this is like mvp thing i would want to have at least have a somewhat working game that isn't very buggy so i don't have to go back and fix my mistakes like later on because that's just not efficient. And this a very basic movement code that i learned as of right now that have put into my "game" this code is just saying if the place presses this key on the keyboard it would do this or that but u could change things around and make the controls very wacky or reserved if u really wanted to do that for some reason.

```kaboom 
onKeyDown("left", () => {
	
	player.move(-Speed, 0)
})

onKeyDown("right", () => {
	player.move(Speed, 0)
})

onKeyDown("up", () => {
	player.move(0, -Speed)
})

onKeyDown("down", () => {
	player.move(0, Speed)
})


```
[Previous](entry01.md) | [Next](entry03.md)

[Home](../README.md)
