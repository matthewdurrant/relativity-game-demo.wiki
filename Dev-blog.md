#  1: But why a game?

Since this project, which started as a vague idea to stave off boredom, has turned into something quite interesting for me, I thought I should start a dev blog.

I suppose anyone who has played a video game has thought about making one. At school, on the ancient Acorn machines, I wrote a few games - barely interactive - in BASIC, like really simple text-based things to a fireworks simulation. I can't remember any of the other games but that fireworks simulator sticks out - the idea that you could define a grid, X and Y, and use some kind of geometrical magic to draw lines from 0,0 to 10,0, and then start generating those numbers at random, and better still, use those numbers to create five, or ten, or twenty more lines bursting out from what had, at some point, transformed from a ray of pixels to the exhaust of a firework.

I'm sure all the great game developers from Roberta Williams to Lucas Pope have the same origin story - how they got their hands on a computer and, after a while, playing games turned from a recreational experience to a creational one, every successfully implemented feature followed by "But what if the player could do _this_?"

But for some reason that never happened for me. I'm from the generation that was told "You can achieve anything if you put your mind to it", but there was an unspoken "apart from being a game developer" attached to that. So I never studied computer science or software engineering or game design. I went off to be a writer, and I did that for a bit, and then inevitably I became a developer after all.

So let's make some game!

# 2: Simulating time

As Einstein famously said, "God does not use functional programming for the universe."

Or perhaps not, but (speaking with little experience of functional programming), it's hard to imagine how you would implement a game like this without objects.

Because there's a really interesting parallel between object state and the concepts of relativity. In the universe, an object hurtling through space experiences its own relative spacetime and frame of reference that no one else can interfere with. Likewise, you can implement a class in code so that it carries around its "proper" time and location, _relatively speaking_. Aren't "relative" and "object-oriented" two ways of describing the same thing?

So, what I want to do soon is implement an abstract class for objects in spacetime. In the same way that any game engine will allow you to change the _spatial_ location of an object with _X_, _Y_ and _Z_ variables, I suppose I need to implement the _temporal_ location of the object as _T_.

It gets to the point where I'm struggling a little to implement a concept of "realspace" or "Earth time", which is vital to how the game should work. In my game universe, for simplicity, there is a stationary frame of reference for "stuff not moving relativistically" - planets and stars and space stations. This is something which (according to my understanding) would kind of be possible in real-life. 

If you beam out a radio signal on 1st January 2024, travelling at the speed of light, it will reach Alpha Centauri in 4.367 years because Alpha Centauri is 4.367 light years away and the signal moves at the speed of light. The Centaurians can then say: "This signal was sent on 1st January 2024, 4.367 years ago. Therefore the current Earth date is 14 May, 2028." 

In my game universe everyone sitting on a planet or orbiting a star synchs their calendar to Earth time in this way - let's say there is a time signal beamed out from Earth every second. Relativistic travellers (e.g. in a spaceship) need to count their own time with their own clock. (A thought experiment to work out later - if there is a Earth time signal, and I fly away from Earth at 0.5c, what does my "Earth time" clock show?)

I'm torn between storing this date as a (literally) global variable or a variable specific to locations that only gets updated when the player arrives - which probably has something to do with the concept of an observer in physics. And once I implement a "ticking clock" to the game, the question is: If 1 second ticks by on Earth, does 1 second tick by on Alpha Centauri _at the same time_?