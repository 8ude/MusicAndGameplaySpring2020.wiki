# Creating Musically-synced animations in Unity

Unfortunately I'm out sick today, but I wanted to share a few scripts that will help with any kind of musically-synchronized gameplay: animations!

If you aren't familiar with Unity's Animation system, it can be a bit strange to get your head around it. Basically you are dealing with three things: an Animator, an Animator Controller, and Animation objects.  The Animator is a component that goes on your game object; the Animator Controller is a container and state machine for different animations, and the Animations are the motions themselves. [Here's a basic tutorial](https://www.youtube.com/watch?v=V394gbdG4zQ) on how to make a simple animation in Unity.

The Basic Rhythm Game Project now has a scene called "Distracting Rhythm Game" - open this up, hit play and lets look at what's happening.

![BeatSyncedAnimations](https://user-images.githubusercontent.com/6278122/76254093-3c66c680-6222-11ea-82ec-97f713e64b8d.gif)

We now have some "Distracting Dancing Objects" that pulse in time with the beat.  A few cubes and a few sprites.  Some go slow, some go faster, but all of them are synchronized in time with the beat.

Open up the Animation Window (Window > Animation > Animation; CTRL+6 or Command+6) and click on one of the Distracting Dancing cubes 

![](https://user-images.githubusercontent.com/6278122/76246621-6dd89580-6214-11ea-9ca6-ecf65fdee2b9.png)

You'll see on the "Scale" property that there are 12 key frames, equally spaced out over the course of the animation.  There are also 4 keyframes on the "Rotation" property, also equally spaced out.  

Basically I'm animating a quick expand and contract 4 times, each with a turn.  The **Curves** view might be a bit better to visualize this.

![AnimationCubeCurves](https://user-images.githubusercontent.com/6278122/76247015-328a9680-6215-11ea-9766-78dffe81da5c.png)

Check out the numbers on the timeline - these pulses are happening at 0:00, 0:30, 1:00, and 1:30, and it finishes at 2:00.  **The absolute number isn't important here**; what's important is that it's happening at a regular interval, and looping where it began.

Now let's look at the Animation sync component on the game object:
![AnimationSync](https://user-images.githubusercontent.com/6278122/76247980-d0cb2c00-6216-11ea-9c65-5cd7b529072f.png)

If we just want our animation to loop indefinitely, then all we care about is the **Num Beats In Loop** property.  With my song, it makes sense that this would be in multiples of 2, but maybe yours is a bit different, or you want to toy with polyrhythmic animations.

If you care to check out the script, you'll see that we're using the animator in a somewhat unconventional way.  

![AnimationSyncScript](https://user-images.githubusercontent.com/6278122/76253538-3cb29200-6221-11ea-806f-adb6ba0dd1f4.png)

Basically we're doing a bit of math from our Clock.cs script to find out how many beats/loops have occurred since the start of the song, then scrubbing along our animation based on our loop length.

So that's fine, but what if we want to change animations?  If you look on one of the **Distracting Dancing Sprites** Game Objects, you'll find a component called *MultiAnimationSync"

![MultiAnimationComponent](https://user-images.githubusercontent.com/6278122/76254552-09710280-6223-11ea-94f9-88886bfcb9aa.png)

Here we're able to switch between the animations in the **AnimationClips** array.  You can see this happening with the sprites when you press the **A Key**.

You'll want to change this behavior to something more significant to your game.  The relevant code is lines 66-76 (during the Update loop) of **MultiAnimationSync.cs**

![MultiAnimationScript](https://user-images.githubusercontent.com/6278122/76256758-daf52680-6226-11ea-83ea-0a3b021e64d8.png)

I'd also recommend changing the variable names for your animation clips, instead of just using an array.  If I were making rhythm heaven, I'd probably want animations for cues, player actions, and success/failure, and it would be really annoying to keep track of indices in an array!

![AnimationClipArray](https://user-images.githubusercontent.com/6278122/76257108-6ec6f280-6227-11ea-8422-6a816c3b74dd.png)

There are some advanced features that I couldn't get to for this demo - including cross-fading between animations, triggering non-looped animations, and using transitions in the Unity Animator.  

Ultimately, those advanced features are really only going to be most useful for Rhythm Heaven-inspired games with complex animation states; if you just want some background animation, you'll probably be fine with the simple Animation Sync.  Later in the semester, we'll learn how to use AudioSource data to drive animations.
