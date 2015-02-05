### HUMBLE TIP OF THE CAP TO AR: 
I do not know where the use case boundaries are drawn with respect to Virtual Reality and Augmented Reality. Obviously most people think google glass is stupid and that the hololens is dumb, but it's important to acknowledge the gap of knowledge that will be filled through trial and error from silly technologists like us. 

This is a write-up about VR, but I think its important to begin asking ourselves what is the fundamental difference between these two types of technologies--what kinds of products make sense for the two mediums, etc...
![all hail the Triad](http://static1.businessinsider.com/image/54c01ac9ecad047656efa7d9-1200-600/ap488224629775.jpg)

Just as the brand 'google' is synonymous with 'finding stuff on the internet', the Oculus Rift has become synonymous with virtual reality. But it's important to understand what the Oculus Rift is encapsulating and reason it to be one of many possible implementations.

What does the Oculus do? To be brief, stereoscopic imaging and head tracking. There is a boatload of detail to get into--I'll get to that on a need to know basis. But there is an interesting, humbler avenue to VR: your smart-phone + the browser.

# Open Systems (Web) versus Closed Systems (Games and Apps)

Nightly builds of both chrome and firefox have head-tracking and there are libraries that can handle your stereoscopic imaging. With something like google cardboard, you can take your means of rendering stuff to webgl and you hand it the headtracking values and have a VR experience.

I like the web--I think exploring lowres spaces where players/subjects are kept in the worldspace through a webrtc connection is just an interesting experiment I would like to try. But I also don't know if it would be much easier/cost effective to do something like that outside the browser.

I have done experiments with Unity and I have to say, the tooling is impressive. The developer is simply handed physics, lighting, and a tight feedback loop. The Oculus support takes about 3 clicks to get working. The surface area of what the hell could go wrong when working is covered by a large amount of users collectively asking questions, meaning most issues you are going to run into are solved by a stackoverflow post.

# TO DO: Direct from the SDK

# TO DO: Java accessing Oculus SDK

# The One Weird Thing About Clojure That Will VR Your Life

The weird thing is that clojure makes the two avenues of development of VR much less of a dilemma. Clojure can run in Unity (in an Alpha stage, but from what I have played with, it is VERY promising) and clojurescript runs in the browser.

# The Baby Steps

The task should be to make minimal engineer-facing demos on both avenues, iterate, and arrive at a quality user-facing demo.







