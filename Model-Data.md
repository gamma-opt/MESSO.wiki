All of the data used by the model is in the folder `model-data`. It contains the following folders and files.

## Demands
`\demands`: hourly electricity demands (MWh) of each region in 2018.

**Source**: [ENTSO-E](https://transparency.entsoe.eu/).

## Renewable Energy
`\global-energy-gis`: renewable energy data for 2018, created using [GlobalEnergyGIS.jl](https://github.com/niclasmattsson/GlobalEnergyGIS). 

The model currently uses hourly data on _solar_, _offshore_ and _onshore wind availability_ (%) as well as monthly data on _run-of-the-river hydroelectricity_ (MWh).

_Note:_ It is currently not possible to implement renewable energy targets as a share of the demand, only as an absolute value (see [the docs](https://spine-tools.github.io/SpineOpt.jl/latest/advanced_concepts/cumulated_flow_restrictions/#Limiting-the-cumulated-flow-of-a-unit-group-by-a-share-of-the-demand) and [this discussion](https://github.com/spine-tools/SpineOpt.jl/issues/533)). Therefore, there are currently no renewable energy targets implemented.

## Capacities
`\all_capacities.xlsx`: total capacities (MW) of all power plants in given categories for each region.

**Main sources**: [ENTSO-E](https://transparency.entsoe.eu/) for main installed capacities.\
**Additional sources**:
- Adjustments for Sweden [1](https://www.scb.se/contentassets/6f9dcff961bf4b2981ea8b4058ad711f/en0105_2020a01_sm_en11sm2101.pdf) and [2](https://iea-pvps.org/wp-content/uploads/2020/01/NSR_Sweden_2018.pdf) (solar PV).
- Pumped-storage hydro (PSP) in Norway: [1](https://mdpi-res.com/d_attachment/energies/energies-13-04918/article_deploy/energies-13-04918-v2.pdf?version=1601001709) and [2](https://www.hydropower.org/country-profiles/norway).
- PSP in Lithuania (represents the entire Baltic): [1](https://ignitisgamyba.lt/en/our-activities/electricity-generation/kruonis-pumped-storage-hydroelectric-plant-the-kpshp/4188) and [2](https://tyndp.entsoe.eu/tyndp2018/projects/storage_projects/1009).
- Thermal generator flexibility: [IRENA report 2019](https://www.irena.org/-/media/Files/IRENA/Agency/Publication/2019/Sep/IRENA_Flexibility_in_CPPs_2019.pdf?la=en&hash=AF60106EA083E492638D8FA9ADF7FD099259F5A1) (Table 1).

## Generation Technologies
`\gen_technology.xlsx`: a variety of data on the different generation technologies, including costs, efficiency, emissions, etc.\
_Note:_ also contains separate sheets for hydro reservoirs and carbon tax.

**Main source**: [Schröder, 2013](https://www.diw.de/de/diw_01.c.457880.de/publikationen/data_documentation/2013_0068/current_and_prospective_costs_of_electricity_generation_until_2050.html), [JRC ETRI 2014](https://publications.jrc.ec.europa.eu/repository/handle/JRC92496), [Danish Energy Agency](https://ens.dk/en/our-services/projections-and-models/technology-data).\
**Additional sources**: [Aalto University](https://acris.aalto.fi/ws/portalfiles/portal/42817962/Kan_The_Cost.1_s2.0_S0360544220301225_main.pdf) (additional data),
[IPCC 2006 default](https://www.ipcc-nggip.iges.or.jp/EFDB/find_ef.php?reset=) for emission factors,
[Lappeenranta University](https://lutpub.lut.fi/bitstream/handle/10024/39685/isbn9789522145888.pdf;jsessionid=48E53C895029A442001B7F380BCC51BB?sequence=1) (peat), 
[EASAC](https://easac.eu/fileadmin/PDF_s/reports_statements/Study.pdf) (oil shale).

## Water Reservoirs
`\hydro_inflow.xlsx`: weekly data (averaged on an hourly basis) on the energy equivalent of water inflow to reservoirs.

Water reservoirs are modelled differently in our model than in other generation technologies. The reservoirs are represented as nodes that have a state. This state corresponds to a certain amount of energy, which is ultimately the amount of water in all reservoirs. This state is fixed at the beginning and end of the model period, using real values as a reference. The inflow of water to the reservoirs is implemented as negative demand.

**Sources**: [Reservoir inflow Norway](https://www.researchgate.net/publication/222532951_Why_has_the_Nordic_electricity_market_worked_so_well),
[Reservoir inflow Sweden](https://www.energiforetagen.se/globalassets/energiforetagen/statistik/kraftlaget/power-situation-sweden-weekly-report.pdf),
[Reservoir levels](https://www.nordpoolgroup.com/en/Market-data1/Power-system-data/hydro-reservoir1/NO/Hourly/?view=table).

## General Model Parameters
`\model_parameters.xlsx`: general model parameters (model duration, temporal resolution, etc.) and transmission data.

The model horizon is currently set to one year (2018), with an hourly temporal resolution. Options for rolling schedule (`roll_forward`) are available.
