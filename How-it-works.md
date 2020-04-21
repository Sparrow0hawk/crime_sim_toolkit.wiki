## Introduction

This page outlines the different methodologies used in the toolkit.

## Contents

1. [Poisson_sim](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#poisson_sim)
2. [Microsim](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#microsim)
    1. [Abstract](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#microsim#abstract)
    2. [Practicalities](
    3. [Initialisation](
    4. [Generating probabilities](
    5. [Running the simulation](
    6. [Expected output]
    7. [Future work](


## Poisson_sim

### Abstract

The `Poisson_sim` class can be instantiated as shown below. On instantiation it will convert the input data into count data and pseudo-randomly apply days or weeks to the data depending on the `timeframe` argument.

```{python}
import crime_sim_toolkit.poisson_sim as Poisson_sim


sim_week = Poisson_sim.Poisson_sim(
                               # specify the local authorities to look at (all five for West Yorkshire here)
                               LA_names=['Kirklees','Calderdale','Leeds','Bradford','Wakefield'],
                               # specify the path to the top level directory containing PoliceUK data
                               directory='/root/crime_sim_toolkit/sample_data',
                               # this can either be Day or Week
                               timeframe='Day',
                               # do you want to aggregate data to Police Force
                               aggregate=True)

# view the head of the generated pandas dataframe
sim_week.data.head()

datetime 	Crime_type 	LSOA_code 	Counts
0 	2017-01-01 	Anti-social behaviour 	West Yorkshire 	147
1 	2017-01-01 	Bicycle theft 	West Yorkshire 	7
2 	2017-01-01 	Burglary 	West Yorkshire 	65
```

This will create an object that contains the PoliceUK data formated into counts by crime type, by LSOA (or Police force) by timeframe. Forecasts can be generated using this transformed past data as shown in the [example notebooks](https://github.com/Sparrow0hawk/crime_sim_toolkit/tree/master/examples).


## Microsim

### Abstract

Understanding how police supply responds to changing demand is crucial with ever greater pressures on the police force. Computational models offer a potential way of replicating the complex interdependencies that exist in police supply. This project generated a proof-of-concept method for simulating police demand on a day-by-day basis as an input for an agent based model. In particular, this work looked to use a microsimulation technique that involved using seed data on victimisation to generate transition probability tables of likelihood of victimisation for specific crimes and then apply those probabilities day-by-day to a synthetic population to generate a years worth of simulated crime data.

### Practicalities

When starting out working on this feature it was important to account for some real-world limitations:
*   Crime data released by the [UK Police](https://data.police.uk/) does not include victimisation data
*   Crime data released by the [UK Police](https://data.police.uk/) is listed into 15 very broad crime types
*   Police recorded crimes do not account for all crime experienced in the UK
*   Population data for non-census years is determined using population projections

### Initialisation

### Generating probabilities

### Running the simulation

### Expected output

### Future work
