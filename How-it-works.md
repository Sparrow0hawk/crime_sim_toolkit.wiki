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
import crime_sim_toolkit.microsim as Microsim

simulation_0 = Microsim.Microsimulator()
```
This creates a Microsimulator object that we can build a model in for a specific geographic area based on input data. To get things started we need to provide the object with some data. We do this with the `microsim.load_data` wrapper function that calls two other load functions: `load_police_data` and `load_seed_pop`. 

The [`load_data`](https://github.com/Sparrow0hawk/crime_sim_toolkit/blob/fdc118db52536fc2df90a0d84220bd611564098e/crime_sim_toolkit/microsim.py#L25) function takes a series of arguments: a seed year (integer), a police data directory (string), a seed population data directory (string), spenser demographic columns (list of strings), police demographic columns (list of strings). These are passed to the two other load functions: `load_police_data` and `load_seed_pop` to create two attributes of the Microsimulator object: `seed_population` and `police_data`.

The [`load_police_data`](https://github.com/Sparrow0hawk/crime_sim_toolkit/blob/fdc118db52536fc2df90a0d84220bd611564098e/crime_sim_toolkit/microsim.py#L41) function takes arguments in the form of a integer for year, a string for a directory and a list of demographic columns. It loads the data file in the given directory as a pandas DataFrame and runs an additional function [`create_combined_profiles`](https://github.com/Sparrow0hawk/crime_sim_toolkit/blob/fdc118db52536fc2df90a0d84220bd611564098e/crime_sim_toolkit/microsim.py#L81) on the DataFrame. This combines the demographic columns into a new column of a single hyphen-separated values and assigns the entire new DataFrame as `police_data` attribute to the Microsimulator object.

The [`load_seed_pop`](https://github.com/Sparrow0hawk/crime_sim_toolkit/blob/fdc118db52536fc2df90a0d84220bd611564098e/crime_sim_toolkit/microsim.py#L152) function takes arguments in the form of a directory to the seed population (string) and demographic column names (list of strings). It loads this expected .csv datafile into a pandas DataFrame and also runs the [`create_combined_profiles`](https://github.com/Sparrow0hawk/crime_sim_toolkit/blob/fdc118db52536fc2df90a0d84220bd611564098e/crime_sim_toolkit/microsim.py#L81) on the DataFrame. This DataFrame is assigned as a `seed_population` attribute of the Microsimulator object.

In practise this process looks like this:
```{python}
simulation_0.load_data(
                       # we specify the seed year, this is the year from which crime probabilities are determined
                       seed_year = 2017,
                       # a string to the directory where your police data is 
                       police_data_dir = 'data/WY_police_2017.csv',
                       # a string to the directory where the population for the seed year is
                       # this is a synthetic population generated using SPENSER 
                       seed_pop_dir = 'data/sample_seed_pop.csv',
                       # the demographic columns for the seed synthetic population
                       spenser_demographic_cols = ['DC1117EW_C_SEX','DC1117EW_C_AGE','DC2101EW_C_ETHPUK11'],
                       # the columns that correspond to the demographic data in the police data
                       police_demographic_cols = ['sex','age','ethnicity']
                       )

# creating two new attributes
simulation_0.seed_population
simulation_0.police_data
```

We also need to load a synthetic population for the year we're aiming to simulate. To do this we use the [`load_future_pop`](https://github.com/Sparrow0hawk/crime_sim_toolkit/blob/fdc118db52536fc2df90a0d84220bd611564098e/crime_sim_toolkit/microsim.py#L169) function which takes three arguments: a string of the absolute path to the directory containing synthetic populations, an integer value for the year to be selected, a list of strings for the column names of demographic data in the synthetic population file. The function assumes the location of a directory containing synthetic populations produced by the [UKpopulation](https://github.com/nismod/ukpopulation) package that include in their filename a year. Using the passed path argument it will open all synthetic populations files for the given year and combine them into one large pandas DataFrame. This DataFrame is assigned as the `future_population` attribute of the Microsimulator object.

In our practise example, we have a directory `data/SPENSER_data` that contains synthetic populations produced from [UKpopulation](https://github.com/nismod/ukpopulation) package in csv format specifically for the local authorities in West Yorkshire. Loading the future population for 2019 looks as follows:
```{python}
simulation_0.load_future_pop(
                             # the directory to where synthetic populations are
                             synthetic_population_dir='data/SPENSER_data',
                             # which years population the user wishes to load
                             year=2019,
                             # the demographic columns within the dataset
                             demographic_cols=['DC1117EW_C_SEX','DC1117EW_C_AGE','DC2101EW_C_ETHPUK11'])
# creating a a new attribute
simulation_0.future_population
```

### Generating probabilities

### Running the simulation

### Expected output

### Future work
