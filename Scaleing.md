The default is not to Scale the histograms, but you can scale a individual input using rescale_signal(factor), or rescale all signals or all signals and background for eg a luminosity via:

Hypothesis.set_luminosity_and_scale_signal(luminosity)
for signal or:
Hypothesis.set_luminosity_and_scale_all(luminosity)
For all signal and background.

Please be aware that if you scale the signal efficiency to 1pb the output will be in pb. If you scale to 1fb the output will be in fb. If you scale the signal to correct cross section, the output will be a factor w.r.t. this cross section.
 