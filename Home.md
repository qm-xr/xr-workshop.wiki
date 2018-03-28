Welcome to the xr-workshop wiki!

# Format

2 afternoon's (1400-1900)

16 people max, especially for day 2.

+ Day 1: All unity, in G2 on individual machines
+ Day 2: Vive examples and AR stuff, mostly. 50% working in ar 50% working with vr, switch half way through. 

# Materials

Peeps must install a specific version of Unity onto their computer to take part before they arrive at the first workshop.

## AR
Need some USB webcams for AR
We will print out markers (Non-glossy, flexible card)
Tom to bring LifeCam, suspension example

## VR
Few computers with vive's
Samsung Gear VR
Ricoh theta

# Goals

**Working knowledge**: Give you a working knowledge of Unity 3D

**API awareness**: Knowing what tools are good for what

**Some Reality**: Highlight how Unity can work across many versions of XR
+ Augmented Reality (AR)
+ Virtual Reality (VR)

# Topics
## A gameart introduction to unity
### Intro to unity - slides done, examples made
+ Exploring the Unity User Interface
+ Using Game Objects and Assets
+ Managing Projects and Assets
+ Assembling a Scene
+ Simple VR camera and player
+ Moving objects with “Tweens”
+ Basic Scripting
+ Basic Building and Deploying the Game

### Advanced topics in Unity
+ [!!!Animation and Animation curves](https://docs.unity3d.com/Manual/AnimationSection.html)
+ [!!Timeline](https://docs.unity3d.com/Manual/TimelineOverview.html)
+ !!NavMeshes -  use exisiting example
+ !!! Audio - Basic source work, mixer, 2D and 3D sound object.
+ Post processing image effect

### Not discussed

+ Lighting - started reading, no examples yet, too detailed for overview day, go off and learn it yourself.
+ Shaders -  you can do this but it will not be covered, its awesome though
+ Pathfinding
+ Advanced simulations e.g. cloth, wind, crowds 
+ Software architecture

### The big finish aka Hoffman's Petrie dish
 
Base level on Imaging project GlowCubes scene.

+ Fucked shaders - clicky water project,
+ Generative multiplying object weird shit,
+ Bouncing around physics
+ [Bending skinned body mash up](https://github.com/mattatz/unity-procedural-skinned-animator)\
+ Feedback visual effect

Requirements
+ Mouse and keyboard input only
+ Should take no longer than two evening of our time each.
+ An animation - CMU mocap.

## VR AR Day

Not too much fancy stuff, deliver core concepts.

Group A: VR->AR->debrief
Group B: AR->VR->debrief

### AR

Presentation (30mins) -> tutorial(45 mins) -> demo (45 mins) - break (30 mins)

**Presentation**
+ covering workflow, upload your own marker
+ interesting examples from around the web, then a quick breakdown of how it's achieved

**Tutorial** 
+ vuforia - marker-based: get a mesh to appear on a marker

**Demo**
+ audio ar - location-based sound environments, shows the process of building for mobile which weird and you need to figure it out yourself
+ arcore/arkit - ground plane equivalent

**Resources**
+ [vuforia smaples](https://developer.vuforia.com/downloads/samples). 

**Examples**
+ Stuff [putting dicks on sculptures ar](https://vimeo.com/170547196)

### VR

Presentation (30mins) -> tutorial(1hour) -> demo (30mins) - break (30 mins)

**Presentation**
+ interesting examples from around the web, then a quick breakdown of how it's achieved

**Tutorial** 
+ tilt brush 2 unity workflow?
+ nav mesh teleportation on vive

**Demo**
+ [play 360 video](https://unity3d.com/solutions/360video)
+ stream 360

**Resources**

**Examples**


## Resources
[Notts Uni module on MR](http://www.cs.nott.ac.uk/~pszmw/G54MXR/)

[Code group AR.js workshop](https://github.com/codekitchensd/2017-09-14-web-augmented-reality)

Portals for VR: [Pricy asset](https://assetstore.unity.com/packages/tools/particles-effects/portalkit-pro-vr-and-mobile-supported-81638)

[XR Best Practises](https://library.vuforia.com/content/vuforia-library/en/articles/Best_Practices/Best-practices-for-hybrid-VRAR-experiences.html)

# Project Todo

- [ ] Coroutine in intro-2-unity - make it have multiple yields
- [ ] Turn mobile vr in non-mobile vr - vive based


# General Todo

- [ ] Make git for MATXR
- [ ] make wiki in git, use pages for topics