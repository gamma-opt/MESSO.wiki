All of the data used by the model is in the folder `model-data`. It contains the following folders and files.

## Demands
`\demands`: hourly electricity demands (MWh) of each region in 2018.

**Source**: [ENTSO-E](https://transparency.entsoe.eu/).

## Renewable Energy
`\global-energy-gis`: renewable energy data for 2018, created using [GlobalEnergyGIS.jl](https://github.com/niclasmattsson/GlobalEnergyGIS). 

The model currently uses hourly data on _solar_, _offshore_ and _onshore wind availability_ (%) as well as monthly data on _run-of-the-river hydroelectricity_ (MWh).

_Note:_ It is currently not possible to implement renewable energy targets as a share of the demand, only as an absolute value (see [here](https://spine-project.github.io/SpineOpt.jl/latest/advanced_concepts/cumulated_flow_restrictions/#Limiting-the-cumulated-flow-of-a-unit-group-by-a-share-of-the-demand)). Therefore, there are currently no renewable energy targets implemented.

## Capacities
`\all_capacities.xlsx`: total capacities (MW) of all power plants in given categories for each region.

**Sources**: [ENTSO-E](https://transparency.entsoe.eu/), adjustments for Sweden made using [this](https://www.scb.se/contentassets/6f9dcff961bf4b2981ea8b4058ad711f/en0105_2020a01_sm_en11sm2101.pdf).

## Generation Technologies
`\gen_technology.xlsx`: a variety of data on the different generation technologies, including costs, efficiency, emissions, etc.\
_Note:_ also contains separate sheets for hydro reservoirs and carbon tax.

**Main source**: [EconStor](https://www.econstor.eu/bitstream/10419/80348/1/757528015.pdf)\
**Additional sources**: [Aalto University](https://acris.aalto.fi/ws/portalfiles/portal/42817962/Kan_The_Cost.1_s2.0_S0360544220301225_main.pdf) (additional data),
[IPCC](https://www.ipcc.ch/site/assets/uploads/2018/02/ipcc_wg3_ar5_chapter7.pdf) (emissions, see page 539),
[Lappeenranta University](https://lutpub.lut.fi/bitstream/handle/10024/39685/isbn9789522145888.pdf;jsessionid=48E53C895029A442001B7F380BCC51BB?sequence=1) (peat), 
[EASAC](https://easac.eu/fileadmin/PDF_s/reports_statements/Study.pdf) (oil shale).

## Water Reservoirs
`\hydro_inflow.xlsx`: weekly data (averaged on an hourly basis) on the energy equivalent of water inflow to reservoirs.

Water reservoirs are modeled differently in our model than other generation technologies. The reservoirs are represented as nodes that have a state. This state corresponds to a certain amount of energy, which is ultimately the amount of water in all reservoirs. This state is fixed at the beginning and end of the model period, using real values as a reference. The inflow of water to the reservoirs is implemented as negative demand.

**Sources**: [Reservoir inflow Norway](https://www.researchgate.net/publication/222532951_Why_has_the_Nordic_electricity_market_worked_so_well),
[Reservoir inflow Sweden](https://www.energiforetagen.se/globalassets/energiforetagen/statistik/kraftlaget/power-situation-sweden-weekly-report.pdf),
[Reservoir levels](https://www.nordpoolgroup.com/en/Market-data1/Power-system-data/hydro-reservoir1/NO/Hourly/?view=table).

## General Model Parameters
`\model_parameters.xlsx`: general model parameters (model duration, temporal resolution, etc.) and transmission data.

The model duration is currently set to one year (2018). The temporal resolution is one hour. The rolling duration (`roll_forward`) is set to one year.
