# Overview
Inputs: 
- Network files: `node.csv`, `link.csv`.
- Demand file(s): `demand.csv`.
- Configuration files: `mode_type.csv`(only needed when you have multiple OD demand files), `settings.csv`. 

Outputs: 
- Link performance: `link_performance.csv`.
- Route performance (optional): `route_performance.csv`.
- OD performance: `od_performance.csv`.

# Network files
## node.csv
Node Numbering and Sequencing based on two parts: zone and physical nodes

1. Each zone will have a dedicated centroid node:
- **Centroid Nodes** are assigned sequential IDs, starting from `1, 2, 3...` based on `zone_id`.
- These nodes should be listed first in `node.csv` for easier sorting and compatibility.
2. After listing the centroid nodes:
- **Physical nodes** (activity nodes) are listed **sequentially** following centroid nodes in `node.csv` and those physical nodes including activity nodes should not have `zone_id` associated. 
- Ensure nodes are sorted by `node_id`.

| node_id | zone_id | x_coord | y_coord | node_type  |
|---------|---------|---------|---------|------------|
| 1       | 1       | 100.0   | 200.0   | centroid   |
| 2       | 2       | 150.0   | 250.0   | centroid   |
| 100     |         | 110.0   | 210.0   | activity   |
| 101     |         | 120.0   | 220.0   | activity   |
| ...     | ...     | ...     | ...     | ...        |


## link.csv
Links Numbering and Sequencing based on two parts: connector and physical links
- Connectors serve as access links between zones (i.e., centroid nodes) and physical nodes (activity nodes).
- If either `from_node_id` and `to_node_id` corresponds to a `zone_id`, the link is classified as a connector.
- Ensure links are sorted first by `from_node_id` and then by `to_node_id`.

| link_id | from_node_id | to_node_id | length | capacity | free_speed | link_type |
|---------|--------------|------------|--------|----------|------------|-----------|
| 1       | 1            | 100        | 0.5    | 1000     | 60        | connector |
| 2       | 1            | 101        | 0.5    | 1000     | 60        | connector |
| 3       | 100          | 101        | 1.2    | 1000     | 60        | roadway   |
| ...     | ...          | ...        | ...    | ...      | ...       | ...       |


# Demand file(s)
## demand.csv

| o_zone_id | d_zone_id | volume |
|-----------|-----------|--------|
| 1         | 2         | 150    |
| 1         | 3         | 100    |
| 2         | 1         | 80     |
| ...       | ...       | ...    |


# Configuration files

## mode_type.csv 
This file is only needed when you have multiple OD demand files

| mode_type | name   | vot | pce | occ | demand_file    |
|-----------|--------|-----|-----|-----|----------------|
| sov       | DRIVE  | 10  | 1   | 1   | demand.csv     |
| hov       | HOV    | 10  | 1   | 2   | demand_hov.csv |
| trk       | truck  | 10  | 2   | 1   | demand_trk.cs  |
| ...       | ...    | ... | ... | ... | ...            |

`vot` (Value of Time): The monetary value (e.g., in dollars per hour) that travelers in this mode assign to saving time.

`pce` (Passenger Car Equivalent): A scaling factor that represents the impact of a vehicle in this mode relative to a standard passenger car. For example, trucks may count as multiple passenger cars due to their size.

`occ` (Occupancy): The average number of occupants per vehicle for this mode (e.g., 1 for single-occupancy vehicles, 2 for high-occupancy vehicles).

`demand_file`: The filename that contains demand data for this mode (e.g., demand.csv, demand_hov.csv). This file specifies the origin-destination demand for trips in the network.



## settings.csv
| metric_system | number_of_iterations | number_of_processors | demand_period_starting_hours | demand_period_ending_hours | base_demand_mode | route_output | log_file | odme_mode | odme_vmt |
|--------------|----------------------|----------------------|-----------------------------|----------------------------|------------------|-------------|----------|-----------|----------|
| 1            | 10                   | 8                    | 14                          | 18                         | 0                | 1           | 0        | 0         | 0        |


`metric_system`: The unit system used. `1` represents the metric system (e.g., kilometers for distance), while `0` denotes the imperial system used in the U.S. (e.g., miles for distance).

`number_of_iterations`: Number of iterations to run the model.

`number_of_processors`: Number of CPU processors allocated for the computation.

`demand_period_starting_hours`: The start time (in hours) of the demand analysis period.

`demand_period_ending_hours`: The end time (in hours) of the demand analysis period.

`base_demand_mode`: A flag (0 or 1) indicating whether a base demand mode is used.

`route_output`: A flag (1 for enabled, 0 for disabled) that determines if route-level outputs (i.e., `route_assignment.csv`) should be generated.

`log_file`: A flag (1 for enabled, 0 for disabled) that determines if log file is generated.

`odme_mode`: A flag (1 for enabled, 0 for disabled) that indicates if Origin-Destination Matrix Estimation (ODME) is used.

`odme_vmt`: A flag (1 for enabled, 0 for disabled) indicating if ODME is used specifically for Vehicle Miles Traveled (VMT) calculations.


# Link performance

## link_performance.csv
| link_id | from_node_id | to_node_id | volume  | ref_volume | base_volume | obs_volume | capacity | D       | doc    | fttt   | travel_time | VDF_alpha | VDF_beta | VDF_plf | speed_mph | speed_kmph | VMT    | VHT    | PMT    | PHT    | VHT_QVDF | PHT_QVDF | mod_vol_auto | P      | t0     | t2     | t3     | vt2_mph | vt2_kmph | mu    | Q_gamma  | free_speed_mph | cutoff_speed_mph | free_speed_kmph | congestion_ref_speed_mph | avg_queue_speed_mph | avg_QVDF_period_speed_mph | congestion_ref_speed_kmph | avg_queue_speed_kmph | avg_QVDF_period_speed_kmph | avg_QVDF_period_travel_time | Severe_Congestion_P | spd_mph_14:00 | spd_mph_14:05 | spd_mph_14:10 | spd_mph_14:15 |
|---------|-------------|------------|---------|------------|-------------|------------|----------|---------|--------|--------|-------------|-----------|----------|---------|-----------|------------|--------|--------|--------|--------|----------|----------|--------------|--------|--------|--------|--------|---------|---------|------|---------|----------------|------------------|----------------|--------------------------|---------------------|--------------------------|--------------------------|---------------------|--------------------------|--------------------------|----------------------|---------------|---------------|---------------|---------------|
| 1       | 1           | 4          | 0.0     | 0.0        | 0.0         | -1.0       | 3000.0   | 0.0     | 0.0000 | 0.0150 | 0.0150      | 0.1500    | 4.0000   | 1.0000  | 9.3226    | 15.0       | 0.0    | 0.0    | 0.0    | 0.0    | 0.0      | 0.0      | 0.0          | 0.0    | 16.0   | 16.0   | 16.0   | 27.9677 | 44.9999 | 0.0  | NaN     | 37.2902        | 27.9677          | 59.9999        | 37.2902                  | 37.2902             | 37.2902                  | 59.9999                  | 59.9999             | 59.9999                  | 0.0150                   | 0.0                  | 37.290        | 37.290        | 37.290        | 37.290        |
| 2       | 4           | 2          | 0.0     | 0.0        | 0.0         | -1.0       | 3000.0   | 0.0     | 0.0000 | 0.0150 | 0.0150      | 0.1500    | 4.0000   | 1.0000  | 9.3226    | 15.0       | 0.0    | 0.0    | 0.0    | 0.0    | 0.0      | 0.0      | 0.0          | 0.0    | 16.0   | 16.0   | 16.0   | 27.9677 | 44.9999 | 0.0  | NaN     | 37.2902        | 27.9677          | 59.9999        | 37.2902                  | 37.2902             | 37.2902                  | 59.9999                  | 59.9999             | 59.9999                  | 0.0150                   | 0.0                  | 37.290        | 37.290        | 37.290        | 37.290        |
| 3       | 1           | 3          | 7000.0  | 0.0        | 0.0         | -1.0       | 4000.0   | 1750.0  | 0.4375 | 0.0100 | 0.0101      | 0.1500    | 4.0000   | 1.0000  | 6.2150    | 10.0       | 43.5053| 1.1731 | 43.5053| 1.1731 | 1.2427   | 1.2427   | 7000.0       | 0.4375 | 15.7813| 16.0   | 16.2188| 27.6824 | 44.5410 | 4000.0| 261.1788| 37.2902        | 27.9677          | 59.9999        | 33.2116                  | 33.0301             | 35.0080                  | 53.4375                  | 53.1454             | 56.3279                  | 0.0107                   | 0.0                  | 37.290        | 37.099        | 36.909        | 36.718        |
| 4       | 3           | 2          | 7000.0  | 0.0        | 0.0         | -1.0       | 4000.0   | 1750.0  | 0.4375 | 0.0100 | 0.0101      | 0.1500    | 4.0000   | 1.0000  | 6.2150    | 10.0       | 43.5053| 1.1731 | 43.5053| 1.1731 | 1.2427   | 1.2427   | 7000.0       | 0.4375 | 15.7813| 16.0   | 16.2188| 27.6824 | 44.5410 | 4000.0| 261.1788| 37.2902        | 27.9677          | 59.9999        | 33.2116                  | 33.0301             | 35.0080                  | 53.4375                  | 53.1454             | 56.3279                  | 0.0107                   | 0.0                  | 37.290        | 37.099        | 36.909        | 36.718        |


***Basic Link Information***

`link_id`: Unique identifier for each road link.

`from_node_id`: Starting node of the link.

`to_node_id`: Ending node of the link.

`capacity`: Maximum number of vehicles the link can accommodate.


***Traffic Volume and Performance***

`volume`: Observed vehicle flow on the link.

`ref_volume`: Reference volume for calibration.

`base_volume`: Base volume before adjustments.

`obs_volume`: Observed volume data.

`D`: Demand factor for the link.

`doc`: Degree of congestion (ratio of demand to capacity).

***Travel Time and Speed Metrics***

`fttt`: Free-flow travel time (without congestion).

`travel_time`: Actual travel time on the link.

`speed_mph`/`speed_kmph`: Speed in miles/kilometers per hour.

`free_speed_mph`/`free_speed_kmph`: Speed under uncongested conditions.

***Volume Delay Function Parameters***

`VDF_alpha`, `VDF_beta`, `VDF_plf`: Parameters for the volume delay function, affecting congestion calculations.


***Congestion and Delay Indicators***

`congestion_ref_speed_mph`, `congestion_ref_speed_kmph`: Reference speed under congestion.

`avg_queue_speed_mph`, `avg_queue_speed_kmph`: Average queue speed in congestion.

`P`: Probability factor used in congestion models.

`t0`, `t2`, `t3`: Time-based variables for congestion evaluation.

`mu`: Discharge rate.

`spd_mph_14:00`: Speed at 14:00.

`spd_mph_14:05`: Speed at 14:05.

`spd_mph_14:10`: Speed at 14:10.

***Performance Metrics***

`VMT` (Vehicle Miles Traveled): Total distance traveled by vehicles.

`VHT` (Vehicle Hours Traveled): Total time vehicles spend on the road.

`PMT` (Passenger Miles Traveled): Total passenger distance.

`PHT` (Passenger Hours Traveled): Total passenger travel time.



# OD performance

## od_performance.csv
| mode  | o_zone_id | d_zone_id | o_x_coord | o_y_coord | d_x_coord | d_y_coord | total_distance_mile | total_distance_km | total_free_flow_travel_time | total_congestion_travel_time | volume |
|-------|----------|----------|-----------|-----------|-----------|-----------|----------------------|-------------------|-----------------------------|------------------------------|--------|
| auto  | 1        | 2        | -0.1      | 40.3      | 0.1       | 0.0124301 | 0.02                 | 0.02              | 0.0201099                    | 7000                         |

`mode`: The mode of transportation (e.g., "auto" for "hov").

`o_zone_id`: The origin zone ID (starting point of travel).

`d_zone_id`: The destination zone ID (ending point of travel).

`o_x_coord`, `o_y_coord`: The x-coordinate and y-coordinate of the origin location.

`d_x_coord`, `d_y_coord`: The x-coordinate and y-coordinate of the destination location.

`total_distance_mile`, `total_distance_km`: The total travel distance in miles and in kilometers.

`total_free_flow_travel_time`: The estimated travel time without congestion.

`total_congestion_travel_time`: The estimated travel time considering congestion.

`volume`: The traffic volume for this OD.
