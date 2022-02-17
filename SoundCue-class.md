# SoundCue
## Description
ScriptableObject class for grouping AudioClips so that one will be played at random whenever the SoundCue is played. Also includes modulation for randomizing the sound pitch and volume.
## Public Properties
* AudioClip[] clipOptions
  * The AudioClips to choose from when playing the SoundCue.
* AudioMixerGroup audioMixerGroup
  * The AudioMixerGroup to play the sounds through. (Optional)
* bool enableModulation
  * Determines whether the pitch and volume will be randomized based on the min/max settings below:
* float pitchMin
  * The lowest the random pitch will be.
* float pitchMax
  * The highest the random pitch will be.
* float volumeMin
  * The lowest the random volume will be.
* float volumeMax
  * The highest the random volume will be.

## Public Methods
### Declaration
public AudioClip GetSpecificClip(int index)
### Description
Gets a specific AudioClip from clipOptions.
***
### Declaration
public AudioClip GetRandomClip()
### Description
Gets one of the AudioClips from clipOptions at random.
***
### Declaration
public AudioMixerGroup GetAudioMixerGroup()
### Description
Gets the AudioMixerGroup.
***
### Declaration
public float GetPitch()
### Description
Gets a pitch that is either unaltered, or modulated, depending on enableModulation.
***
### Declaration
public float GetVolume()
### Description
Gets a volume that is either unaltered, or modulated, depending on enableModulation.