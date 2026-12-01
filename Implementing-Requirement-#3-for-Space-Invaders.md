## Tyler Hawkesworth | 22500323

## Implementing Requirement #3 for Space Invaders

Requirement #3: The four green barriers should diminish every time they are shot by both the invaders and the defender/player.

My version of the requirement: Four equally spaced green barriers which all shrink and change colour when hit by the invaders and player bullets.

## My method of implementation:
1.	Created a module called barrier.py, making a class called Barrier, containing the barrier attributes and methods. (commit 674c0dc)
2.	Created a function in barrier.py called create_barriers, which creates the barriers and positions them. (commit 92bafbc)
3.	Connected barriers to main.py by first importing the create_barriers function to main.py, then creating a variable called green_barriers, storing the list returned by the function when it is called. (commit 49bb479)
4.	Made the four barriers appear on the screen by adding a for loop to main.py, made an item named barrier and drew that item onto the screen for every item in the green_barriers list. (commit 49bb479)
5.	Added player bullet collisions with the barriers by creating a variable in main.py called barrier_hit, containing the list of bullets that has hit the barrier. (commit 872a5c2)
6.	Wrote an if statement, diminishing the barrier by checking if the bullets in bullet_group hit a barrier, then the hit method is called from barrier.py. (commit: 872a5c2)
7.	Removed destroyed barriers by changing the barriers variable in barrier.py from a list into a sprite group, replacing barriers.append with barriers.add, adding one barrier to the sprite group. A sprite group was chosen as it allows kill() to remove one barrier from the sprite group, without removing the group and its other barriers. (commit eb02c3a)
8.	Added invader bullet collisions with the barriers by making another variable in the barrier loop called alien_barrier_hit, containing the list of bullets that has hit the barrier. A new list was added using alien_bullet_group as this sprite group contains the alien and boss bullets. The hit method is called from barrier.py if the bullets in alien_bullet_group hit a barrier. I chose to use two if statements to ensure the player and alien bullets can hit the barrier in the same frame and still produce the same amount of damage. (commit 2ae545a)
9.	Added comments to both python files to ensure I can easily read and navigate my code.
10.	The barriers successfully diminish, changing colour and reducing in size when hit, and are destroyed on the tenth hit – the requirement has been met.

Issue #2: I created an issue when the barriers appeared on screen, but the bullets passed through them, without the barriers diminishing. I made a checklist in the issue, which I checked off throughout the rest of the development of the game.

Pull request #3: I created a pull request when merging the “green-barriers” branch into the integration branch, my branch was merged successfully.
Pull request #9: I created another pull request when adding barrier tests to the Testing-Integration-Branch, this branch was successfully merged.

## Four equally spaced barriers:
 
To calculate the barrier width, I divided the screen width by 9, which gave me 66.7 (600/9=66.7). I had to make that number an integer so I rounded it down to 66, if I rounded it up then the barriers wouldn’t fit on screen. Then, to make the barriers rectangular I divided the barrier width by 2 which gave me 33. I created a variable in the “create_barriers” function called “gap”, then calculated the gap by subtracting the width of four barriers from the screen width, leaving five equally spaced gaps.

 Then, to ensure the barriers were equally spaced in the x position and in the correct position on the screen, I created a variable called offset_x which calculated the x value centre by adding all the gaps and barriers before the current barrier, plus half a barrier. Then to calculate the y value centre for the barriers, I created a barrier object and subtracted 200 from the screen height. Then I used “barriers.add(barrier)” to add the one barrier to the sprite group with .add, then I sent the sprite group back to main.py with “return barriers”.

## Barriers diminishing:

To ensure the barriers diminished, I first decided that I wanted the barriers to diminish by gradually changing colour and reducing in size when hit. I started by deciding how much I wanted the barrier size to reduce by each hit and what colours I wanted the barrier to change to. I decided that I wanted the barrier size to be 50% of the original barrier size by the ninth hit. Therefore, I created two attributes called “self.width” and ”self.height” in the “__init__” constructor method and decremented the height and width of the barriers by dividing the barrier height and width by 18 and using “-=” to reduce the height and width of the barriers by that amount after every bullet hit. I divided by 18 because then by the ninth hit the barriers would be 50% of their original size, before being destroyed by the tenth hit. 

I decided to change barrier colour every second bullet hit, so that it would not be changing colour constantly, therefore I chose five barrier colours in total. The five include light green (original colour), medium green, dark green, orange, and red. I changed barrier colour by making an “if”, “elif” statement, assigning a different colour to “self.colour” every time “self.health” decreased by two, using hex colours as it provides more variety; and eventually destroying the barriers on the tenth hit using “self.kill()”. I chose to diminish the barrier by decreasing barrier size and changing barrier colour because it enabled the player to gradually watch the barriers shrink, while still using them as cover, and the colour change indicates how many hits the barriers have left before being destroyed, helping the player know which barriers to use and which not to, improving the UI and UX.

## Testing:

Throughout the development of space invaders, I tested the game as I built my requirement. I did this by regularly running the game and checking for any syntax errors and any bugs in my code. One of the first tests I did was adding a print statement to the hit method, so when I first tested the method, I could visibly see the print statement that I created appear in the terminal, showing that the method worked correctly when the bullets hit the barriers.

Test 1: I discovered a bug when testing the integration of alien-types-and-speed, where the file had been named with two dots in “yellow..png”, therefore there was a traceback error. So, I ran “copy yellow..png yellow.png” to make an untracked copy of the file so the game would run, then ran the game again with “python main.py” where the game ran successfully. Then, once the fix was made to the file name, I ran “git pull” and “python main.py” again and the integration worked successfully. (failure test)

Test 2: When testing the integration of player-collisions (v2.0) into the Testing-Integration-Branch, I discovered another bug. This time, a file named heart.png was meant to be included in the code, however it was not committed and pushed to GitHub. Therefore, I made an untracked copy of “player.png” named “heart.png”, ran the game again and the temporary fix worked. I then deleted the stand-in image, messaged Salman who made the fix, tested the game again and it worked correctly. Screenshots are attached at the end of the testing section, showing the code used to test the game and the result of the game working on screen. (failure test)

Test 3: I also ran some automated tests at the end of development to ensure my green barriers fully met the requirement. I started by making a module named test_barrier.py, which I imported unittest, pygame and my Barrier class from my barrier.py module I created. Next, I created a class called TestBarrier, containing four methods that test my game requirement. The four test methods tested: barriers diminish after 1 shot by the required amount, barriers change colour after two shots to the required colour, barriers are half the size of the original barrier size after nine shots and still alive, and the barriers are destroyed after ten shots. When I first ran the tests, I came across a bug that was caused by “alive()” checking whether a sprite belongs to a group in the nine-shot test, without a group existing before the loop. Therefore, I added “group = pygame.sprite.Group(barrier)” before the loop, the same as in the ten-shot test. I ran the tests again, using the command “python -m unittest test_barrier.py”, and this time they all passed successfully with no errors, demonstrating that I have successfully met my requirement. (1 and 2 shot tests – normal) (9 and 10 shot tests – boundary)

Figure 1. Test 1 before the fix showing file error bug and the untracked copy being made.

<img width="802" height="219" alt="image" src="https://github.com/user-attachments/assets/d648d938-09b5-45e5-b553-c1255bec6c2e" />

Figure 2. Test 1 after the fix showing game running successfully.

<img width="559" height="310" alt="image" src="https://github.com/user-attachments/assets/cc80f295-df69-47ad-8982-0fbe0f8c2368" />

Figure 3. Test 1 after the fix showing live game state.

<img width="561" height="754" alt="image" src="https://github.com/user-attachments/assets/37bd4aa9-5ce5-4dd0-81e9-ff1fcedb0aa6" />

Figure 4. Test 2 before the fix showing second file error bug.

<img width="564" height="595" alt="image" src="https://github.com/user-attachments/assets/3ef8a0ee-4d68-4843-aad8-6daea5ad7bac" />

Figure 5. Test 2 before the fix showing the untracked copy being made.

<img width="566" height="681" alt="image" src="https://github.com/user-attachments/assets/94ec82f5-8c19-4280-8fcc-425bca68afdb" />

Figure 6. Test 2 after the fix showing the game running successfully.

<img width="570" height="316" alt="image" src="https://github.com/user-attachments/assets/715f7d93-c385-4805-9ffe-56591c0add67" />

Figure 7. Test 2 after the fix showing the live game state.

<img width="575" height="763" alt="image" src="https://github.com/user-attachments/assets/7fed6165-0a2a-4540-a98c-74a0c1bd85c7" />

Figure 8. Test 3 showing the imported modules and automated test.

<img width="813" height="644" alt="image" src="https://github.com/user-attachments/assets/8aa89318-5fc5-4512-8d15-eb050be2cf09" />

Figure 9. Test 3 showing the automated test and the test results. 

<img width="811" height="661" alt="image" src="https://github.com/user-attachments/assets/7627ab14-949f-4fbb-af4a-4e5e1bf58be0" />

