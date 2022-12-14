## Final Assignment

Submit your builds [HERE](https://drive.google.com/drive/folders/1Q7Us3sUhsT94u_gdLlZ9rTVr0ERXWt69?usp=sharing)

## WEEK 11 ASSIGNMENT

Create a musical loops around 20-30 seconds to accompany the box art of your choosing from [this folder](https://drive.google.com/drive/folders/18Dg01RXnMpTBQSIqs1-Ksu_HQIbqKrIz?usp=share_link).

Submit your loop [HERE](https://drive.google.com/drive/folders/104-0FzEAFagTDQYIxMdlOg8O0Qb1eGgY?usp=share_link). IMPORTANT: DO NOT INDICATE WHAT GAME YOU MADE THE LOOP FOR IN THE SUBMISSION. We're going to do that part in class.

For the music loop, you can construct a loop by putting together individual chunks. You can find loop resources [here](https://drive.google.com/drive/u/1/folders/0B5Hp6XEIB3GiSURuMVhSNFgxT0U?resourcekey=0-RYfZdF69zz12Q3RQkp_Uzw). You can also compose your own music if you want! 

Make sure that the track loops! This means that it should not sound like it ends. 

Focus on having:
 - A strong melody
 - A harmony
 - A rhythm

For the final, submit your slides for presentation [here](https://drive.google.com/drive/folders/1QYFavJhG1Fh_zrux0KP5wMPCkUUvnNuS?usp=share_link). 

## WEEK 10 ASSIGNMENT

### Favorite Song

Bring in your favorite song (Link to video, Spotify, or actual sound file)

### Final Assignment

We're starting work on the final for the class. For next week, I would like for you to create a short slideshow detailing what you plan to do for your final. Please include:

- The game's primary mechanic
- The atmosphere(s) you are looking to capture
- The feelings you're trying to convey and/or have the player feel
- Whether you're using middleware (FMOD) or not

(OPTIONAL) If you began working on it, showcase some of the work you have done. 

### Examples of audio only games
- [Deep Sea by Robin Arnott](https://vimeo.com/17299509)
- [Papa Sangre](https://www.youtube.com/watch?v=jxXwotksBdM)
- [Nightjar](https://www.youtube.com/watch?v=zeBFCQ-aBds)
- [Blind Drive](https://store.steampowered.com/app/1300600/Blind_Drive/)
- [AudioGames.net](https://audiogames.net/list-games/)
- [Audio Game Jam](https://itch.io/jam/agjam)

## WEEK 8 ASSIGNMENT

Just like the 2D game reskin, you need to make the audio for this game from the ground up. You can get the game [here](https://drive.google.com/drive/folders/1TxmH1LQD4V72g0T8fiVd7EkclnK0nYnC?usp=sharing).

You shouldn't need to do any scripting in Unity for this assignment, and nearly all of your changes will be in the FMOD Project. However, you are welcome to make code modifications that affect sound if you wish.

You can use whatever assets you which (synthesized, recorded, or taken from a sample library) but I would keep a few things in mind:

* You can now do a lot of layering and envelope manipulation directly in FMOD, so you might not need to work as much in Reaper. However, the best sound design makes use of layering and FX to acheieve the aesthetic goals of the project, and sometimes it's more practical to "bake" this into the sound assets.
* Ambience is hard to get right! We'll go over a few tools, but take some time to position emitters, find sound effects, and experiment with things like the scatterer instrument in order to make a compelling spatial environment
* Feel free to lean into a more abstract sound design, but think about characters! What can you do to make a unique player character and pet sounds?

As with the previous assignments, aim for

* clarity of actions (can I tell what's going on based on sound?)
* consistency (do the sounds work well with other sounds, and match the visuals and animations?)
and, most importantly,
* a sense of style/aesthetics (are the sounds augmenting the game in a way that gives it life and character?).

When finished, create your builds and upload them [HERE](https://drive.google.com/drive/folders/1TxmH1LQD4V72g0T8fiVd7EkclnK0nYnC?usp=sharing).

WASD to move.
Space to jump.
Hold shift to become strong.
Mouse movement moves right arm.
Left click to pick up and release objects (you can throw!)
Hold right click and move mouse to adjust camera.


Notes
- Notes of audio to update can be found in the files notes.md
- To play on your own, there's a 'host' button at the bottom of the screen. 
- Open the class SpawnPet.cs and comment out CmdSpawn in Start(). (This is one thing that's changed and not working after an updated)
- If it freezes right after hitting Play in Unity, unpause it. Or you can turn off Error Pause in the console (Second thing I'm trying to figure out what changed)
- You can also see a list of Audio Sources that need updates in the FMOD Wizard. 

## WEEK 7 ASSIGNMENT

### 2D reskin part 2

Due Wednesday October 26th

Your creative director applauds your efforts, but wants to go in a different direction for the audio design.  

You've been assigned a unique audio limitation for this assignment. Those can be found [HERE](https://drive.google.com/file/d/139LwkgutjTV2MdC-uH-fLbA8EO0y5XnL/view?usp=sharing)

Unless otherwise specified, you can do whatever you want with your samples or recordings, but you cannot use audio from anywhere else!

When you're done, please [UPLOAD YOUR BUILDS HERE](https://drive.google.com/drive/folders/1zHsE_kOxugqTz6xH_KfNEPb0nu3J5Ozb?usp=sharing)

## WEEK 6 ASSIGNMENT

### 2D reskin part 1

Part A: You will be given a feature-complete 2D game that’s completely silent.  It’s up to you to provide audio for each of the actions in the game, as well as environmental ambience (you may also create music for the game, but this is not required).  You may alter the code as you wish if it helps you achieve your vision for the game audio, but no scripting is required for this assignment.


Build to Mac **and** Windows. The .zip folder file name should be: **{YOUR NAME}-BLOCKDOG**.
Upload [HERE](https://drive.google.com/drive/folders/10hP6CGboM-goaIYz-UpQSMIcQztiZ7yI?usp=sharing).


Gabe Cuzzillo's game "Block Dog" is silent.  Clone this repo, open BlockDog in Unity Hub, and give it sound!

If you need a Unity refresher, are new to the program, or just need a written refence on what to do, you can find a write up [HERE](https://docs.google.com/document/d/1Iy4nT3MbeoLoDfEP5K5wEiEsUHY7wQRriO0M3FbfPro/edit?usp=sharing)

You should be working in the Scene called "Block Dog", on the Prefab called "AudioDirector."  Your work begins at the header **Start Editing Stuff Here**. The minimum is to create **12** assets for the game.  2 of these are loops - the Danger Loop and the Background Music (which could also be background ambience, if you prefer)

You can use:
* Whatever you find on the internet, or in the Audio for Digital Games Library.
* Anything using synthesis, if you wish.
* Any effects, including vst plugins that you find on the internet.  For example, [this](https://glitchmachines.com/products/fracture/) is a free one that was used a lot on the game Prey, and can mangle sounds into something completely different!
* Anything you record.

You are free to make any code modifications, as long as they only affect the audio

Things to avoid:
* Any Un-modified samples. You need to modify the sounds from freesound or the library in some way (changing pitch, layering, stretching, adding effects, etc).
* Repeating sounds for different actions (for example, using the same sound for "jump" as for "throw").  Try to re-use *portions* of a sound in other sounds.  
* Sounds that start "late" - your sounds should have little to no silence (0.01 seconds max) at the beginning.
* Sounds that end "early" - your sounds should always fade to silence.  
* Clicks/Pops in your loops

Aim for
* Clarity of actions (can I tell what's going on based on sound?)
* Consistency (does the sound seem to match with the visuals and animations?)
and, most importantly,
* A sense of style/aesthetics (are the sounds augmenting the game in a way that gives it life and character?).

## WEEK 5 ASSIGNMENT

**Listening**
Maryanne Amacher - [Sound Characters](https://www.youtube.com/watch?v=rtmv6LxNJqs)

**Audio-Visual Synchrony**
This week you'll be working with some longer and more complex clips of gameplay footage (20-30 seconds), and now you can use any technique at your disposal to re-create the sound.

**[Here is the folder to pick clips from](https://drive.google.com/drive/folders/1AARHsyFaH4-L9sVwKHSFfT6IcBHH5Kpm?usp=sharing)**

Some tips:

* The scenes may feel a bit overwhelming, so do some planning to break the scene down into actions (moments on the timeline) and layers (ambience, player actions, non-player actions, UI, etc).
* You may run into issues with mixing, as there is a lot happening on the screen and it can't all be at the same volume.  Make use of compression, side chaining, EQ, and panning to give enough "space" for the most important parts of the action.
* You're now responsible for everything in the scene! That does NOT mean that every little particle needs to have a sound, but it DOES mean that you should be intentional about what is making noise and what is not. Great sound design is all about the details.

As before, render out a video and **[Upload your scene redesigns here](https://drive.google.com/drive/folders/1GaqTEz7kh34MFLFlFu-LUvVUC1sgbZYc?usp=sharing)**


## WEEK 4 ASSIGNMENT

Take a new clip of an action/spell/gameplay effect from [THIS FOLDER](https://drive.google.com/drive/folders/1LunTkgYxZ8-ofZPnyY4hejJTdoLiGKhW?usp=sharing). Try one that you didn’t use last week.

This time, every layer of your sound needs to be recorded from scratch!

You can use any effects you want. I highly recommend experimenting with pitch shifting, effects plugins, and automation envelopes.

Things to keep in mind:

 - It's going to be difficult to record in a "dry" environment, but do your best to minimize outside noise.
 - Record 5 seconds of "silence" before you start your sound effect - you can use this to remove background noise.
 - Get creative!  you're not going to be able to make a realistic explosion sound, but get some inspiration from [Marshall McGee on how you can use objects around you, and the microphone on an iPhone mic](https://www.youtube.com/watch?v=-_TGR2ux0nE)

As last week, render it out as a video. Upload it [HERE](https://drive.google.com/drive/folders/1fbQTgvnZGIG3FjlkEcim00EJ33fio6C9?usp=sharing)

## WEEK 3 ASSIGNMENT 

**Listening**
SOPHIE - [Product](https://www.youtube.com/watch?v=VAaUra2NAvU)

**Creating**

Take one of the spell sounds or supermoves from [THIS FOLDER](https://drive.google.com/drive/folders/1LunTkgYxZ8-ofZPnyY4hejJTdoLiGKhW?usp=sharing) and create the audio from scratch. At least one layer of the sound should be synthesized - you can use whatever synthesizer you wish See the Wiki for some free resources).

Note: Focus on the *Supermoves*
Most synthesis will happen on those. 

You will need to make sure you have the ability to view video in Reaper - for that, you need to [DOWNLOAD VLC](https://www.videolan.org/). If you're having trouble, try following along with the first 5 minutes of [this video](https://www.youtube.com/watch?v=gVbMbqGSB7E&t=1s) or check in with me. 

Some things to strive for:

- Try to match the **_motion_** of the effect through the sound. If it's very chaotic, then you might have a lot of noisey layers.  If it's more precise, then maybe have some focused tones. If there's a charge up, you probably want an ascending sound.
- Try to match the **_style_** of game. If it's coming from a sci fi world, you might use more single tones (sine, square or saw waves).  If it's a fantasy fireball, you will probably want more filtered noise, shaped with an envelope.

Don't worry about anything that isn't part of the spell effect or super move.  Things like voice, footsteps, enemy or creature noises, and music are not relevant to this assignment.

Some other suggestions:

- Use layers! Start by making more layers than you need, using both samples and synthesizers, then slowly take things out. [There's a great video about layering by sound designer Marshall McGee](https://www.youtube.com/watch?v=0biAgn2ct0A)
- Try a spell from a game you're unfamiliar with. Some of these you might have heard 100 times or more if you played the game. Try to approach this as if you were the sound designer, and were just given the animation.

When finished, render a video and [UPLOAD IT HERE](https://drive.google.com/drive/folders/1_lIWMXVW7PzF_IMOXMA_CsVj7uOC15Lw?usp=sharing).  Format doesn't really matter, but please be sure it has audio at 44.1 or 48kHz. You can render from Reaper if you get VLC (you might need the latest FFMPEG). Otherwise, something like Adobe Rush works well.

## WEEK 2 ASSIGNMENTS

**DUE THE FOLLOWING WEEK**.

**Creating:** Make a 1-3 minute "Sound Story" In Reaper, and upload it [HERE](https://drive.google.com/drive/folders/1kz2zhfojMlSSXZpXP6OytiAo7q0oQa5q?usp=sharing).

It might help to start with a setting that you want to convey, or some kind of scenario (like.. a LARP Battle in the Forest, or a High Speed Bicycle Chase), or you can just grab a bunch of different sounds and make an audio collage!  Try to Experiment with changes in Envelopes, Pitch, Panning, and Volume to tell your story.

### Reading & Listening

[John Cage - Lecture on Nothing](https://seansturm.files.wordpress.com/2012/09/john-cage-lecture-on-nothing.pdf)

**Read the first 3 pages**

Respond in writing:

- Read a bit of the piece out loud, taking care to wait when there is space on the page
- Pay attention to the sounds that you hear in pauses between the words.  What do you hear?
- Is this more a piece of music?  Of poetry?  Of just sounds?

**Listening:** [The Art Ensemble of Chicago - Illistrum](https://www.youtube.com/watch?v=xxjf54tsWEc)

Respond in writing:

- How many different instruments can you count in this piece? Where do they use more tonal sounds? More noisey ones?
- How do you think the instruments and sound effects relate to the story? Is it complementing the story? Setting the scene? Following the emotional arc?
- Are there moments where you think the instruments feel completely in sync with the storyteller? or completely detached?

## Week 1 ASSIGNMENTS

#### WEEK 1 READING:

Read the following sections from Jack Schaedler's website: [Intro, Signals and Sounds](https://jackschaedler.github.io/circles-sines-signals/) and [Sines and Sampling](https://jackschaedler.github.io/circles-sines-signals/part2.html)

Some questions to consider:
 * Where else have you heard the term "aliasing"?  Can you think of any time that you experienced "aliasing" and what it meant?
 * What are some reasons we might "over-sample" audio?  Think about the ways we might be manipulating audio when we create sound effects.
 * What is the lowest frequency range that we can use to record speech and still distinguish words?  Why do you think this is?

Listening - [Tristan Perich: 1-Bit Symphony](https://tristanperich.bandcamp.com/album/1-bit-symphony) - at least Movement 1.  TURN YOUR SOUND DOWN.

Things to consider when listening:
 * The reading had to do with frequencies, which affect sample _rate_.  This music is constrained by bit depth, which restricts each sample's _amplitude_.
 * What does "1-bit" mean?  Why do you think the composer adopted this constraint? What are some ways this piece generates variety using only 1 bit?  
 * Do you hear more pitches, or more noises in this piece?  Are there any places that seem more pitchy or more noisey?
 * What kind of state of mind does this piece put you in? Does it remind you of any other games, film, or music you've heard?

## Week 0 ASSIGNMENTS

For next week, bring in 3 sounds from a game project that you’ve worked on.

**Active Listening Response** - Due later this semester.

Active Listening Response - with a partner, play a game from the provided list, or make a case for a different game (do NOT watch a Let’s Play). 

[Here's a list of games to choose from](https://docs.google.com/spreadsheets/d/1NsapGPWQBAIAtnDZEha-RoHat7V2f1CHpuCvXtw8G90/edit?usp=sharing), but let me know if you have a different one in mind. Sign up using the other tab within the spreadsheet

List every sound that you hear in the game. How would you describe the overall audio aesthetic, mood, or feeling of the game?  What do you think are the most important sounds, and why?  How do sounds change in response to player action (some sounds may be randomized, or connected to in-game physics in interesting ways)?  Look up some facts about the creation of the game audio - what’s interesting about the techniques or technology used?

In addition to critically listening to the game, try to find some information about how the audio was created and implemented.  

**You will be presenting a brief (~7 minute) presentation during a lab time.**

[Here's a detailed writeup to get you started, with some additional resources](https://docs.google.com/document/d/1mcN6b6tD9zz7O16yk9SCWi6yuWbSnIZekAgnPp1tUcI/edit?usp=sharing)