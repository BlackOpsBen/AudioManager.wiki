# AudioManager
## Description
This script will load all AudioClips and SoundCues (a custom class for playing modulated and randomized sounds) from your Resources folder and make it super easy to play sounds from anywhere in your code.
## Instructions
1. Create an empty GameObject in your scene.
2. Attach the "AudioManager" script to the GameObject.
3. Put all of your AudioClips, SoundCues, and AudioMixers in the Resources folder. (Create the Resources folder if you don't already have it. The sub-folder structure doesn't matter to this script.)
4. From anywhere in your game's code where you want to play a sound, use either of these 3 public methods:

`AudioManager.Instance.[PlaySound()](https://github.com/BlackOpsBen/AudioManager/wiki/AudioManager.Instance.PlaySound())`

`AudioManager.Instance.[PlaySoundLoop()](https://github.com/BlackOpsBen/AudioManager/wiki/AudioManager.Instance.PlaySoundLoop())`

`AudioManager.Instance.[PlayDialog()](https://github.com/BlackOpsBen/AudioManager/wiki/AudioManager.Instance.PlayDialog())`

## Public Methods
* [PlaySound](https://github.com/BlackOpsBen/AudioManager/wiki/AudioManager.Instance.PlaySound())
* [PlaySoundLoop](https://github.com/BlackOpsBen/AudioManager/wiki/AudioManager.Instance.PlaySoundLoop())
* [PlayDialog](https://github.com/BlackOpsBen/AudioManager/wiki/AudioManager.Instance.PlayDialog())

## Interrupt Modes
There are 4 const ints in the AudioManager for use as "INTERRUPT_MODE" when using the PlayDialog() method. These determine whether characters will be allowed to speak and whether they will cut off any existing dialog.
### INTERRUPT_NONE
`AudioManager.INTERRUPT_NONE`

Use for low priority dialog that will never happen if ANY character is already talking.

### INTERRUPT_OVERLAP
`AudioManager.INTERRUPT_OVERLAP`

Use for low priority dialog that will not play if the character is currently speaking, but will still play concurrently with other speaking characters.

### INTERRUPT_SELF
`AudioManager.INTERRUPT_SELF`

Use for medium priority dialog that will stop any previous dialog from the character, but all other characters will continue speaking.

### INTERRUPT_ALL
`AudioManager.INTERRUPT_ALL`

Use for high priority dialog which will cause all currently speaking characters to stop and then the new dialog will play. All other interrupt modes will not be allowed to play while this dialog is playing.