
# WSPR Decoding Limits

This page attempts to quantify the capabilities of the WSJT-X 2.7 WSPR decoder (wsprd)
using a number of synthetically generated WSPR transmissions.

In all tests, wsprd was used with the -d (deep search) option. Note that other
decoders (or even wsprd without the -d option) may perform differently.

-----------------
**Signal Floor**

wsprd can decode signals as weak as -30db. Such signals are nearly invisible on the waterfall.
SNR needs to be higher if there is drift (minimum SNR of -27db for 4Hz drift), or if part of the
waveform is missing (minimum SNR of -26db when the waveform is only 60% complete). Time offset of
5 seconds and 1.7Hz tone spacing do not affect the minimum SNR.
Only FF1F (-32db) fails to decode below.

<img src="data/signal_floor.png">

WAV File: [data/signal_floor.wav](data/signal_floor.wav)


```
/usr/bin/wsprd -d data/signal_floor.wav

test -30  0.1   0.001480  0  AA1A AA00 13
test -29  0.0   0.001503  4  BB1B BB00 13
test -30  5.0   0.001520  0  CC1C CC00 13
test -28 -0.0   0.001540  0  DD1D DD00 13
test -29  0.1   0.001560  0  EE1E EE00 13
```
-----------------
**Minimum Transmission Length**

For stronger signals (-10db), only around 35-40% of the waveform is needed
for a successful decode. Weaker signals (-20db) require a higher percentage.
Two partial signals can share the same frequency lane as long as they are at
least 3Hz apart (but no closer). SNR for partial signals is reduced.
Only AA1A does not decode below.

<img src="data/min_length.png">

WAV File: [data/min_length.wav](data/min_length.wav)


```
/usr/bin/wsprd -d data/min_length.wav

test -14 -0.0   0.001500  0  BB1B BB00 13
test -14  0.0   0.001520  0  CC1C CC00 13
test -17 -0.0   0.001524 -2  DD1D DD00 13
test -23  0.0   0.001540  0  EE1E EE00 13
```
-----------------
**Tone Spacing Limits**

4FSK tone spacings of 0.9-2.6Hz decode correctly, with minimal impact
on reported SNR. Tone spacings of 0.7Hz and 2.8Hz (signals AA1A and EE1E below)
cannot be decoded.

<img src="data/tone_spacing.png">

WAV File: [data/tone_spacing.wav](data/tone_spacing.wav)


```
/usr/bin/wsprd -d data/tone_spacing.wav

test -10 -0.0   0.001480  0  BB1B BB00 13
test -10 -0.0   0.001500  0  CC1C CC00 13
test -12 -0.0   0.001521  0  DD1D DD00 13
```
-----------------
**Symbol Rate Limits**


A small deviation in symbol rate -- about 1% -- is allowed before decoding fails.
The nominal symbol rate is 1.4652 baud.


<img src="data/symbol_rate.png">

WAV File: [data/symbol_rate.wav](data/symbol_rate.wav)


```
/usr/bin/wsprd -d data/symbol_rate.wav

test -10 -0.6   0.001480  0  BB1B BB00 13
test -10 -0.0   0.001500  0  CC1C CC00 13
test -10  0.7   0.001520  0  DD1D DD00 13
```
-----------------
**Maximum Frequency Drift**

Frequency drift of up to 4Hz / -4Hz is tolerated, even at SNR of -24db. Only CC1C does not decode below.

<img src="data/max_drift.png">

WAV File: [data/max_drift.wav](data/max_drift.wav)


```
/usr/bin/wsprd -d data/max_drift.wav

test -11 -0.0   0.001483  4  AA1A AA00 13
test -11 -0.0   0.001497 -4  BB1B BB00 13
test -25  0.1   0.001543  4  DD1D DD00 13
```
-----------------
**Maximum Time Offset**

The maximum allowed offset from the start of the minute is +7s / −4.5s. The
recommendation to start transmissions at 1 second past the minute reflects
this asymmetry.

<img src="data/time_offset.png">

WAV File: [data/time_offset.wav](data/time_offset.wav)


```
/usr/bin/wsprd -d data/time_offset.wav

test -10  6.9   0.001480  0  AA1A AA00 13
test -10 -4.5   0.001500  0  BB1B BB00 13
```
-----------------
**Interference #1**

wsprd can successfully decode WSPR transmissions even if they occupy exactly
the same frequency. This applies even if two transmissions are offset in time,
drift in frequency, or have different tone spacings. However, a strong signal may
hide a weaker signal on the same frequency (e.g. HU6GFY failing to decode
at -26db SNR).


<img src="data/interference1.png">

WAV File: [data/interference1.wav](data/interference1.wav)


```
/usr/bin/wsprd -d data/interference1.wav

test  -7 -0.0   0.001480  0  AQ0TGD BN55  3
test -14  0.1   0.001480  0  BA3GPO MM44 27
test  -7  0.1   0.001500  0  CV0TEK FD71 40
test -12  0.9   0.001500  0  DC5PUS JR35 37
test  -9 -0.0   0.001518 -4  FE5FGY LK17 17
test  -9  0.0   0.001522  4  EP1BFH BE12 37
test  -5 -0.0   0.001540  0  GM4ZQO MP72  3
```
-----------------
**Interference #2**


Surprisingly, when 3 or even 4 signals of the same strength occupy the same frequency,
some of them still decode. When 3 signals are 0.5Hz apart or when 4 signals are 1Hz
apart, all signals decode.


<img src="data/interference2.png">

WAV File: [data/interference2.wav](data/interference2.wav)


```
/usr/bin/wsprd -d data/interference2.wav

test  -9  1.0   0.001480  0  CV0TEK FD71 40
test  -5  0.2   0.001480  0  BA3GPO MM44 27
test  -8  0.6   0.001499  0  DC5PUS JR35 37
test -10  0.9   0.001500  0  EP1BFH BE12 37
test  -6  0.0   0.001501  0  FE5FGY LK17 17
test  -5  0.7   0.001520  0  ID2GOG KQ32 13
test  -5  0.4   0.001540  0  KN8WAS MJ26 10
test -13  0.7   0.001541  0  LH2LYW EJ19 30
test  -9  1.0   0.001542  0  MV8PDT JO50 33
test  -5  0.2   0.001543  0  NM1YWV FB89  7
```
-----------------
**Interference #3**


A strong 25db signal will drown out weaker -25db signals from a band that is about 25Hz wide.


<img src="data/interference3.png">

WAV File: [data/interference3.wav](data/interference3.wav)


```
/usr/bin/wsprd -d data/interference3.wav

test  25 -0.0   0.001500  0  AQ0TGD BN55  3
test -18  0.4   0.001515  0  CV0TEK FD71 40
```
