### Supported sample data formats
The sample data format can be chosen between 16bit signed integer and 32bit floating point values. The 32bit floating point format will provide slightly better sound quality over the integer format.

The SoundStretch application default is to build using 32bit floating point format. This is chosed by the file "Program.cs" by choosing one of the following defines:

`#define SOUNDTOUCH_INTEGER_SAMPLES` for 16bit signed integer
`#define SOUNDTOUCH_FLOAT_SAMPLES` for 32 bit floating point

The sample data can have either single (mono) or double (stereo) audio channel. Stereo data is interleaved so that every other data value is for left channel and every second for right channel. Notice that while it'd be possible in theory to process stereo sound as two separate mono channels, this isn't recommended because processing the channels separately would result in losing the phase coherency between the channels, which consequently would ruin the stereo effect.

Sample rates between 8000-48000Hz are supported. 

### Processing latency
The processing and latency constraints of the SoundTouch library are:
* Input/output processing latency for the SoundTouch processor is around 100ms. This is when time-stretching is used. If the rate transposing effect alone is used, the latency requirement is much shorter, see section 'About algorithms'.
* Processing CD-quality sound (16bit stereo sound with 44100Hz sample rate) in real-time or faster is possible starting from processors equivalent to Intel Pentium 133Mhz or better, if using the "quick" processing algorithm. If not using the "quick" mode or if floating point sample data are being used, several times more CPU power is typically required.

###About algorithms
SoundTouch provides three seemingly independent effects: tempo, pitch and playback rate control. These three controls are implemented as combination of two primary effects, sample rate transposing and time-stretching.

Sample rate transposing affects both the audio stream duration and pitch. It's implemented simply by converting the original audio sample stream to the  desired duration by interpolating from the original audio samples. In SoundTouch, linear interpolation with anti-alias filtering is used. Theoretically a higher-order interpolation provide better result than 1st order linear interpolation, but in audio application linear interpolation together with anti-alias filtering performs subjectively about as well as higher-order filtering would.

Time-stretching means changing the audio stream duration without affecting it's pitch. SoundTouch uses WSOLA-like time-stretching routines that operate in the time domain. Compared to sample rate transposing, time-stretching is a much heavier operation and also requires a longer processing "window" of sound samples used by the processing algorithm, thus increasing the algorithm input/output latency. Typical I/O latency for the SoundTouch time-stretch algorithm is around 100ms.

Sample rate transposing and time-stretching are then used together to produce the tempo, pitch and rate controls:
* '**Tempo**' control is implemented purely by time-stretching.
* '**Rate**' control is implemented purely by sample rate transposing.
* '**Pitch**' control is implemented as a combination of time-stretching and sample rate transposing. For example, to increase pitch the audio stream is first time-stretched to longer duration (without affecting pitch) and then transposed back to original duration by sample rate transposing, which simultaneously reduces duration and increases pitch. The result is original duration but increased pitch.

###Tuning the algorithm parameters
The time-stretch algorithm has few parameters that can be tuned to optimise sound quality for certain application. The current default parameters have been chosen by iterative if-then analysis (read: "trial and error") to obtain best subjective sound quality in pop/rock music processing, but in applications processing different kind of sound the default parameter set may result into a sub-optimal result.

The time-stretch algorithm default parameter values are set by the following statics on the Defaults class:

    Defaults.SEQUENCE_MS     AUTOMATIC
    Defaults.SEEKWINDOW_MS   AUTOMATIC
    Defaults.OVERLAP_MS      8

These parameters affect to the time-stretch algorithm as follows:

`SEQUENCE_MS`: This is the default length of a single processing sequence in milliseconds which determines the how the original sound is chopped in the time-stretch algorithm. Larger values mean fewer sequences are used in processing. In principle a larger value sounds better when slowing down the tempo, but worse when increasing the tempo and vice versa. 

By default, this setting value is calculated automatically according to tempo value.
`SEEKWINDOW_MS`: The seeking window default length in milliseconds is for the algorithm that seeks the best possible overlapping location. This determines from how wide a sample "window" the algorithm can use to find an optimal mixing location when the sound sequences are to be linked back together. 

The bigger this window setting is, the higher the possibility to find a better mixing position becomes, but at the same time large values may cause a "drifting" sound artifact because neighboring sequences can be chosen at more uneven intervals. If there's a disturbing artifact that sounds as if a constant frequency was drifting around, try reducing this setting.

By default, this setting value is calculated automatically according to tempo value.
`OVERLAP_MS`: Overlap length in milliseconds. When the sound sequences are mixed back together to form again a continuous sound stream, this parameter defines how much the ends of the consecutive sequences will overlap with each other.

This shouldn't be that critical parameter. If you reduce the `SEQUENCE_MS` setting by a large amount, you might wish to try a smaller value on this.
Notice that these parameters can also be set during execution time with functions `TimeStretch.SetParameters()` and `SoundTouch.setSetting()`.

The table below summaries how the parameters can be adjusted for different applications:

Parameter name|Default value magnitude|Larger value affects...	|Smaller value affects...|Effect to CPU burden
:---|:---|:---|:---|:---
SEQUENCE_MS|Default value is relatively large, chosen for slowing down music tempo	Larger value is usually better for slowing down tempo.|Growing the value decelerates the "echoing" artifact when slowing down the tempo.|Smaller value might be better for speeding up tempo.|Reducing the value accelerates the "echoing" artifact when slowing down the tempo|Increasing the parameter value reduces computation burden
SEEKWINDOW_MS|Default value is relatively large, chosen for slowing down music tempo|Larger value eases finding a good mixing position, but may cause a "drifting" artifact|Smaller reduce possibility to find a good mixing position, but reduce the "drifting" artifact.|Increasing the parameter value increases computation burden
OVERLAP_MS|Default value is relatively large, chosen to suit with above parameters.||If you reduce the "sequence ms" setting, you might wish to try a smaller value.|Increasing the parameter value increases computation burden

###Performance Optimizations
General optimizations:

The time-stretch routine has a 'quick' mode that substantially speeds up the algorithm but may slightly compromise the sound quality. This mode is activated by calling `SoundTouch.SetSetting()` function with parameter  id of `SettingId.UseQuickseek` and value "1", i.e.

`SetSetting(SettingId.UseQuickseek, 1);`