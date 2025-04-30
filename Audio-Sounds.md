GFApi has a few sound related functions for playing and accessing sounds.

All of the sound-related things in GFApi can be found in the ``GFApi.Audio`` namespace.


To play a sound from an AudioClip, you can use the ``PlaySound()`` function in the Sounds class. This function takes an AudioClip and a bool for random pitch.
This function works identically to the PlaySound function found in the base game, except it takes AudioClips rather than strings in the audio dictionary.


To load an audio file, you can use the ``LoadAudioFromFile()`` function in the Sounds class. It takes in a file path and returns an AudioClip of that file.


All of the sounds from the base game can be found in the ``GameSounds`` class as variables for easy use and autocompletion, similar to tiles.