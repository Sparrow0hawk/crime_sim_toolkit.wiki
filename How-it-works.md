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
        1. [Notes on multiprocessing](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#notes-on-multiprocessing)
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
Once we have instantiated the `police_data`, `seed_population` and `future_population` attributes for our Microsimulator object we are ready to generate the transition probability table and then begin running a simulation.

### Generating probabilities

Once we've loaded the data into our Microsimulator object we can now create the transition probability table. The probability table will calculate the approximate risk of an individual of a given demographic group being the victim of a specific crime description on a day in a given month. 

These calculations are performed within the [`generate_probability_table`](https://github.com/Sparrow0hawk/crime_sim_toolkit/blob/fdc118db52536fc2df90a0d84220bd611564098e/crime_sim_toolkit/microsim.py#L104) function that takes no arguments and acts on the previously assigned object attributes. It operates with the following workflow:
1. Creates a new DataFrame of counts of Crime_descriptions for each month and demographic grouping from the original `crime_data` attribute.
2. Creates python dictionary of counts of the number individuals in each specific demographic grouping using the `seed_population` attribute.
3. Using the python dictionary and the Crime_description counts DataFrame the populations of each specific demographic grouping are mapped onto the Crime_description counts DataFrame.
4. Working solely now with the Crime_description counts DataFrame the crime counts per month per demographic group is divided by the population of that demographic group to give the rate of a given crime per individual of that demographic group in that month.
5. This new rate of a given crime per individual of a given demographic group in a given month is then divided by the number of days in that month to calculate the daily rate of a given crime per individual of a given demographic group in a given month.
6. Finally, the function assigns a DataFrame as the `transition_table` attribute that contains column headers for the Crime_description, the month, number of days in the month, the demographic grouping, the number of crime counts, and the daily rate of a given crime per individual of a given demographic group in a given month.

With the transition probability table created we can now move onto running a simulation.

```{python}
simulation_0.generate_probability_table()

simulation_0.transition_table.head()

 	Crime_description               Month    day_in_month demographic_profile crime_counts chance_crime_per_day_demo
0 	burglary residential 	        2017-01 	31 	1-1-2 	                1 	    0.000597
1 	shoplifting 	                2017-01 	31 	1-1-2 	                1           0.000597
2 	criminal damage to a vehicle 	2017-01 	31 	1-10-2 	                1           0.000529
3 	criminal damage to a dwelling 	2017-01 	31 	1-11-2 	                1           0.000556
4 	burglary residential 	        2017-01 	31 	1-13-2 	                1           0.000686
```

### Running the simulation

Now that we have used our loaded data to produce the transition probability table we can now combine that with our future population to simulate a years worth of crime events. In the Microsimulator object we run a simulation using the [`run_simulation`](https://github.com/Sparrow0hawk/crime_sim_toolkit/blob/fdc118db52536fc2df90a0d84220bd611564098e/crime_sim_toolkit/microsim.py#L217) function which takes one argument future_population which it expects to be a pandas DataFrame. In practise we should be passing the Microsimulator objects `future_population` attribute we created earlier, this argument passing is included explicitly to aid with the multiprocessing optimisation that is described below. The simulation then runs and once complete returns a pandas DataFrame object that contains the simulations results.

The [`run_simulation`](https://github.com/Sparrow0hawk/crime_sim_toolkit/blob/fdc118db52536fc2df90a0d84220bd611564098e/crime_sim_toolkit/microsim.py#L217) operates using the following workflow:
1. It begins at a top level loop for each month in the transition data table, within this loop a subset of the transition table is created for the loop month called `month_trans_table`
2. We then enter the next for loop that iterates over all the unique Crime_descriptions in the `month_trans_table`. At this stage we create a further subset of the `month_trans_table` specifically for the loop Crime_description called `month_crime` which is then converted into a python dictionary where the keys are the demographic groups and the values correspond to the daily rate of a given crime per individual of a given demographic group in a given month.
3. Next we enter the third for loop that iterates for each day in the current month. At this stage using the future_population DataFrame passed to the function we apply a lambda function along the demographic_profile column that does the following:
   1. For each element in the demographic column it maps the demographic profile to the python dictionary of demographic groups and daily risk
   2. It passes that risk value as a weight for randomly returning 1 (individual was victimised) or 1 minus the risk value as the weight for returning 0 (individual note victimised) in a `np.random.choice` call.
This creates a boolean array for each individual in the future_population corresponding to whether they were the victim of the given crime on the given day in the given month. The boolean array is used as a mask to extract the victimised individuals from the future_population. This victimised population dataset is used to update values in a results dictionary for victimised individual's IDs, the day, the month and the Crime_description based on the for loop values.

After all loops are completed the results dictionary is converted into a pandas DataFrame and returned by the function.

```{python}
simulation_output = simulation_0.run_simulation(future_population = simulation_0.future_population)

```

The nature of this process means that for real populations of many millions of people this function can run for an incredibly long time. A serious future project would be to look for alternate implementations of this algorithm to try and improve the runtime speed. To improve the performance of this function, an implementation of this function was produced that utilised the [`multiprocessing`](https://docs.python.org/3/library/multiprocessing.html) Python library, which is described in the following subsection.

#### Notes on multiprocessing

Given this implementation of the simulation relies solely on the transition probability table and does not rely on any fresh data produced over the course of the simulation run (n.b. which is a key draw back to our model, given evidence around increased likelihood of repeat victimisation after a crime event [Farrell and Pease 2001](https://www.academia.edu/download/40920798/Farrell_and_Pease_Eds_2001_Repeat_Victimization.pdf) and [Johnson et al 2007](https://link.springer.com/article/10.1007/s10940-007-9025-3)) it was possible to develop a multiprocessing implementation of the [`run_simulation`](https://github.com/Sparrow0hawk/crime_sim_toolkit/blob/fdc118db52536fc2df90a0d84220bd611564098e/crime_sim_toolkit/microsim.py#L217) method. This simply involved chunking the future_population DataFrame into equal sized section corresponding to the number of CPU cores available and running a simulation on each of those chunks on each core. The results of each of these simulation runs could then be concatenated back together once each process has completed to provide the final results DataFrame.

This process is coded into the [`run_mp_simulation`](https://github.com/Sparrow0hawk/crime_sim_toolkit/blob/fdc118db52536fc2df90a0d84220bd611564098e/crime_sim_toolkit/microsim.py#L287) function that takes no arguments and by default uses the total available number of CPU cores.

>To put this function into context, when running a simulation using historic crime data from West Yorkshire for 2017 to create the transition probability table for the 2018 population of West Yorkshire (approximately 2.3 million individuals) the simulation, running on a single node (40 cores) of the University of Leeds ARC4 High performance computer cluster, ran for 15250s (or 4 hours and 14 minutes).

### Expected output

The expected output of a simulation run is a pandas DataFrame. It should contain four columns: Month, Day, Person and crime as shown below.

```{python}
simulation_output.head()

        Month 	Day 	Person 	crime
0 	01 	2 	246575 	burglary residential
1 	01 	2 	280540 	burglary residential
2 	01 	3 	375253 	burglary residential
3 	01 	4 	353483 	burglary residential
4 	01 	5 	314092 	burglary residential
```

### Future work

Release v1.5.0 of the crime_sim_toolkit is the first release of this Microsimulator module and so there is still lots left to do and improve with regard to this approach to generating crime data.

Here is an approximate list of initial considerations for future work:
* Implementing a function to encode more specific individual risk of victimisation that tracks over time
* Increasing the sophistication of how risk is calculated
    * accounting for repeat victimisation
    * adding in spatial element, crime data exists at a perturbed spatial dimension as does the population data. The current transition probability calculation disregards geography and calculates probabilities for the entire police force area. An expanded transition probability table could be created calculating approximate risk of victimisation of a given demographic group in a given month in a given geography. N.b. this will need to be reconciled with the fact the locations of crimes does not correspond to the location where individuals live
    * taking into account more historic data in the transition probability table calculation. The current model only uses a single years worth of data leading to it overfitting simulations based on that years data
