The `.csv` files provided by Barrios were modified to conform to database table-naming conventions. As such, files being uploaded to the ISS Analysis Tool should conform to the field names listed below.

> [!IMPORTANT]
> Some files, such as `inventory_mgmt_system_consumables`, include modifications to allow for the unique id convention used on the IMS. CSV files with an `id` field populated by IMS should be modified. The column name should be changed to `ims_id` to avoid database conflicts.

## ims_consumables_category_lookup

| category_name  | category_id | module_name | module_id | unique_cat_mod_id |
|----------------|-------------|-------------|-----------|-------------------|

## iss_flight_plan_crew_nationality_lookup

| nationality | is_usos_crew | is_rsa_crew |
|-------------|--------------|-------------|

## iss_flight_plan_crew

| datedim    | nationality_category | crew_count |
|------------|----------------------|------------|

## iss_flight_plan

| datedim    | vehicle_name | port_name        | vehicle_type | eva_name                             | eva_type | eva_accuracy | event      |
|------------|--------------|------------------|--------------|--------------------------------------|----------|--------------|------------|

| rate_category                               | affected_consumable | rate        | units                     | type       | efficiency | category |
|---------------------------------------------|---------------------|-------------|---------------------------|------------|------------|----------|

## rsa_consumable_water_summary

| report_date | remain_potable_liters | remain_technical_liters | remain_rodnik_liters |
|-------------|-----------------------|-------------------------|----------------------|

## inventory_mgmt_system_consumables

| datedim         | ims_id | id_parent | id_path                                                     | tree_depth | tree             | part_number        | serial_number | location_name              | original_ip_owner    | current_ip_owner | operational_nomenclature     | russian_name                                   | english_name                   | barcode   | quantity | width  | height  | length | diameter | calculated_volume | stwg_ovrrd_vol | children_volume | stwg_ovrrd_chldrn_vol | ovrrd_notes       | volume_notes                                          | expire_date     | launch               | type | hazard        | state      | status    | is_container | is_moveable | system                        | subsystem | action_date      | move_date        | fill_status | category_id | category_name  |
|-----------------|--------|-----------|-------------------------------------------------------------|------------|------------------|--------------------|---------------|----------------------------|----------------------|------------------|------------------------------|------------------------------------------------|--------------------------------|-----------|----------|--------|---------|--------|----------|-------------------|----------------|-----------------|-----------------------|-------------------|-------------------------------------------------------|-----------------|----------------------|------|---------------|------------|-----------|--------------|-------------|-------------------------------|-----------|------------------|------------------|-------------|-------------|----------------|

## tank_capacity_definition

| tank_category | tank_capacity | units |
|---------------|---------------|-------|

## thresholds_limits_definition

| threshold_category | threshold_value | threshold_owner | units             | category |
|--------------------|-----------------|-----------------|-------------------|----------|

## us_rs_weekly_consumable_gas_summary

| date       | usos_o2_kg | rs_o2_kg | us_n2_kg | rs_n2_kg | adjusted_o2_kg | adjusted_n2_kg | resupply_o2_kg | resupply_n2_kg | resupply_air_kg |
|------------|------------|----------|----------|----------|----------------|----------------|----------------|----------------|-----------------|

## us_weekly_consumable_water_summary

| date       | corrected_potable_l | corrected_technical_l | corrected_total_l | resupply_potable_l | resupply_technical_l | corrected_predicted_l |
|------------|---------------------|-----------------------|-------------------|--------------------|----------------------|-----------------------|

## vehicle_capcity_def

| vehicle | ascent_capacity_ctbe | descent_capacity_ctbe | trash_capacity_ctbe | total_capacity_ctbe |
|---------|----------------------|-----------------------|---------------------|---------------------|
