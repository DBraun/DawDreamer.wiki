# Playback and Add Processor
```python
add_processor = engine.make_add_processor("added")
# or start with gain values
add_processor = engine.make_add_processor("added", [0.25, 0.42, 0.30])

import librosa

def load_audio_file(file_path, duration=None):
  sig, rate = librosa.load(file_path, duration=duration, mono=False, sr=SAMPLE_RATE)
  assert(rate == SAMPLE_RATE)
  return sig

# load stereo wav files into playback
vocals = engine.make_playback_processor("vocals", load_audio_file("vocals.wav"))
piano = engine.make_playback_processor("piano", load_audio_file("piano.wav"))
guitar = engine.make_playback_processor("guitar", load_audio_file("guitar.wav"))

faust_effect = engine.make_faust_processor("faust")
faust_effect.set_dsp_string("process = sp.stereoize( fi.lowpass(2, 5000.) );")
faust_effect.record = True

# A graph is a meaningfully ordered list of tuples.
# In each tuple, the first item is an audio processor.
# The second item is this audio processor's list of input processors by their unique names.
# Note that you can use either hard-coded strings or `get_name()` to make this list.
# The audio from the last tuple's processor will be accessed automatically later by engine.get_audio()
graph = [
  (vocals, []), # Playback has no inputs.
  (piano, []), # Playback has no inputs.
  (guitar, []),  # Playback has no inputs
  (faust_effect, ["guitar"])
  (add_processor, ["vocals", "piano", "faust"])
]

engine.load_graph(graph)
engine.render(5.)

# You can get the audio of any processor whose recording was enabled.
filtered_guitar = faust_effect.get_audio()
# Or get audio according to the processor's unique name
filtered_guitar = engine.get_audio("faust")
```

# Filter Processor

```python
filter_processor = engine.make_filter_processor("filter", "high", 7000.0, .5, 1.)
filter_processor.freq = 7123.  # Some parameters can be get/set like this.
freq_automation = make_sine(.5, DURATION)*5000. + 7000. # 0.5 Hz sine wave centered at 7000 w/ amp 5000
filter_processor.set_automation("freq", freq_automation) # Argument is single channel numpy array
freq_automation = filter_processor.get_automation("freq") # Get automation of most processor parameters
filter_processor.record = True  # This allows us to access the filter processor's audio after a render
```