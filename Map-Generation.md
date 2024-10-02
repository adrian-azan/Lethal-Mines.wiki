9/30/24

Looking to learn more about the map generators? Below I've got a bunch of examples and explanations on working with the generators and their properties.

Lets start with making a square map.
![[Pasted image 20240929152329.png]]
Simple scenario, sides are all equal, very standard, very demure. Notice those black lines? squint and treat each of those tiny squares like a single block on the map.

Beneath those blocks is the floor. That big yellow square represents "North", its just on the +X part of the world axis.
![[Pasted image 20240929154814.png]]

How am I populating the map? well lets take a look at our generators parameters.
![[Pasted image 20240929154832.png]
![[Pasted image 20240929160717.png]]
I'm not explaining the game of life alogrithm here, but its using that. By setting the initial noise to either 1 or 0, I can completely fill or empty the map. Lets set it to something reasonable to start.



![[Pasted image 20240929160805.png]]
![[Pasted image 20240929160814.png]]
OK, 50% noise. every block gets a coin toss if its either air or dirt.


Lets try 20%
![[Pasted image 20240929160939.png]]
![[Pasted image 20240929160947.png]]
Killer, looks like the most complicated game of tetris 


Lets bump the noise back up and then crank up the generation limit
### .8 Noise
#### Gen 0
![[Pasted image 20240929161338.png]]

#### Gen 1
![[Pasted image 20240929161423.png]]

#### Gen 2
![[Pasted image 20240929161549.png]]


#### Gen 3
![[Pasted image 20240929161643.png]]

#### Gen 4
![[Pasted image 20240929161722.png]]


#### Gen 7
![[Pasted image 20240929161957.png]]
oooh, secret dinosaur head in the top left corner. I kind of view the map generations as looking like gas bubbles. The more generations that go by, the kind of bigger the gas bubbles get. On god, been writing this for a bit now and I've yet to try inversing the air and dirt to see a difference.


#### Inverse Gen 7
![[Pasted image 20240929212915.png]]


#### Gen 4
![[Pasted image 20240929213037.png]]

#### Gen 3
![[Pasted image 20240929213110.png]]

#### Gen 2
![[Pasted image 20240929213140.png]]

#### Gen 1
![[Pasted image 20240929213219.png]]

I dooooont think I can really describe it, but i like the inverse better generally?? I'd like mining to be secondary from general exploration and combat. so the more open looking maps in inverse generation 3&4 seem like better maps for running around in. Ill make note, but honestly this inverse part i've literally only just done so the rest is gonna be closer to the one of the first in gen3-7


"Big deal" I hear you say. "bunch of green dots (and some yellow but pretend you didnt see that!) in a square, whateeeeever." Well lets add somethin neeew

### Not All Dirt
I want to steal Core keepers very nice, very simple, consistent, circular dungeon tier system. Where the further you get from the center, the more difficult and dangerous the environment becomes. Here's an example map
![[Pasted image 20240929215018.png]]
fuck thats actually really cool. Lets give that a go




![[Pasted image 20240929152532.png]]
im a god

So since this is ultimately a PvP and not a PvE, I needed players to need to head towards a singluar point instead of always exploring out. Like a storm cloud in fortnight. So when I first implemented these layers a while ago (when first adding new blocks), I had it pretty hard coded. Find the center, a block less then 10 blocks from center was stone, then clay, then dirt. But I wanted/need this to be more flexible, so ive implemented that


#### Make if thiccer
![[Pasted image 20240929152654.png]]![[Pasted image 20240929163155.png]]
with my options here I can control the size of this inner zone




![[Pasted image 20240929152824.png]]
![[Pasted image 20240929163217.png]]


I can control the placement

![[Pasted image 20240929154404.png]]

![[Pasted image 20240929154413.png]]




![[Pasted image 20240929154636.png]]
![[Pasted image 20240929154649.png]]
And why exactly do I need this? Well I'd like there to be varying map sizes, various endgame objectives, and since this is a PvP I'd like to mirror the map on either axis to provide equal opportunity for each player. And by being able to move this core I can get some interesting lookin maps.

### Mirroring
Mirror on X
![[Pasted image 20240929200801.png]]

Mirror on Y
![[Pasted image 20240929200858.png]]

Mirror Both
![[Pasted image 20240929200938.png]]


Mirror Both Center
![[Pasted image 20240929203716.png]]


Fantastic. One TODO for the future might be to control the ratio on how much of each layer should exist, but I'll save that for later/when I want to add more then just these two starter layers




![[Pasted image 20240929164603.png]]





### Resources
Alrighty, so we've got the map, the cores, now what should the players be doing? We need to pepper some resources around the map for players to mine up. So far I've added coal. I decided to use a simple "Hulk" strategy for laying down resources. 
What does that mean? Well imagine a map like above has been created, a little lad is placed randomly within the bounds of the map. I refer to these lads as ResourceSeeders. Once placed, they will pick a random direction to move in, and move to that spot. Any cell that the resourceSeeder has been in will be considered that seeders resource when the map is actually instantiated. Here's an example below.

![[Pasted image 20240929170131.png]]
![[Pasted image 20240929170200.png]]
The resource being sewn is Coal, its rarity is 5% (meaning about 5% of the map should be coal), and the energy/veinSize is 8 blocks. So a resource seeder is given an x/y coordinate, and will move in a random direction 8 times. 

So a few advantages of this is that veins will be varied in size, since its possible that a seeder will move back to a spot they were already in. While this means the total number of that resource is a rough estimate, it also gives veins a more natural vibe. Like maybe there will be 8 if your lucky? but more likely close to 3-6 or somethin.

Lets try a few different configurations
![[Pasted image 20240929170416.png]]![[Pasted image 20240929170423.png]]




![[Pasted image 20240929170523.png]]![[Pasted image 20240929170530.png]]


![[Pasted image 20240929170619.png]]
![[Pasted image 20240929170630.png]]


![[Pasted image 20240929171040.png]]

![[Pasted image 20240929171052.png]]

How Fun!