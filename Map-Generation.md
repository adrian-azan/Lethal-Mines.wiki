9/30/24

Looking to learn more about the map generators? Below I've got a bunch of examples and explanations on working with the generators and their properties.


# Basic Example
Lets start with making a square map.
![Pasted image 20240929152329](https://github.com/user-attachments/assets/a46a1f0c-0868-4d0c-89c3-7c40dabe2963)

Simple scenario, sides are all equal, very standard, very demure. Notice those black lines? squint and treat each of those tiny squares like a single block on the map.

Beneath those blocks is the floor. That big yellow square represents "North", its just on the +X part of the world axis.
![Pasted image 20240929154814](https://github.com/user-attachments/assets/fee7a0dd-f4c1-46b1-b143-a7a9a21a3db6)


How am I populating the map? well lets take a look at our generators parameters.

![Pasted image 20240929160717](https://github.com/user-attachments/assets/1b57072d-e315-4c1b-a447-0e1d6417ca24)

I'm not explaining the game of life alogrithm here, but its using that. By setting the initial noise to either 1 or 0, I can completely fill or empty the map. Lets set it to something reasonable to start.


![Pasted image 20240929160805](https://github.com/user-attachments/assets/8f69bcec-3ffc-4d62-be37-ef56debe9f89)
![Pasted image 20240929160814](https://github.com/user-attachments/assets/69352811-fec9-40da-9b71-005efb851a78)

OK, 50% noise. every block gets a coin toss if its either air or dirt.


Lets try 20%
![Pasted image 20240929160939](https://github.com/user-attachments/assets/ea9835fb-e3e3-4244-b6ff-9f938ed7b3f4)
![Pasted image 20240929160947](https://github.com/user-attachments/assets/9b84e083-facb-4264-8cd7-14492c74c05a)
Killer, looks like the most complicated game of tetris 


Lets bump the noise back up and then crank up the generation limit

# Mixed Noise & Generation Examples

.8 Noise; Gen 0
![Pasted image 20240929161338](https://github.com/user-attachments/assets/216b85cc-e8eb-4ffa-8441-e26820ee1077)

.8 Noise; Gen 1
![Pasted image 20240929161423](https://github.com/user-attachments/assets/fe9c7870-c24c-48a2-99ab-99c01dccd2af)


.8 Noise Gen 2
![Pasted image 20240929161549](https://github.com/user-attachments/assets/fc773406-d4b3-4d64-99fc-ea17a93c8000)


.8 Noise; Gen 3
![Pasted image 20240929161643](https://github.com/user-attachments/assets/27135319-6971-45a9-9e69-8b482736c133)

.8 Noise; Gen 4
![Pasted image 20240929161722](https://github.com/user-attachments/assets/fc548cd9-e7e4-44ff-af31-9159a45cc4e1)


.8 Noise; Gen 7
![Pasted image 20240929161957](https://github.com/user-attachments/assets/805a16b2-e998-4e4a-98af-6593cf54f65d)

oooh, secret dinosaur head in the top left corner. I kind of view the map generations as looking like gas bubbles. The more generations that go by, the kind of bigger the gas bubbles get. On god, been writing this for a bit now and I've yet to try inversing the air and dirt to see a difference.


Inverse; .8 Noise; Gen 7
![Pasted image 20240929212915](https://github.com/user-attachments/assets/94c49ac6-f148-4d3a-92f1-db96349bb63e)



Inverse; .8 Noise; Gen 4
![Pasted image 20240929213037](https://github.com/user-attachments/assets/ea8669c6-9606-4400-9984-a1301012b950)


Inverse; .8 Noise; Gen 3
![Pasted image 20240929213110](https://github.com/user-attachments/assets/2ad5a57f-3b91-48e5-939c-e379d8727352)


Inverse; .8 Noise; Gen 2
![Pasted image 20240929213140](https://github.com/user-attachments/assets/49dbffeb-7874-4e75-b882-af7c2859018f)


Inverse; .8 Noise; Gen 1
![Pasted image 20240929213219](https://github.com/user-attachments/assets/9d11e3dd-dfdc-447f-afe2-4c9b1e06f027)

I dooooont think I can really describe it, but i like the inverse better generally?? I'd like mining to be secondary from general exploration and combat. so the more open looking maps in inverse generation 3&4 seem like better maps for running around in. Ill make note, but honestly this inverse part i've literally only just done so the rest is gonna be closer to the one of the first in gen3-7


"Big deal" I hear you say. "bunch of green dots (and some yellow but pretend you didnt see that!) in a square, whateeeeever." Well lets add somethin neeew

# Layers and Non-Dirt
I want to steal Core keepers very nice, very simple, consistent, circular dungeon tier system. Where the further you get from the center, the more difficult and dangerous the environment becomes. Here's an example map
![Pasted image 20240929215018](https://github.com/user-attachments/assets/4a729fce-e16a-413f-94b2-5c856bc18e3f)

fuck thats actually really cool. Lets give that a go


![Pasted image 20240929152532](https://github.com/user-attachments/assets/15349ecf-0ea5-4701-9b38-00b77f9d3a1f)

im a god

So since this is ultimately a PvP and not a PvE, I needed players to need to head towards a singluar point instead of always exploring out. Like a storm cloud in fortnight. So when I first implemented these layers a while ago (when first adding new blocks), I had it pretty hard coded. Find the center, a block less then 10 blocks from center was stone, then clay, then dirt. But I wanted/need this to be more flexible, so ive implemented that


![Pasted image 20240929152654](https://github.com/user-attachments/assets/dc5004c6-da73-41da-9074-9cc8aebf70f5)
![Pasted image 20240929163155](https://github.com/user-attachments/assets/3288cd2f-c05d-40c6-bdac-4d4bb4b9d3dd)

with my options here I can control the size of this inner zone


![Pasted image 20240929152824](https://github.com/user-attachments/assets/29522bef-1980-4042-aa34-fecf8b30f0ec)
![Pasted image 20240929163217](https://github.com/user-attachments/assets/335793c7-c718-4c0c-861f-7604751cc09d)


I can control the placement

![Pasted image 20240929154404](https://github.com/user-attachments/assets/d7f1f2ae-f2c0-4ca1-b3fc-32b0a4126598)
![Pasted image 20240929154413](https://github.com/user-attachments/assets/f670f7c8-91bd-4c73-893f-b6fe19a4a57c)






![Pasted image 20240929154636](https://github.com/user-attachments/assets/a3e885a8-5fd5-427e-8d56-efb5f152fed3)
![Pasted image 20240929154649](https://github.com/user-attachments/assets/25d7ac36-4dfe-49a7-98ca-5eaf235c16c5)

And why exactly do I need this? Well I'd like there to be varying map sizes, various endgame objectives, and since this is a PvP I'd like to mirror the map on either axis to provide equal opportunity for each player. And by being able to move this core I can get some interesting lookin maps.

## Mirroring
Mirror on X
![Pasted image 20240929200801](https://github.com/user-attachments/assets/c52706cd-edc1-44bc-b5cd-59805d80c289)


Mirror on Y
![Pasted image 20240929200858](https://github.com/user-attachments/assets/0cea8ecb-7f11-411f-9f89-dc5b8d3f4541)


Mirror Both
![Pasted image 20240929200938](https://github.com/user-attachments/assets/73a9d2d2-af8d-443e-9688-ab9031f52ef6)


Mirror Both Center
![Pasted image 20240929203716](https://github.com/user-attachments/assets/b8cdf5c1-ea30-464d-9bda-d01b2ced2933)



Fantastic. One TODO for the future might be to control the ratio on how much of each layer should exist, but I'll save that for later/when I want to add more then just these two starter layers




# Resources
![Pasted image 20240929164603](https://github.com/user-attachments/assets/c3da4dd9-8cdc-4d7b-9ccc-a645319fb233)
Alrighty, so we've got the map, the cores, now what should the players be doing? We need to pepper some resources around the map for players to mine up. So far I've added coal. I decided to use a simple "Hulk" strategy for laying down resources. 
What does that mean? Well imagine a map like above has been created, a little lad is placed randomly within the bounds of the map. I refer to these lads as ResourceSeeders. Once placed, they will pick a random direction to move in, and move to that spot. Any cell that the resourceSeeder has been in will be considered that seeders resource when the map is actually instantiated. Here's an example below.

![Pasted image 20240929170131](https://github.com/user-attachments/assets/7a25d9a0-5ac2-4acc-a6be-dfcebd1305ce)
![Pasted image 20240929170200](https://github.com/user-attachments/assets/ef71636e-ff37-42c2-ad4e-9a8056857b0f)
The resource being sewn is Coal, its rarity is 5% (meaning about 5% of the map should be coal), and the energy/veinSize is 8 blocks. So a resource seeder is given an x/y coordinate, and will move in a random direction 8 times. 

So a few advantages of this is that veins will be varied in size, since its possible that a seeder will move back to a spot they were already in. While this means the total number of that resource is a rough estimate, it also gives veins a more natural vibe. Like maybe there will be 8 if your lucky? but more likely close to 3-6 or somethin.

Lets try a few different configurations
![Pasted image 20240929170416](https://github.com/user-attachments/assets/c194ca56-404c-4b55-ac52-8e5ed453cbeb)
![Pasted image 20240929170423](https://github.com/user-attachments/assets/d84da48e-af03-4314-b3a7-12c2503a9ed8)



![Pasted image 20240929170523](https://github.com/user-attachments/assets/ff2e538f-289f-4fa2-b27c-29ae54f5f902)
![Pasted image 20240929170530](https://github.com/user-attachments/assets/d20a13f9-0c7c-4cc5-b8bf-6f1fc7af5ec6)


![Pasted image 20240929170619](https://github.com/user-attachments/assets/dff82acc-70db-48b2-a7fe-86ec6088e14e)
![Pasted image 20240929170630](https://github.com/user-attachments/assets/70fa3427-2b45-41f3-90f7-f229a1735aba)


![Pasted image 20240929171040](https://github.com/user-attachments/assets/0c08de23-79c4-48f5-a63a-90a963b6deb7)
![Pasted image 20240929171052](https://github.com/user-attachments/assets/44599ddf-3f43-4ea7-bca4-984bd57e6310)

How Fun!