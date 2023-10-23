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

# 3. Money (2023-10-21)
I sat down to implement a very simple "money" property for the player and went down a rabbit hole for hours, trying to unpick exactly how money would work in a relativistic universe. (A special thanks to the Atomic Rockets page on [Future Money](https://projectrho.com/public_html/rocket/money.php)).
- How does my game handle money?
- What kind of money would an advanced space-faring civilization use?
- What even _is_ money?

At some point I might post my exploration of the idea in full, but in short, our space traders will use as their medium of exchange:

**JPEGs of bored apes.**

No, just kidding. In short, I think:
- centralised banking system will be too slow
- blockchain would be even slower
- paper money would be trivial to forge
- some kind of digitally-signed credit-chit might have limited use, but would be less popular the further you get from the issuing authority
- any precious naturally occurring material like gold can probably be found in enormous quantities somewhere in the galaxy, massively devaluing the currency and causing an economic shock

So our space traders will actually use:
* **A decentralised interstellar peer-to-peer banking system** based on authorised letters of credit from the bank authorities in the local system that you would beam ahead of you before departing the system. 
* * There would be a trusted network of banks, so that you could wire your balance from the First Bank of Procyon to the Sirius Credit Union and have your money ready and waiting for you when you arrive.
* * This is better than centralised banks (because you don't have to wait for the return trip to authorise transactions) and faster than blockchain (since you are only communicating with one trusted peer, not 51% of the network). 
* * From a gameplay perspective, this has the benefit of opening up some fun fraud opportunities because inefficiencies in the interstellar banking system could open up opportunities for things like [kiting](https://en.wikipedia.org/wiki/Check_kiting).
* **Fuel** as a secondary currency, a commodity-based currency. Fuel would be a bad choice for a whole economy because it is consumable, but in far-flung systems where the banking network doesn't reach or isn't trusted, everyone at a space station will be able to make use of fuel. Assuming some kind of liquid or gas, it can be transferred easily and is easy to divide into arbitrary units. From a gameplay perspective, it also gives the player some difficult decisions (e.g. if I buy this much, I won't have enough fuel to get out of the system).

# 4. The Fun (2023-10-23)
I read somewhere that, when making any game, you need to come up with the most basic prototype before doing anything fancy because the most important question of all is: **Is it Fun?**

That's some very good advice, because over the weekend I finished the initial prototype with buying, selling and travel, and discovered that it's not really fun.

Yet.

You can stock up on 100 credits of food at Sol, fly to Alpha Centauri, and sell your cargo for a 1% profit. Or a 1% loss. Because pricing is randomly generated, what I've created is basically that "Guess the number" console app in the first week of a development course.

- You could implement a broadcast system, where I can see that Alpha Centauri is buying food at 100 and they sell it at 90 here, so I can make a profit carrying it over. However, now things are even more boring because I'm just selecting the highest profit from a list.
- You could implement a Euro Truck Simulator style jobs board, where you select a job that needs doing and then you do it, but again, there's nothing interesting in that for the player.

It's an interesting problem to have and I'm sure there's a solution. It just goes to show that coding the game is not even half the battle.