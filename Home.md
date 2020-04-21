👮 🚓 💻 📈  
**< insert catchey graphic />**

1. [What is the crime_sim_toolkit?](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki#what-is-the-crime_sim_toolkit)
2. [What is the crime_sim_toolkit for?](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki#what-is-the-crime_sim_toolkit-for)
3. [How does the crime_sim_toolkit simulate crime events?](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki#how-does-the-crime_sim_toolkit-simulate-crime-events)
4. [Explore](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki#Explore)

## What is the crime_sim_toolkit?

The crime_sim_toolkit is a python package that originated from a joint [Alan Turing Institute](https://www.turing.ac.uk/research/research-projects/agent-based-models-police-resourcing-and-demand) and [Leeds Institute of Data Analytics](https://lida.leeds.ac.uk/research-projects/forecasting-the-future-of-policing/) project formulated by [Dr. Dan Birks](https://essl.leeds.ac.uk/law/staff/261/dr-daniel-birks) at the University of Leeds. It focuses on generating simulations of crime demand, using alternate methodologies, that can then be used as an input into an agent based model of police supply.

## What is the crime_sim_toolkit for?

The toolkit is designed as an open source tool for researchers to use to generate simulations of crime data within the UK. These could then be used as inputs for an agent based model of police supply to better model how police supply is allocated to changes in demand.

## How does the crime_sim_toolkit simulate crime events?

Currently, the toolkit has two methodologies for simulating crime events in a simulated year.

1. [Poisson_sim](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#poisson_sim) - takes historic crime data for a given day/week within a given month for a given geographical location (LSOA/police force area) and randomly samples from a distribution created for those given conditions from historical data. It performs this for an entire years worth of data based on the input data.

2. [Microsim](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works#microsim) - this works through the Microsimulator class which takes historic police data containing demographic data on the victim as seed data. This data is converted into a transition probability table of the approximate risk of victimisation of an individual of a given demographic class in a given month. A synthetic population created from the [SPENSER project](https://github.com/nismod/ukpopulation) is then loaded into a Microsimulator instance for the chosen year to simulate. The Microsimulator instance then runs a simulation using the transition probabilities and the synthetic population to create a simulation of crime events in that year.

## Explore

Find out more about whats in this wiki.

* [Getting started](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/Getting-started) - installing the toolkit
* [How it works](https://github.com/Sparrow0hawk/crime_sim_toolkit/wiki/How-it-works) - guide to the methodologies of the toolkit
* 