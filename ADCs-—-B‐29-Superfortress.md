# Versions and Variants

## B-29A

- [ADC for B-29A](https://github.com/alanwatsonforster/apxo/blob/main/apxo/aircraftdata/B-29A.json)

## RB-29A
  
- [ADC for RB-29A](https://github.com/alanwatsonforster/apxo/blob/main/apxo/aircraftdata/RB-29A.json)

# Creation of ADC

The B-29 is presented scenario K-4 of TSOH as an aircraft with special flight rules:

 - EZ turns only.
 - Slide maneuvers only
 - Moves at speed 3.0 or 2.0, if H or C damaged.
 - Gain 0.2 or lose 1.0 altitudes per turn at no cost in FPs.
 - Visibility = 10
 - Vulnerability = +2
 - Size = -2
 - Ceiling = 40
 - Defensive guns with to-hit rolls of 2/1/1, modified by -1 if firing in the 60- arc, target size, and -1 for each additional bomber attacking. Attack rating = 2. Unlimited ammunition. Defensive guns can fire twice per turn, but only once offensively.

I have created an ADC to allow it to be used with normal flight rules. It gives very similar performance, except that when climbing one FP is used as a VFP rather than a HFP.

- Restrictions. UD, VD, ZC, and VC are forbidden. SC and SD may only use 1 VFP per turn. SD may only lose 1 altitude level per VFP. Limited to power level N (i.e., cruise speed in level flight) with H or C damage.

- Power. The B-29 has four times the weight of a B-26 but only twice the power. I therefor assume half the power of the B-26 (so 0.5 at FT, regardless of configuration) and a similar fade above a speed of 2.5. This gives an acceleration of about 0.5 in four turns at speed 2.5 or less and 0.5 in eight turns at speed 3.0 or more.

- Cruise speed. Wikipedia gives a cruise speed of 220 mph, so I adopt 2.0.

- Climb speed. The "B-29 Combat Crew Manual" (referenced on the Wikipedia page) states on pages III-4 and III-5 that the optimum speed for climbing is 200 mph.

- Fuel consumption. I assume twice the fuel consumption of the B-26.

- Fuel. The SAC gives a maximum fuel of 54,900 lb = 2750 fuel points. At normal power, this gives an endurance of about 23 hours in good agreement with the SAC.

- Turns Rates. In [a27bf43](https://github.com/alanwatsonforster/apxo/commit/a27bf43c7f8096a1b6805103298aa698fdac79b3), I allow TT when CL and EZ otherwise. See the discussion in [[https://github.com/alanwatsonforster/apxo/wiki/ADCs — Bombers]]. I assume 1.0 DPs for this turn.

- Configurations. The SAC gives various example missions with differing bomb loads (10,000 to 20,000) but the same take-off weight of 140,000 lb (i.e., more or less fuel according to the bomb load) but similar combat weights of about 100,000 lb. It also gives a no-bombs mission in which characteristics are given for 85,000 lb, only about 10,000 above empty weight.
  - 140,000 lb = DT
  - 100,000 lb = 1/2
  - 85,000 lb = CL

- Range. With 10,000 lb bomb load and 25,000 ft bombing run = 1800 nm = 2000 miles. With 20,000 lb bomb load and 25,000 ft bombing run = 1400 nm = 1600 miles. In both case, the B-29 will be 1/2 just before dropping bombs and CL just after dropping bombs.

- Modified configuration rules: Sum the weight of bombs and fuel. If 110,000 lb or more then DT. If 90,000 lb or less then CL. Otherwise 1/2. 

- We then have a ceiling (500 ft/m) of:
  - DT = 20
  - 1/2 = 36
  - CL = 39

- Climb rate
  - 1/2 at SL = 1600 ft/min = 0.33 level/turn
  - 1/2 at 25,000 ft = 1300 ft/min = 0.26 level/turn
  - 1/2 at 30,000 ft = 1200 ft/min = 0.24 level/turn
  - CL at SL = 2140 ft/min = 0.43 level/turn
  - DT at SL = 500 ft/min = 0.10 level/turn

- Mean climb rate
  - DT from SL to 10 = 23.5 min = 0.085 level/turn
  - 

- Dive Speeds. Since the aircraft can lose at most 1 altitude level per turn, the dive speed is irrelevant. 

- Max Speeds. Wikipedia states that the maximum speed is 357 mph. - Speed from the SAC at combat weight (CL)
  - 270 kt = 310 mph at LO (1-8)
  - 290 kt = 330 mph at ML (9-16)
  - 320 kt = 370 mph at MH (17-25)
  - 340 kt = 390 mph at HI (26-35)
  - 320 kt = 370 mph at VH (36-45)
  Speed from SAC at maximum weight (DT)
  - 259 kt = 300 mph at ML

- Min Speeds. Wikipedia states that the stall speed is 100 mph. I assume this is for CL. For other aircraft, this often increases by 0.5 going to HI/CL or DT/LO and something in between for 1/2.

- Climb Rate. Climb rate from SAC at combat weight (CL)
  - 1250 ft/min = 0.25 at LO/ML/MH.
  - 1000 ft/min = 0.20 at HI.
  - 500  ft/min = 0.10 at VH
  Climb rate at maximum weight (assume maximum power gives twice climb rate at normal power)
  - 1000 ft/min = 0.20 at LO
  - 500  ft/min = 0.10 at ML/MH

- Bomb load. Maximum of 20,000 lb.
  - 4 x 4,000 lb GP
  - 8 x 2,000 lb GP (16 load points)
  - 12 x 1,600 lb AP
  - 12 x 1,000 lb GP (18 load points)
  - 40 x 500 lb GP (40 load points)

- Configuration. The AP model has configuration determined by weapons and other stores. This is not really applicable to the B-29, which takes off with about 45,000 lb of fuel and 10,000-20,000 lb of bombs. The SAC gives an empty weight of 72,000 lb, a typical take-off weight of 140,000 lb, a typical landing weight of 84,000 lb, and a typical combat weight of 100,000 lb (excluding the bomb load).

- We will assume: CL = 6 (e.g., 1-3 x 2,000 lb), 1/2 = 12 (i.e., 3-6 x 2,000 lb). The maximum load is 20,000. Added in 
[8d6468e](https://github.com/alanwatsonforster/apxo/commit/8d6468eb73ac4a720c9c14c1f3ededefaf291c6c).

The guns are specified as .50 cal M2 in [a991a31](https://github.com/alanwatsonforster/apxo/commit/a991a319883ecea905eb193d1c445657320b6e88) (Wikipedia). 
Third .50 cal in tail, replacing the 20 mm M2, added in [571fa22](https://github.com/alanwatsonforster/apxo/commit/571fa22f640b09fc04bc0c51e12ac17eb69bde2c) for Korean War aircraft (Dorr, ch. 1).

# Operational History

# Bibliography

- Dorr, B-29 Superfortress Units of the Korean War, Osprey Press
- [SAC](https://www.avialogs.com/aircraft-b/boeing/item/3589-b-29asuperfortressstandardaircraftcharacteristics-19april1950)
- [Wikipedia](https://en.wikipedia.org/wiki/Boeing_B-29_Superfortress)

# Notes

## Ranges

- Yokota to Andung = 550 miles
- Kadena to Andung = 970 miles

The max bombs radius is 1600 miles, so B-29 missions in Korea could be max bombs. This is confirmed by some of the specific bomb loads mentioned by Dorr.

# Loads 

In the SAC, the combat weight is the weight over the target after dropping bombs.

- Basic mission: expend 28,500 lb of fuel to target, drop 10,000 lb bombs, expend 17,200 lb returning, have 4600 lb reserve. Load before dropping bombs is 31,800 lb. Load after is 21,800 lb.
- Max bombs mission: expend 23,100 lb of fuel to target, drop 20,000 lb of bombs, expend 13,400 lb returning, have 3700 lb reserve. Load before dropping bombs is 37,100 lb. Load after is 17,100 lb.
- Ferry: about 5,000 lb of fuel

Note that the load before and after dropping bombs changes only by about 5,000 lb.

I propose that the scenario determine the load options, either explicitly or implicitly by giving a load-equivalent for the return fuel.

- Return mission: DT = before dropping, 1/2 = after dropping, CL = before landing
- One-way mission: 1/2 = before dropping, CL = after dropping

Using 1 load point = 1000 lb or 50 fuel points,

- Basic: 31 before and 21 after
- Max bombs: 37 before and 17 after
- Ferry: 5

Approximately:

- Basic: 20 points of fuel and 10 points of bombs
- Max bombs: 15 points of field and 20 points of bombs
- Ferry 5:

Limits:

- CL if < 10
- 1/2 if < 25

Return mission requires 15 points of fuel.



- Max bombns

With this interpretation, 

- DT = 110,000 lb or more
- 1/2 = combat weight for normal mission (about 95,000 to 105,000 lb)
- CL = combat weight for ferry mission (about 85,000 lb)



