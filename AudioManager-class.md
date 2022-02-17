# AudioManager
## Description
This script will load all AudioClips and SoundCues (a custom class for playing modulated and randomized sounds) from your Resources folder and make it super easy to play sounds from anywhere in your code.
## instructions
1. Create an empty GameObject in your scene.
2. Attach the "AudioManager" script to the GameObject.
3. Put all of your AudioClips, SoundCues, and AudioMixers in the Resources folder. (Create the Resources folder if you don't already have it. The sub-folder structure doesn't matter to this script.)
4. From anywhere in your game's code where you want to play a sound, use either of these two public methods:

`AudioManager.Instance.PlaySound()`

`AudioManager.Instance.PlayDialog()`

## Public Methods
PlaySound
PlayDialog