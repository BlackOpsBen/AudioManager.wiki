# AudioManager.PlayDialog
## Declaration
public bool PlayDialog(string characterName, string soundName, bool is3D = false, Transform parent = null, int INTERRUPT_MODE = INTERRUPT_OVERLAP);
## Description
Attempt to play dialog from a specific character. Plays as a 2D sound unless is3D is set to true, in which case it is attached to the provided parent. The INTERRUPT_MODE determines whether the character can interrupt itself and/or other currently speaking characters. Uses the AudioMixerGroup of the specified SoundCue. Returns true/false if the dialog actually played.