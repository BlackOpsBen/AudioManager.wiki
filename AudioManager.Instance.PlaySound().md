# AudioManager.PlaySound
## Declaration
public void PlaySound(string name);
## Description
Plays the named AudioClip or SoundCue as a 2D sound.

***

## Declaration
public void PlaySound(string name, Transform parent);
## Description
Plays the named AudioClip or SoundCue as a 3D sound attached to the provided parent.

***

## Declaration
public void PlaySound(string name, string mixerGroupOverride = "");
## Description
Plays the named AudioClip or SoundCue as a 2D sound through the specified AudioMixerGroup.

***

## Declaration
public void PlaySound(string name, Transform parent, string mixerGroupOverride = "");
## Description
Plays the named AudioClip or SoundCue as a 3D sound attached to the provided parent and through the specified AudioMixerGroup.