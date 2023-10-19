This project is a roguelike space trading game in the vein of [FTL](https://subsetgames.com/ftl.html), but with a twist - there's no faster-than-light (FTL) travel. Instead, all travel is simulated according to the laws of special relativity, so that a long journey to a distant star might take a hundred years in "realspace" (coordinate time) but only a few months for you.

## Why a trading game? Why space?
Trading games are one of the oldest video game genres, going back as far as Star Trader in 1974. They are not complicated to implement and don't need amazing graphics, but the core gameplay loop of finding arbitrage - buying cheap, transporting product, and selling high - can be very gripping, and is extremely flexible and extensible (random events, RPG stats, simulating a spaceship, adding a visual novel storyline, etc.). 

A lot of games I've been playing recently (e.g. *Baldur's Gate 3*, *Tears of the Kingdom*) have included shops and trading, but it struck me how weird the economies are. In the game world there might be thousands of swords and daggers scattered around in boxes, but a sword seller will only accept 100 gold for a sword, even though anyone who needs a sword can just go digging through a crate. A one-of-a-kind mushroom that turns you invisible might cost 5 gold, on the other hand. And that sword seller will accept anything with value, no matter how useless, so that the sword seller will happily take 100 rat tails (worth 1 gp each) from the cunning adventurer who wants a sword.

Pondering on this, I got interested in the economics of trading and bartering. I thought it might be interesting to simulate a basic economy in a game, with actual supply and demand - where the sword seller will pay more for iron than the grocer, and the grocer will buy as many tomatoes from you as she can sell, but no more.

Also, because simulating an economy didn't feel big enough, I thought it'd be fun to implement the Lorentz factor and calculate time dilation.

## Thanks
If I know anything about science and science fiction, it is probably thanks to Winchell D. Chung. His site [Atomic Rockets](https://projectrho.com/public_html/rocket/) has been a favourite of mine for many, many years and most of my ideas can probably be traced back to his collation and curation of the best of space SF.