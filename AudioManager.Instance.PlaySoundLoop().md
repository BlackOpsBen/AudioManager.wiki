# AudioManager.PlaySoundLoop
## Declaration
public void PlaySoundLoop(string name, string loopId);
## Description
Plays and loops the named AudioClip or SoundCue as a 2D sound. The loopId is an arbitrary string used to identify the loop if you want to stop it later.

***

## Declaration
public void PlaySoundLoop(string name, Transform parent, string loopId);
## Description
Plays and loops the named AudioClip or SoundCue as a 3D sound attached to the provided parent. The loopId is an arbitrary string used to identify the loop if you want to stop it later.

***

## Declaration
public void PlaySoundLoop(string name, string loopId, string mixerGroupOverride = "");
## Description
Plays and loops the named AudioClip or SoundCue as a 2D sound through the specified AudioMixerGroup. The loopId is an arbitrary string used to identify the loop if you want to stop it later.

***

## Declaration
public void PlaySoundLoop(string name, Transform parent, string loopId, string mixerGroupOverride = "");
## Description
Plays and loops the named AudioClip or SoundCue as a 3D sound attached to the provided parent and through the specified AudioMixerGroup. The loopId is an arbitrary string used to identify the loop if you want to stop it later.