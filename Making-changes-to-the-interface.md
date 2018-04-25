The interface of ETLocal is available in the [`interface_elements`](https://github.com/quintel/etlocal/tree/gql-experiment/config/interface_elements) folder. It's roughly split up into 'main sections' (like: 'general', 'households' etc.) and sub-sections (for example: 'households_energy_demand').


## Basics

Every file is in YAML-format and look like this:

```yaml
key: households_energy_demand
groups:
  - items:
      households_final_demand_electricity_demand:
        unit: TJ
      households_final_demand_network_gas_demand:
        unit: TJ
      households_final_demand_steam_hot_water_demand:
        unit: TJ
      households_final_demand_wood_pellets_demand:
        unit: TJ
      households_final_demand_crude_oil_demand:
        unit: TJ
      households_final_demand_coal_demand:        
        unit: TJ
```

The `key` is a name of the menu item. The `groups` tag allows you to define an array of items. This renders as:

![](https://i.imgur.com/sg1ANLi.png)

*The units are set through a [translation file](https://github.com/quintel/etlocal/blob/master/config/locales/en_units.yml).

## Headers

Within the `groups` tag you're also allowed to set `header`-tags:

```yaml
groups:
  - header: local_production
    items:
      households_solar_pv_solar_radiation_demand:
        unit: TJ
      households_final_demand_solar_thermal_demand:
        unit: TJ

  - header: heat_network_supply
    items:
      households_collective_chp_network_gas_demand:
        unit: TJ
      households_collective_chp_wood_pellets_demand:
        unit: TJ
      households_collective_chp_biogas_demand:
        unit: TJ
      households_collective_geothermal_demand:
        unit: TJ
```

This allows you to add a header between two series of items.

## Items

Items are either direct 'sparse graph' keys (i.e. a one-to-one match) or they are not (will come back to this later). 

A direct one-to-one sparse graph key is recognizeable in that the key directly relates to a Node or an Edge in Atlas in combination with an attribute. For example, if I want to update the demand of `households_collective_geothermal` node. I'd write `households_collective_geothermal_demand`. 

The other option is to define a custom item key, like `etlocal_magic_input`. This key is than useable within [sparse graph queries](https://github.com/quintel/etsource/wiki/Sparse-graph-queries). 