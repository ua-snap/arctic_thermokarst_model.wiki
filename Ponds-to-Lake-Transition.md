## The Pond to Lake transition function

### Overview 
Ponds transition to lakes if the freezing depth of the ice in the pond does not exceed the depth of the lake. See [[Ponds and Lakes]]. 

### Method
A pond transitions to a lake of the ice thickness is less than the pond depth for each element. 

The Pond depth is updated if the Thawing Degree days for the year is the new maximum thawing degree days.
The new pond depth is based on the pond count, and the pond depth factor form the Lake_Pond_Control file. The pond count is then updated.

```
pond_depth = pond_depth + sqrt(pond_count) / pond_depth_factor
pond_count += 1
```

Ponds then transition to lakes if the ice thickness is less than the pond depth and the growth time required, defined in Lake_Pond_control, is exceeded. The type of lake to transition to is defined in the control file.

```
lake_area += pond_area
pond_area = 0
pond_depth = 0
```

The growth time for the ponds is needing to be documented.


### Control File Parameters
All control file parameters are single file for the cohort. This file is then referenced as [cannon cohort type]_Control in the main control file. Other Lake/Pond values are specified in Lake Pond Control.

#### general 
* Transition_check_type: indicates type of transition to use. For POI transition function set as POI
* transitions_to: cohort to transition to.

