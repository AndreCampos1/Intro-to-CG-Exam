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


Third Wave
Added Tank armour and move bullets to look like the bosses bullets instead of the player since I missunderstood the information and thought the player shot bullets, but in reality he doesnt. I also changed some of the setting for the bullets so they have more frequency, and also glow when they are highlighted by the wave. I did this by just multiplying the white of the fresnel with a float that I called fresnel strength so I can give it so much brightness that it starts to glow, and it works. 
<img width="1280" height="653" alt="image" src="https://github.com/user-attachments/assets/8ac1d1a3-0a29-48f5-bccf-8c16f188c455" />
<img width="752" height="319" alt="image" src="https://github.com/user-attachments/assets/a9d8e4a1-5f2a-45ac-8142-78af4bb2ba26" />


I made the first shader that wasnt explained in the exam. This one represents the first section of the class where we learned about tiling/offset with the ability of multiplying with tint and also giving the shader the normal and metallic by changing it from unlit, to lit shader.  I then gave each of them a texture that can be changed so that I use the texutre I crabbed online with its diffuse, displacement, and mettalic map. Just like we learned about in 
<img width="1280" height="663" alt="image" src="https://github.com/user-attachments/assets/f72f0209-4c02-4551-84aa-53c4b9076e80" />

Link to Metal I got online for normals and diffuse: https://ambientcg.com/view?id=Metal055A
<img width="1024" height="1024" alt="Metal055A_1K-JPG_Displacement" src="https://github.com/user-attachments/assets/f410e16a-9cae-466e-8216-dd3061ff797a" />
<img width="1024" height="1024" alt="Metal055A_1K-JPG_Color" src="https://github.com/user-attachments/assets/b0963078-52ee-4083-a9dc-1084504f0a1b" />
<img width="1024" height="1024" alt="Metal055A_1K-JPG_Metalness" src="https://github.com/user-attachments/assets/debecc6b-d151-4fc5-b31c-1340cfe61e2a" />


Finally, I gave the last push, which is where I added reflections to the metal shader and made a simple outlined shader. The outline shader isn't an insane shader, mostly because I forgot how to actually make one in the shader graph, so I simply duplicated the bridge and gave it an inverse on its faces and a colour. That's all. We did learn about this in the second half of the class, so I guess it counts. I was trying to figure out how to make a toon shader, but I couldn't make the mainlightdata file that we did. So I just did this.
<img width="605" height="303" alt="image" src="https://github.com/user-attachments/assets/119dacb5-803c-43c7-be81-efb3c1044e40" />
I gave the tank a reflection since our class was taught about reflection in the first section of the course. Plus, the metallicness makes the tank even more realistic. Giving it this awesome look to the tank and armour of the main character.
<img width="1280" height="655" alt="image" src="https://github.com/user-attachments/assets/f8c27252-c4c5-46f4-bc3d-aa5f7c012e19" />

<img width="517" height="311" alt="image" src="https://github.com/user-attachments/assets/420f80a0-afdd-4390-ba1b-ca763098930a" />

<img width="547" height="216" alt="image" src="https://github.com/user-attachments/assets/d6cc05e9-0678-46a2-8b89-f68ec6782220" />
<img width="1273" height="698" alt="image" src="https://github.com/user-attachments/assets/ff4f61c8-6de5-4f2f-9c82-efca404ce268" />
For the bridge part, I just stretched a noise with its tiling and multiplied it by a color. Left the black since the wood has black streaks along it. Giving the bridge that wooden vibe plus its cool outline that makes it pop.
<img width="1280" height="656" alt="image" src="https://github.com/user-attachments/assets/da717eea-4776-44e7-b918-385180540eba" />




