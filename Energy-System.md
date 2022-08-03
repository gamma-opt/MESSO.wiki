The energy system consists of the following _system object classes_.

## Nodes
There are five **nodes** representing the following regions:
* **BAL**: the Baltic countries, including Estonia, Latvia and Lithuania
* **DEN**: Denmark
* **FIN**: Finland
* **NOR**: Norway
* **SWE**: Sweden

For each _regional node_, there is a corresponding _emissions node_ that represents the emissions of the respective region in tons of CO<sub>2</sub>. 

Furthermore, there is a general node for _fuel_, which provides unlimited fuel for almost all units, although the fuel price differs between different units.
The only exception for fuel are _water reservoirs_. These are modeled with a node that has its own state and inflow. More about that in ...

## Connections
The **connections** between the regional nodes are as follows:
* BAL - DEN: 1095 km
* BAL - FIN: 695 km
* BAL - SWE: 1120 km
* DEN - NOR: 834 km
* DEN - SWE: 908 km
* FIN - NOR: 1044 km
* FIN - SWE: 746 km
* NOR - SWE: 326 km

The distances were roughly estimated based on the geographic centers of the regions.

![layout_connections-1](https://user-images.githubusercontent.com/57968419/182362478-7d1a4b97-3b6c-43ef-b08c-87f6bf26cf1d.jpg)

## Units
The **units** in the model represent a collection of the capacities of all power plants in a given category. The categories were chosen as follows:
* Biomass
* Fossil Brown coal/Lignite
* Fossil Coal-derived gas
* Fossil Gas
* Fossil Hard coal
* Fossil Oil
* Fossil Oil shale
* Fossil Peat
* Geothermal
* Hydro Pumped Storage
* Hydro Water Reservoir
* Hydro Run-of-river and poundage
* Marine
* Nuclear
* Other
* Other renewable
* Solar
* Waste
* Wind Offshore
* Wind Onshore

![layout_units-1](https://user-images.githubusercontent.com/57968419/182362484-2b6c84bc-dede-4b9d-94fe-ac6866b5f76e.jpg)

## Commodities
The **commodities** in the model are _electricity_, _fuel_ and _water_. However, they are currently not being used. Commodities are usually employed as a tradable good for energy flows. Accordingly, one should divide fuel more precisely into oil, gas, etc., if the use of these is required.
