# Network Disease Simulation Framework

## Description:
Code to simulate a disease process on a network of individuals

## Usage:
run_disease_network_simulation(
       timesteps,
       contact_network,
       model_structure,
       beta,
       sigma = 0,
       gamma,
       xi = 0
     )
     
## Arguments:
**timesteps**
: the integer number of timesteps to take in the simulation

**contact_network**
: a tidygraph representation of a binary directed or
undirected network of contacts between individuals, or a
square adjacency matrix that will be converted into a
tidygraph

**model_structure**
: choice of compartmental model to simulate choices1
currently include SI(S), SIR(S), and SEIR(S), provided as a
string (e.g. "SIS")

**beta**
: the infection rate: transition rate for S -> I/E

**sigma** *(optional)*
: the disease progression rate: transition from E -> I if there
is an exposed class. Defaults to 0. Note this means if an E
class is present and this parameter is not adjusted, then the
E class will be a sink.

**gamma**
: the recovery rate: transition rate for I -> S/R (set to 0 for SI)

**xi** *(optional)*
: the immunity-loss rate: transition from R -> S. Defaults to
0. Note this means that if the model structure is SIRS or
SEIRS and this parameter is not adjusted, then will behave as
if it were SIR or SEIR, respectively

## Value:
a tibble with three columns containing a timeseries showing the
number of nodes in each disease class over the time of the
simulation

## Note:
The dynamical parameters (beta, sigma, gamma, and xi) dictate
transitions between the classes specified by the model structure.
If set to 0, individuals never leave a class. if set to 1,
individuals always leave the class in the following timestep.

## Author(s):
Matthew J. Michalska-Smith

## Examples:
``` r
contact_network <- play_erdos_renyi(50, 0.4, directed=FALSE)
timeseries <- run_disease_network_simulation(50, contact_network, "SIR", beta=0.1, gamma=0.1)
ggplot(timeseries) +
  aes(x=time, y=n, colour=status) +
  geom_line(size=1) +
  scale_colour_brewer(palette="Dark2") +
  theme_bw()
```

![](https://i.imgur.com/ymnebmL.png)

<sup>Created on 2020-03-04 by the [reprex package](https://reprex.tidyverse.org) (v0.3.0)</sup>