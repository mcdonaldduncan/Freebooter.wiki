# Major Contribution (10/21/22)
My biggest contribution to this release was my work on the User Interface. I designed and programmed most of the functionality while working with our programmer on features that would help me best communicate information to the player. 

# Healthbar
 [![YouTube thumbnail](https://yt-embed.herokuapp.com/embed?v=6BD-5Ra00Pg)](https://youtu.be/6BD-5Ra00Pg)

Making sure the player understood they had limited health and also saw it go up or down in real time was a top priority for the UI. I designed it to be visible to the player and made a simple script that got the players health from the player script. Using that information, I'm able to get the ticking down effect seen in game. 

# Gun Reticles
At this point in the game we have three distinct guns. A handgun, a shotgun, and an assault rifle. I created a reticle for each one. My goal was to make them visually distinct while also conveying the weapons functionality through the design. 

### Handgun
![image](https://user-images.githubusercontent.com/82006286/198515005-174e2e0a-4f23-463b-8a9b-a8c8f0494342.png)

The handgun is a precise weapon so I made two lines cross in the middle, forming a small X. 

### Assault Rifle
![image](https://user-images.githubusercontent.com/82006286/198515917-c775a6f0-32d2-4f70-9be6-91c1e5ca871e.png)

The assault rifle is a automatic weapon capable of high precision. As a result I made a dot that is framed by four directional lines. The spacing between them shows the possibility of bullet spread. 

### Shotgun
![image](https://user-images.githubusercontent.com/82006286/198516834-499e0dbd-12ed-4e3a-b199-5a7702f9fdbd.png)

The shotgun has the largest spread out of the three weapons. This is reflected by the large spacing between the dot and lines. I also designed it to give the player an idea of the shape of the bullet spread.

# Reload Prompt
 [![YouTube thumbnail](https://yt-embed.herokuapp.com/embed?v=QcQH06EbAF0)](https://youtu.be/QcQH06EbAF0)

At first I didn't think to add this, but some people on the team weren't aware we had a reload mechanic. As a result, I created a script that checked the players ammo for their current gun. If it is at 25% or less, the player will be prompted to reload. 



