# Versions and Variants

## B-50D

- [ADC](https://github.com/alanwatsonforster/apxo/blob/main/apxo/aircraftdata/B-50D.json)

ADC uploaded by Thomas Russ "Yahoo Legacy/AirPowerUploads/ADCs/ADC B50.doc" in the airpower.io files area.

# Modifications

## Turn Rate

The original ADC allows HT at all configurations. This seems unlikely when we consider other bombers:
- B-26: HT in all configurations and BT when CL.
- B-29: special flight rules in TSOH allow only EZ turns, but the aircraft is presumably at least 1/2.
- B-52: HT only when CL.
- B-57: HT in all configurations and BT when CL or 1/2.
- B-66: HT in all configurations.
- Tu-14: HT when CL or 1/2.
- Tu-16: HT at all configurations.
- Il-28: HT at all configurations.

The aircraft that can do HT in all configurations are either two-engined medium bombers or have their engines buried in their wing roots (Tu-16).

Let's assume the B-50 can HT when CL and otherwise TT. I have implemented this in [71c4d5a](https://github.com/alanwatsonforster/apxo/commit/71c4d5a405bc68c2a539c2618bf2c6e86f88a380).

If we knock down the B-29 one notch, it can TT when clean and otherwise EZ.

# Operational History

In service June 1948 (Wikipedia).


# Bibliography

- [Wikipedia](https://en.wikipedia.org/wiki/Boeing_B-50_Superfortress)