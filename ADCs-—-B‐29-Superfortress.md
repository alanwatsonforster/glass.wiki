# B-29 Superfortress

## B-29A

- [ADC for B-29A](https://github.com/alanwatsonforster/apxo/blob/main/apxo/aircraftdata/B-29A.json)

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

I have created an ADC to allow it to be used with normal flight rules, based on the SAC and informed by the ADC for the B-26 (which used two 2,000 hp radials rather than four 2,200 hp radials). It gives very similar performance, except that when climbing one FP is used as a VFP rather than a HFP.

- Restrictions. UD, VD, ZC, and VC are forbidden. SC and SD may only use 1 VFP per turn. SD may only lose 1 altitude level per VFP. Limited to power level N (i.e., cruise speed in level flight) with H or C damage.

- Power. I assume half the power of the B-26 (so 0.5 at FT, regardless of configuration) and a similar fade above a speed of 2.5. This gives an acceleration of about 0.5 in four turns at speed 2.5 or less and 0.5 in eight turns at speed 3.0 or more.

- Cruise speed. Wikipedia gives a cruise speed of 220 mph, so I adopt 2.0.

- Climb speed. The "B-29 Combat Crew Manual" (referenced on the Wikipedia page) states on pages III-4 and III-5 that the optimum speed for climbing is 200 mph.

- Fuel consumption. I assume twice the fuel consumption of the B-26.

- Fuel. The SAC gives a maximum fuel of 54,900 lb = 2750 fuel points. At normal power, this gives an endurance of about 23 hours in good agreement with the SAC.

- Ceiling. Wikipedia gives this as 31,850 feet, but gives no indication of the load.

- Speeds. Since the aircraft can lose at most 1 altitude level per turn, the dive speed is irrelevant. Wikipedia states that the maximum speed is 357 mph and the stall speed is 100 mph.

- Configuration. The AP model has configuration determined by weapons and other stores. This is not really applicable to the B-29, which takes off with about 45,000 lb of fuel and 10,000-20,000 lb of bombs. The SAC gives an empty weight of 72,000 lb, a typical take-off weight of 140,000 lb, a typical landing weight of 84,000 lb, and a typical combat weight of 100,000 lb (excluding the bomb load).

- We will assume: DT = 115,000 to 140,000 lb (e.g., combat weight plus 15,000 lb of bombs); 1/2 = 105,000 to 115,000 lb (e.g., combat weight with 5,000 to 15,000 lb bombs); CL = 105,000 lb or less (i.e., combat weight with 5,000 or less of bombs). Assuming 500 lb bombs carried internally (so 1.0 load points each), these correspond to limits of 10 and 30. The maximum load is 20,000.

- Ceiling from SAC
  - 36,000 ft (500 ft/min) at combat weight (CL)
  - At least 30,000 ft at combat weight with 10,000 lb of bombs for mission III (1/2)
  - 24,000 ft (100 ft/min) at maximum weight (DT)

- Speed from the SAC at combat weight (CL)
  - 270 kt = 310 mph at LO (1-8)
  - 290 kt = 330 mph at ML (9-16)
  - 320 kt = 370 mph at MH (17-25)
  - 340 kt = 390 mph at HI (26-35)
  - 320 kt = 370 mph at VH (36-45)

- Speed from SAC at maximum weight (DT)
  - 259 kt = 300 mph at ML

- Climb rate at combat weight
  - 1250 ft/min = 0.25 at LO/ML/MH.
  - 1000 ft/min = 0.20 at HI.
  - 500  ft/min = 0.10 at VH

- Climb rate at maximum weight (assume maximum power gives twice climb rate at normal power)
  - 1000 ft/min = 0.20 at LO
  - 500  ft/min = 0.10 at ML/MH

- Bomb load. Maximum of 20,000 lb.
  - 4 x 4,000 lb GP
  - 8 x 2,000 lb GP (16 load points)
  - 12 x 1,600 lb AP
  - 12 x 1,000 lb GP (18 load points)
  - 40 x 500 lb GP (40 load points)

The guns are specified as .50 cal M2 in [a991a31](https://github.com/alanwatsonforster/apxo/commit/a991a319883ecea905eb193d1c445657320b6e88) (Wikipedia). 
Third .50 cal in tail, replacing the 20 mm M2, added in [571fa22](https://github.com/alanwatsonforster/apxo/commit/571fa22f640b09fc04bc0c51e12ac17eb69bde2c) for Korean War aircraft (Dorr, ch. 1).

## RB-29A
  
- [ADC for RB-29A](https://github.com/alanwatsonforster/apxo/blob/main/apxo/aircraftdata/RB-29A.json)


## Bibliography

- Dorr, B-29 Superfortress Units of the Korean War, Osprey Press
- SAC
- [Wikipedia](https://en.wikipedia.org/wiki/Boeing_B-29_Superfortress)
