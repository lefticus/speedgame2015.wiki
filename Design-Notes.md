# Concept

Simple trading game between multiple archaeological camps in a region.

Each town has a fixed set of prices for resources, to keep this simple. You will need to
make several trips between various towns to get your cash reserves up to a point
where you can buy the upgrades necessary to move on to the next town.

# Intro

Somehow life just kind of led to this point, and here you are with your truck buying and selling goods, trying to make a living.

You start with $115 of seed money. Use it wisely.

# Vehicle

A generic truck / van like a Dodge Sprinter.

It can hold 5 units of goods

## Upgrades

### Tire Chains

Allow access to icy mountain roads $150

### Off-roading Tires

Allow access to dirt roads $500

# Resources

 * Wood
 * Meat
 * Vegetables
 * Bread

# Locations

## 'Glenn Haven'

Access to 'Mineralville' with 'off-road tires' upgrade.
Direct access to 'Fairview'

In the plains. Rich in wheat. Let's call that 'bread' for the sake of this game.

### Resource Prices

 * Bread: 80
 * Meat: 112
 * Vegetables: 85
 * Wood: 100

## 'Fairview'

Access to 'Mineralville' with 'tire chains' upgrade
Direct access to 'Glenn Haven'

In the hilly region. Rich in meat.

### Resource Prices

 * Bread: 90
 * Meat: 100
 * Vegetables: 85
 * Wood: 96


## 'Mineralville' 

Old mining town that is now a tourist town. 

Rich in wood. Can be used for firewood or for the structures necessary for the archaeological work.

Access to 'Camp' with both 'tire chains' and 'off-road tires' required.
Access to 'Fairview' with 'tire chains' upgrade.

### Resource Prices

 * Bread: 95
 * Meat: 120
 * Vegetables: 90
 * Wood: 75


## 'Camp'

Remote camp

Everything is expensive, and it's expensive to get up here. It's the furthest away and requires both set
of vehicle upgrades to get to.


### Resource Prices

 * Bread: 110
 * Meat: 142
 * Vegetables: 99
 * Wood: 85

 
# Roads
 
 * Glenn Haven <-> Fairview ($5 No Upgrades Necessary)
 * Mineralville <-> Glenn Haven ($10 Dirt Road)
 * Fairview <-> Mineralville ($8 Icy Road)
 * Mineralville <-> Camp ($15 Icy Road + Dirt Road) 
 
# Characters

 * Christian - our main wise character. Fairview
 * Twins - scientists living in the Camp, helping with the dig
 * 'The Competitor' - Never seen
 * Old Man - Ornery old man living up in Mineralville. 
 * Young Entrepreneur - Startup in Glenn Haven  
 
 # Plot
 
 The Competitor starts spreading bad rumors (unspecified) about you to around the various
 towns when you first arrive in Mineralville.
 
 The Old Man encourages you to get back at The Competitor by spreading your own rumors about him.
 
 The next time you talk to the Christian in Fairview, she tells you about romans 12:19
 
 From now on you have an option when interacting with the Young Entrepreneur and the Twins to spread rumors about The Competitor.`
 
 Game Logic:
 
 
 * Old Man Mentions Rumors? 
   * If (!Have been notified of rumors by old man)
   * Set Have been notified of rumors by Old Man = True
 * Christian encourages you to not relatiate?
   * If (Have been notified of rumors by old man && !Have talked to Christian about rumors) 
   * Set Have talked to Christian about rumors = true
 * Christian Shares Verse?
   * If (!Christian Shared Verse && Have responded to All Rumors)
   * Christian Shared Verse = true
 * We Don't Like those business practices?
   * If (Christian Shared Verse && Spread Rumors && (Did say something nice || Did not respond) && !Competitor Sorry) 
 * Locations Refuse to do business with you?   
   * If (Christian Shared Verse && Spread Rumors && !(Did say something nice || Did not respond) && !Competitor Sorry)
 * Show note from Competitor Apologizing and setting record straight?
   * If (Christian Shared Verse && !Spread Rumors && Did say something nice && !Competitor Sorry)
   * set Competitor Sorry = true
 * Christian Shares Second Verse?
   * If (Competitor Sorry and !Christian Shared Rest of Verse)
   * set Christian Shared Rest of Verse = true
 * Share Verses With Old Man?
   * If (Competitor Sorry && !Shared Verse With Old Man)
   * Shared Verse with Old Man = true
  
 