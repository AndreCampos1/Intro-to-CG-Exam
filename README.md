# Intro to CG Exam

First push

I added the block layout and the water shader of the scene from the game Rocket Knight Adventures. 

<img width="628" height="285" alt="image" src="https://github.com/user-attachments/assets/c53c958a-115f-458a-82a6-54e12c44110f" />
<img width="481" height="248" alt="image" src="https://github.com/user-attachments/assets/bbbad1c9-8179-4a7f-9034-805b528d6b80" />

The water shader works by using the scrolling texture and vertex position in  order to give it the waterfall effect for the player while the battle is happening. I did the moving vertex part first by using time to move the texture, then split its x, y or z position depending on the direction of the displacement. Then I added it back into the object position. Allowing it to move around while the scene plays. I then used the exact noise for the vertex and gave it into one color and also into one minus multiplied by another colour. SO that I can change the black and white part of the moving water. I also gave the ability to control the vector direction and speed of the water with the tilling offset and time node.
<img width="1280" height="631" alt="image" src="https://github.com/user-attachments/assets/edb958c7-a2d0-4fae-b784-2621242bf44c" />


Second Push

Fided models a little bit and added a hologram shader. The hologram shader is meant to be the bullets of the boss, since he is in a tank. The hologram helps since they are somewhat brightly colored and also flash alot, which makes the player to notice them better when playing the game, especially with the moving waterfall in the back.

<img width="1280" height="692" alt="image" src="https://github.com/user-attachments/assets/c08d09e4-8e03-447e-9dff-77918738fd11" />


The hologram works by grabbing the y from the UV and then pushing it through a sin (making it move in and out), step (making it on and off instead of a gradient), and multiplying it by a color and controller for customization. Before feeding it into the texture, I split it just like the waterfall, one is multiplied by one color, while the other goes through a one minus and is multiplied with a different colour. Then both are added together in order to give it that customization.
<img width="1280" height="653" alt="image" src="https://github.com/user-attachments/assets/5a65060a-58ec-4eb1-a782-9e9007901b6f" />
