## Home
This is a BeatSaber likely game made by blueprint in Unreal Engine 4.23 which played with vr HMD.You can also migrate to empty template of higher version of unreal engine(ue 4.26 and 4.27 worked well with this project).
![image](https://user-images.githubusercontent.com/42806831/156479425-2ae66b74-60ad-407b-b4f5-a90449212b22.png)

![image](https://user-images.githubusercontent.com/42806831/156479686-90099374-a229-4c5f-8970-dc6b13bd4fcf.png)

### Gameplay
Cut the square in the specified direction as much as you can!

### Main logic
#### How to achieve box cutting?
Box was not really be cutted, it was setted invisible when collison and show a sliced box actor with physics simulation of impulse at same time.You can also considerate to use [procedural mesh].(https://www.youtube.com/watch?v=pKgq9lDicuA)
***
#### How to spawn box?
Use spawn actor node.You shoudl also prepare the location, angle, spawn item which include box, bomb and wall for box spawning.
***
#### How to achieve beat detection for Spawning box?
There are ways to make it and I use the first one:
* [AudioAnalysisTools](https://github.com/gtreshchev/AudioAnalysisTools/wiki) plugin

This plugin can help get beats when play sound wave, I used time interval recorded by time of two beats for Spawning box:
![image](https://user-images.githubusercontent.com/42806831/156483723-8b604ca9-1f7e-46dc-9396-501ef7b4b59d.png)

**WARING: TickEvent will be fired by frame**

* [FMOD implemented class](https://github.com/Parallelcube/UE4_T-Spectrum)

This project showed how to use build your own beat detection c++ class by FMOD


### Blueprint composition
There are five main actor blueprints:
* BP_Box

1. Box animation which was achieved by timeline for initial speeding , bouncing ground and changing angel.
2. Fire box cutting event defined in BP_Scoring includ ComboSuccess and ComboFailed.
***
* 


