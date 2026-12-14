# Tool Learning Log

## Tool: Kaboom

## Project: Platformer to solve math equations 

---

### 10/25/26
* The place where you will code is in a repl
* you can make a sprite show up using the code add([ sprite('sprite'sname') )]
* you could scale them by putting scale(example:0.5,1,2) just 1 line below the name
* you could also set it's pos using pos(x value, y value)
* the image below is code that would plan out the level / how your world will look to make the floor of your game for example the xxxxxx are where your telling the computer u want the sprite to be for example grass blocks ( i didn't want to write all of this code)
* <img width="297" height="271" alt="image" src="https://github.com/user-attachments/assets/c8caf8b6-b8cf-4ae4-952e-21e6ab52510d" />
* using body() inside of the sprite's code will give it gravity making it no longer float mid air for no reason
* [the link that i used for this](https://www.youtube.com/watch?v=4OaHB0JbJDI)
* [kaboom website](https://kaboomjs.com/)
* I just messed around with the code like the movement speed or jump power making the player make very slow or way too fast and also make the sprite jump a insane height and you could just mess around with the values to see how things work with those values was a lot of fun

### 11/9/26
* learning more kaboom
* today I learned how to make movement in kaboom using the [kaboom website](https://kaboomjs.com/)
* in the kaboom website there is a lot of things you can learn the basics like how to make movement and etc
* A code to make movement would be like to make it make to the sprite go up is this
 onKeyDown("up", () => {
	player.move(0, -SPEED)
})
* I wonder why the Speed had a negative sign in front of it so I just deleted it and the sprite went down instead of up so they coded the down but just made it opposite of it.
* we could also make the speed Constant by making it const SPEED = 320 if we change it to a lower name it would be slower and higher would be faster speed
* 
### 11/22/2026
* today i made my sprites for my game
* started setting up my files and everything
* im try to start coding in there soon
* i'm still learning on how to make movement and how to load the sprite into my code (soon)

  ### 11/29/2026
  * change kaboom setup from NPM to CDN
  * trying to add my own sprite to the game but it cant find it (maybe the sprite need to be in the same file as the Kaboom folder?)
  * I finally added a rock to the game 😭 (not the best color choice for it huh) ok i changed it to the grass block for now
  * i went back in my learning log and decided to make the scale for my grass block 2 of right because it was just way too small to see overall
  * now my grass block can walk this is so goofy lol
 
  ### 12/6/2026
  * added the "floor" to my game i guess making a map needs more work 😭
  * added like 5 grass blocks took like too long (cuz the guide im using is using a older code so i when tried to use the example of that it doesn't do anything sadly
  * im hopefully figure the scaling on these blocks to make a make a map that my character could walk on
  * maybe the isobstacle code in kaboom.js website could help me


	### 12/13/2026
* im just keep this week simple and try to add collision to these small blocks and maybe fix the size later
* added collision kinda in the beta rn the rock's collision is mad buggy like it's work but also kinda doesn't
* need to learn how to change how big a collision hitbox is cuz it's more like a barrier around the object than a Collison as of right now
    
<!-- 

* Links you used today (websites, videos, etc)
* Things you tried, progress you made, etc
* Challenges, a-ha moments, etc
* Questions you still have
* What you're going to try next
-->
