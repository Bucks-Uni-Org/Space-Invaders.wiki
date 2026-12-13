## Requirements:

- The Player should be able to shoot multiple bullets continuously.
- Implement collision detection so that invaders are destroyed when successfully shot by the player
- The player loses a life and respawns (Until out of lives) when shot by an invader.

## Progression:

I started by using my own codebase from the previous assignment. The old codebase had the main parts of the game working but was not anywhere near polished. So I started by changing how the lives worked.

Previously:

<img width="62" height="58" alt="Screenshot 2026-11-26 101520" src="https://github.com/user-attachments/assets/d0171a34-74a9-4f58-8aa6-92d632d816f8" />


Shows a health bar underneath player that moved around with the players movements, which could become distracting especially when you want to focus

Updated:

<img width="43" height="39" alt="Screenshot 2026-11-26 102034" src="https://github.com/user-attachments/assets/b81d5026-ed72-491a-ad73-497f0cc778cc" />
<img width="104" height="23" alt="Screenshot 2026-11-26 102051" src="https://github.com/user-attachments/assets/52558550-55b1-446d-8134-c6e0df31d077" />

The updated version has changed from the health bar to the hearts, this gives the game a more classic look along with also being at the top of the screen.

The player sprite is now clean, with nothing attached to it.

Overall this update gave the game a small but clean retro look.

### Next Update:

Added respawn at start point after the player gets hit, This is better for the functionality of the game. Along with the respawn I added an invincibility ring around the player after he gets hit. This is because as the bullets are shot at random, there is a chance for the player to get hit even if staying still.

## Testing-

For my game testing I used pytest automation.

I setup my tests with 3 points: Arrange, Act, Assert. Then I added:

```python

if __name__ == "__main__":
```

I used this method so that my game does not get stuck in the ‘’while run:’’ loop. Just stops the game from launching when running tests.

I created test_game.py to store all the code for pytest. Then I created 12 Tests(Shown as 13 when run) to run in 3 different categories:

- Normal
- Boundary
- Failure

12 Tests Breakdown:

Normal
1. space button fires a bullet
2. holding space button fires several bullets
3. bullet kills alien it hits
4. alien bullet hit costs 1 life
5. player respawns at start position

Boundary
1. cannot shoot again before cooldown
2. invincibility lasts for exactly 2 seconds
3. player cannot leave screen boundary
4. losing last life results in game over

Failure
1. alien bullet that misses player does not cost a life
2. getting hit while invincible does not cost a life
3. player bullet that misses kills no alien

The result shows 13 tests because the screen boundary tests run each side separately(left and right), This is better in testing as it shows which of the side is broken and allows a faster fix if needed.

<img width="803" height="231" alt="Passed Test" src="https://github.com/user-attachments/assets/3cebdb7b-bb35-4e3f-8250-2da116ec87b4" />
<img width="724" height="414" alt="Failed Test" src="https://github.com/user-attachments/assets/99079be8-014b-4b2e-9f20-dae914655bf5" />


For the failed test, I purposely broke the code to check that the test would catch it, which proved the tests were working as intended.

### Shooting-

Continuous shooting was working well in the base code therefore I have continued using it with the new code as it adapted well. When I press space a new bullet object is made from the bullet class and added to a sprite group called bullet_group. The Issue was that the player could fire too many bullets too fast, but I implemented a 400ms cooldown to limit the fire rate so it isn’t spammable. The bullets then delete themselves once they go off the top of the screen.

<img width="281" height="169" alt="3" src="https://github.com/user-attachments/assets/1440a52e-5ab0-468d-823d-98357109dd7a" />
<img width="111" height="53" alt="1" src="https://github.com/user-attachments/assets/183062d5-2276-49fc-ad2e-09a4716b8ad4" />
<img width="292" height="74" alt="2" src="https://github.com/user-attachments/assets/f664c749-62f9-4fb8-aab3-a577ae44f31a" />


### Collision Detection-

Collisions were also already implemented in the base code, I had already made every sprite have a rect, which works like a hitbox, and pygame.sprite.spritecollide() checks whether two rects touch.

- If my bullet hits an alien, they both disappear.
- If my bullet hits the boss, it loses 1HP
- if an alien’s bullet hits me, I lose a life and go back to the start.

<img width="302" height="92" alt="4" src="https://github.com/user-attachments/assets/ab0cd596-02d8-4c60-b74e-48356b28eaeb" />
<img width="302" height="61" alt="5" src="https://github.com/user-attachments/assets/2b0344f9-d165-4476-8ab9-60ea489c3fb3" />


### Integration:

At the start of the project we all worked in our own separate branches, Once we all finished our parts we started merging. Naji and Tyler did the first merge and it worked well.

When I tried to merge my branch, GitHub showed merge conflicts. We had all edited some of the same classes, so GitHub couldn’t auto merge. I tried to resolve the issues in the GitHub web editor, but with so many conflicts across the classes it got confusing and kept breaking the code. So I resolved the issues manually, working section by section. After that, the code merged and after testing it was working great.

### Reflection

Overall the project was great. Building on my previous codebase meant the core features were already working, so I could spend more time polishing the game. Swapping the health bar for hearts also gave the game a cleaner, retro feel.

Learning pytest was new for me, so it had a bit of a learning curve but once I understood it, it changed the whole testing process, allowing me to focus on the game, and run tests easily after each change, saving time.

Integration was the hardest part. Because I merged all the changes at the end, this resulted in a lot of merge conflicts. Resolving them manually worked, but overall took longer than it should have. Next time I’d merge smaller changes more often and set up tests earlier, so the problems get caught straight away.

### Future Improvements:

- 2 Player Mode
- Waves of aliens
- Multiple levels of bosses
- Endless Mode