
# ### Naji Afghan 22511440

This Wiki is to serve as documentation for implementing Requirement #1 which requires the following: 

1. Include 3 types of Aliens that move side to side. 
2. Aliens fire at the player at random. 
3. Speed of Aliens movement should increase as they are reduced in number from being shot. 

Now the implementation of our space invaders game may differ from the original but our solutions still meets the requirements set out in the assignment brief. 

I created a separate branch for implementing my requirements to then be integrated with my other teammates. 
To start off with I had a base game of space invaders made by my teammate Salman from foundation year. The game only had 1 type of Alien so I designed 2 more Alien types using [Piskel](https://www.piskelapp.com/), a website that allowed me to draw pixel art for the 2 other Aliens. I added these new image files into the repository. 

<img width="322" height="272" alt="image" src="https://github.com/user-attachments/assets/017c3953-2f9c-4e72-a9e5-35056003c261" />                                         
<img width="247" height="160" alt="image" src="https://github.com/user-attachments/assets/3f03d7e7-0659-4af0-a11a-92411df03a02" />

I added these 2 extra Aliens into my code, resized them (Commit 5a54416, October 13). I renamed the original alien so that the names had the same format (reg, green, yellow) (Commit e968b37, October 13). 

I then edited the Alien class by modifying the __init__ constructor to accept a new parameter "alien_type" which is based on an integer (0, 1 or 2) and each alien_type given a specific integer is tied to the images I created for the other Aliens. This creates a formation organised in a way where each Alien type has its own row, so a wave of Aliens consisting of 3 rows by using nested for loops in "create_aliens" that creates the grid or wave of aliens. I also implemented a direction variable so the entire wave moves in sync right and left, I implemented a speed variable so that I can change this variable to increase the speed to fulfill one of the requirements (Commit 5d70c23, October 20).

<img width="542" height="540" alt="image" src="https://github.com/user-attachments/assets/57d1e029-37ec-4950-8402-6f4230cb033a" />

### Using Pygame groups

I used a Pygame group called "alien_group" that acts like a list of objects which I can iterate through to update its positions and check for collisions. 

### List comprehensions

Instead of creating a multi line for loop with if statements I created temporary lists (red, greens, yellows) containing only the specific types of aliens currently alive. 

<img width="586" height="241" alt="image" src="https://github.com/user-attachments/assets/d6f31f2c-04ff-4f34-af53-17c8eb323114" />

### Bugs and Errors during development

Along my journey of making the game, I tested my code on VScode to see if it worked and I would regularly hit bugs. For example, I realised old lines code for movement from the base game was causing my game to crash (Commit 543e5d7, October 20). 

<img width="580" height="655" alt="image" src="https://github.com/user-attachments/assets/f1c803c3-a9d9-4cde-ab93-63c3816478a3" />

Another bug that kept crashing my game was more lines of old code in the Alien class specifically relating to the update functions for Alien and AlienBullet classes. (Commit 4259377, November 2).  

<img width="572" height="732" alt="image" src="https://github.com/user-attachments/assets/be0f1241-a130-47d6-a1a2-f94b797082ab" />

### Moving wave of aliens side to side horizontally

As I was testing the game I realised the wave of aliens weren't moving side to side at the top and instead would entirely disappear when continuously moving to the right and out of the screen. So I implemented a series of conditionals to allow for the aliens to move side to side once they hit the edge of the screen. (Commit c278764, November 3). 

I used a box collision check where the alien images are boxes and if they hit against the edges of the screen. 

<img width="700" height="720" alt="image" src="https://github.com/user-attachments/assets/7560685b-24f8-4d90-a1c8-4123f836e67e" />

### Increasing difficulty by adding more projectiles that spread out like shotgun spread.  

I wanted red aliens to fire single projectiles, green aliens to shoot 2 projectiles and yellow aliens shooting 4 projectiles. The reason why I chose this was to make it extra challenging and engaging for the player as opposed to the normal single projectile being randomly fired by any alien. (Commit 4985d9f, November 3). The way I implemented this is by expanding the AlienBullet Class to accept speed_y and speed_x instead of just speed, this allows standard straight down projectiles and diagonal projectiles to create the spread shot patterns.

I used iteration for logic where I loop through a tuple of values to create multiple projectiles and spreading them 

<img width="607" height="642" alt="image" src="https://github.com/user-attachments/assets/f176e295-2dbb-47b8-8575-609732a0af97" />

### Adding arrows as extra controls

I decided to add arrows as controls so that players who prefer using arrows like myself can play without having to use WASD. Just provides the user with some personal preference over controls.

<img width="710" height="292" alt="image" src="https://github.com/user-attachments/assets/6da4b56a-6976-4d0f-87dc-184a1376a3f9" />

### Speedup mechanic

Added variables and a conditional statement that would increase the speed of the alien wave as aliens die.

<img width="566" height="112" alt="image" src="https://github.com/user-attachments/assets/75628563-14b1-4b7d-97e4-ff941912c4f0" />

In the end when I was happy with my results, I managed the pull and merge requests from my teammates and we merged our solutions into a separate branch. 






