## Research code

I’m Jaden Moon, a computer science senior in Dartmouth’s HealthX Lab. I study which measurements a model relies on and when it should withhold a prediction.

**[Quality-aware multimodal fusion](https://github.com/jadenmoon27/quality-aware-fusion-diagnostic) · INTERSPEECH 2026**

I tested whether a model used the signal quality scores it received. Shuffling those scores across test examples barely changed balanced accuracy on StressID or CMU-MOSEI. You can run the diagnostic on synthetic data without downloading either dataset.

[Paper](https://www.isca-archive.org/interspeech_2026/moon26b_interspeech.html) · [Run the synthetic test](https://github.com/jadenmoon27/quality-aware-fusion-diagnostic#installation)

**[ReliaGate](https://github.com/jadenmoon27/reliagate-wellcomp2026) · UbiComp Companion 2026, WellComp Workshop**

I built ReliaGate to decide when to report a wearable stress prediction. On UBFC-Phys, adding distances to training examples let the model report **187 more predictions with 11 fewer errors** than the version without those distances.

[Paper](https://arxiv.org/abs/2608.15951) · [Verify the results from aggregate data](https://github.com/jadenmoon27/reliagate-wellcomp2026#quick-verification)

In my honors thesis, [SensorAssess](https://jadenmoon27.github.io/research/#sensorassess), I test whether heart rate and step counts improve predictions of survey responses beyond what the question and sensor availability already reveal.

[Website](https://jadenmoon27.github.io/) · [Publications](https://jadenmoon27.github.io/publications/) · [CV](https://jadenmoon27.github.io/cv/)
