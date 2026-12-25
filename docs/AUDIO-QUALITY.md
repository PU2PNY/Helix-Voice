# Audio Quality Contract

Audio quality is a release criterion.

## Primary goals

- intelligible speech;
- consistent perceived level across supported paths;
- no avoidable clipping;
- no AGC pumping;
- no strong noise-floor breathing;
- no unnecessary spectral coloration;
- predictable latency.

## Measurements

For every supported path record:

- input RMS and peak;
- output RMS and peak;
- clipping count;
- gain range applied;
- processing latency;
- CPU;
- memory;
- packet loss/jitter when networked.

Where legally and technically appropriate, research metrics may include STOI/ESTOI and licensed perceptual metrics.

## Listening tests

Objective metrics do not replace listening tests.

Use level-matched A/B or ABX tests with multiple speakers and conditions. Test material must have redistribution rights.

## AGC

AGC is per stream.

It must not boost silence or stationary background noise without bound. Gain must move smoothly and be capped.

## Release rule

A new DSP setting is not "better" because it is louder. Loudness, distortion, intelligibility and fatigue must be evaluated together.


## Weak-speech AGC candidate (2026-12-25)

The current Helix candidate uses a per-stream maximum gain of 8.0x (+18.06 dB), target RMS 0.125 and a floor threshold of 0.0005 (-66.02 dBFS). The existing fixed smoothing and SoftLimiter are retained. Digital floor below the threshold is not boosted. SW and HXP1 ENV tests pass; real radio/HW listening, noise-floor behavior, pumping, THD and latency remain pending. The current detector is RMS-only and can also raise stationary noise above the floor; this requires real-noise listening tests. It only affects paths whose external codec adapter exposes PCM, not native same-codec pass-through. This is not enabled in XLX026 production.
