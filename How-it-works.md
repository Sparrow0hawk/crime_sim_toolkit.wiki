## Introduction

This page outlines the different methodologies used in the toolkit.

## Contents

1. [Poisson_sim](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#poisson_sim)
    1. [Abstract](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#abstract)
2. [Microsim](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#microsim)
    1. [Abstract](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#abstract-1)
    2. [Practicalities](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#practicalities)
    3. [Initialisation](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#initialisation)
    4. [Generating probabilities](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#generating-probabilities)
    5. [Running the simulation](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#running-the-simulation)
    6. [Expected output](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#expected-output)
    7. [Future work](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#future-work)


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
1. Crime data released by the [UK Police](https://data.police.uk/) does not include victimisation data
2. Crime data released by the [UK Police](https://data.police.uk/) is listed into 15 very broad crime types
3. Police recorded crimes do not account for all crime experienced in the UK
4. Census data on demography is only captured during census years (last census 2011)

We initially looked to address these issues:
1. Whilst the Microsimulator was built with research projects in mind where investigators have access to Police data containing real victimisation data initial work created dummy demographic data for real police records. This was achieved by taking the synthetic population and calculating the different proportions of demographic subgroups then using those proportions allocating victim characteristics to each crime report randomly using the proportions as the weights for the randomisation. Examples of this are shown in this [notebook](https://github.com/Sparrow0hawk/crime_sim_toolkit/blob/master/data_manipulation/microsim_dataGeneration.ipynb) and this [script](https://github.com/Sparrow0hawk/crime_sim_toolkit/blob/master/examples/HPC/sge_scripts/util_script.py).

2. In order to represent more specific crime descriptions the utility function `populate_offence` was created. This uses data from [gov.uk](https://www.gov.uk/government/statistics/police-recorded-crime-open-data-tables) to map between 132 crime descriptions and the 15 crime types from the Police UK data. Using this [notebook](https://github.com/Sparrow0hawk/crime_sim_toolkit/blob/master/data_manipulation/MappingCrimeCat2CrimeDes.ipynb) the categories were mapped together into a reference file. This is used to match a crime type to a crime description which is randomly allocated based on the proportion of crime descriptions in the Police Force Area.

3. This is a key area of future work. Initially, because of the availability of police recorded crime data the toolkit is biased towards producing results that mimic police recorded data. However, a key element of future work will look at incorporating alternate data sources including the [Crime Survey of England and Wales](https://www.ons.gov.uk/surveys/informationforhouseholdsandindividuals/householdandindividualsurveys/crimesurveyforenglandandwales).

4. The [UKpopulation package](https://github.com/nismod/ukpopulation) allows for the generation of population projections for non-census years for specific local authorities in the UK from census data. These population projections (subsequently refered to as synthetic populations) also contain demographic data for individuals in the population making them ideal data sources for the microsimulation workflow.

### Initialisation

To get started we need some data! Specifically, we need seed data in the form of crime reports for a given year that contain demographic data (age, sex and ethnicity) and a synthetic population of individuals for the same year. 

In this explanatory example we will run through the workflow of using the Microsimulator to simulate crime in the year 2018 in West Yorkshire, using a synthetic population from 2017 and crime data from 2017 as seed data. As noted in [Practicalities](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#practicalities) police recorded crime data is not published with victim data so dummy demographic characteristics were added as described above.

To begin we instanstiate an empty Microsimulator object.
```{python}

```

### Generating probabilities

### Running the simulation

### Expected output

### Future work
