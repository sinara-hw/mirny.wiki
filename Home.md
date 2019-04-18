# Mirny microwave synthesiser extension

Mirny is a low-cost wide-band PLL/VCO-based microwave frequency synthesiser.

Like [Urukul DDS Synthesiser](https://github.com/sinara-hw/Urukul/wiki) but with a VCO/PLL as the synthesizer and options for frequency double/tripler and analog frontend mezzanines.

There are a couple of things that make Mirny different from Urukul:

* Frequency changes are not agile or have high timing resolution.
* RF switch changes or attenuator changes still benefit from high timing resolution through the EEM connector.
* The output frequency range should be much wider (up to 15 GHz).

Status: hardware prototypes exist, to be funded

## Specification

* 50 MHz to 4 GHz (maybe 7 GHz) on board, 15 GHz with mezzanines.
* Digital attenuators
* RF switches
* preamplifiers
* User-defined filters
* CPLD for SPI and configuration/status routing

![Mirny](Mirny_v1.0_top_small.jpg)

