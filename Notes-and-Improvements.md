This page contains a few helpful notes as well as several approaches to improve and extend the model in the future.

## Missing Parameters

* Ramping: 
[`ramp_down_limit`](https://spine-project.github.io/SpineOpt.jl/latest/concept_reference/Parameters/#ramp_down_limit), 
[`ramp_up_limit`](https://spine-project.github.io/SpineOpt.jl/latest/concept_reference/Parameters/#ramp_up_limit), 
[`ramp_down_cost`](https://spine-project.github.io/SpineOpt.jl/latest/concept_reference/Parameters/#ramp_down_cost), 
[`ramp_up_cost`](https://spine-project.github.io/SpineOpt.jl/latest/concept_reference/Parameters/#ramp_up_cost)
* Shut-down and start-up costs: 
[`shut_down_cost`](https://spine-project.github.io/SpineOpt.jl/latest/concept_reference/Parameters/#shut_down_cost), 
[`start_up_cost`](https://spine-project.github.io/SpineOpt.jl/latest/concept_reference/Parameters/#start_up_cost)
* Renewable energy targets: [`min_total_cumulated_unit_flow_to_node`](https://spine-project.github.io/SpineOpt.jl/latest/concept_reference/Parameters/#min_total_cumulated_unit_flow_to_node) (see also [object groups](https://spine-project.github.io/SpineOpt.jl/latest/concept_reference/the_basics/#Introduction-to-groups-of-objects)) \
_Note:_ It’s currently not possible to implement renewable energy targets as a share of the demand, only as an absolute value (see [here](https://spine-project.github.io/SpineOpt.jl/latest/advanced_concepts/cumulated_flow_restrictions/#Limiting-the-cumulated-flow-of-a-unit-group-by-a-share-of-the-demand)).
* Investment Optimization (more on that below): \
[`unit_investment_cost`](https://spine-project.github.io/SpineOpt.jl/latest/concept_reference/Parameters/#unit_investment_cost) (for new unit investments, annualised - use [EAC formula](https://gamma-opt.github.io/EnergySystemModeling.jl/dev/#:~:text=equivalent%20annual%20cost%20(EAC))), \
[`unit_investment_lifetime`](https://spine-project.github.io/SpineOpt.jl/latest/concept_reference/Parameters/#unit_investment_lifetime) (only as long as model duration, not the actual lifetime), \
more parameters in `gen_technology.xlsx`.

## Investment Optimization

Currently not implemented, but most necessary parameters can be found in `gen_technology.xlsx`. The [Spine Documentation](https://spine-project.github.io/SpineOpt.jl/latest/advanced_concepts/investment_optimization/) has good explanations on how it works.

## Working with Hydro

An important note when working with **water reservoirs** is that the `fix_node_state` parameter should be adjusted to the _model start and end_. For this purpose, simply adjust the _reservoir content_ in `hydro_inflow.xlsx` for the respective times.
(_Note:_ this might lead to infeasibility, so set them to sensible values.)

Furthermore, **pumped-storage hydroelectricity** is currently implemented very inaccurately, since full capacity is available constantly and no energy is required for pumping. In the current model, pumped-storage hydroelectricity exists only in the Baltic States, representing a power plant in Lithuania ([Kruonis Pumped Storage Hydroelectric Plant (KPSHP)](https://ignitisgamyba.lt/en/our-activities/electricity-generation/kruonis-pumped-storage-hydroelectric-plant-the-kpshp/4188)). To model this more precisely, two nodes should be added for the upper and lower reservoir as well as a unit for the pump.

## Rolling

The parameter [`roll_forward`](https://spine-project.github.io/SpineOpt.jl/latest/concept_reference/Parameters/#roll_forward) (see `model_parameters.xlsx`) controls how much the optimization window rolls forward in a rolling horizon optimization. It might be interesting to compare different rolling durations and their errors (with respect to the full model duration) to reduce the required time for optimization.

## Using different solvers

The `Run SpineOpt` tool can be edited to use e.g. different solvers. The following example shows how to use [Gurobi](https://www.gurobi.com/). Other solvers follow a similar form.
```
using SpineOpt
using Gurobi
using JuMP

run_spineopt(
    ARGS...,
    mip_solver=optimizer_with_attributes(
        Gurobi.Optimizer
        ),
    lp_solver=optimizer_with_attributes(Gurobi.Optimizer)
)
```

