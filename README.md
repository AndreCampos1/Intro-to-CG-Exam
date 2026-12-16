# Intro to CG Exam

First push

I added the block layout and the water shader of the scene from the game Rocket Knight Adventures. 

<img width="628" height="285" alt="image" src="https://github.com/user-attachments/assets/c53c958a-115f-458a-82a6-54e12c44110f" />
<img width="481" height="248" alt="image" src="https://github.com/user-attachments/assets/bbbad1c9-8179-4a7f-9034-805b528d6b80" />

The water shader works by using the scrolling texture and vertex position in  order to give it the water fall effectr fro the player while the battle is happening. I did the moving vertice part first by using time to move the texture, then split its x y or z position depending on the direction of the displacement. Then I added it back into the object position. Allowing it to move around while the scene plays. I then used the exact noise for the vetice and gave it into one color and also into one minus multiplied by anohter color. SO that I can change the black and white part of the moving watter. I also gave the ability to control the vector direction and speed of the water with the tilling offset and time node.
<img width="1280" height="631" alt="image" src="https://github.com/user-attachments/assets/edb958c7-a2d0-4fae-b784-2621242bf44c" />

