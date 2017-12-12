## The Lake to Pond transition function

### Overview 
Lake transition to pond if the freezing depth of the ice in the lake exceeds the depth of the lake. See [[Ponds and Lakes]]. 

### Method
A Lake transitions to a pond of the ice thickness is greater than the pond depth for each element. 

The lake depth is updated based on the time elapsed, and the pond depth factor from the Lake_Pond_Control file.

```
lake_depth = lake_depth + sqrt(# of time steps elapsed) / lake_depth_factor
```

Lake then transition to pond if the ice thickness is greater than the lake depth. The type of lake to transition to is defined in the control file.

```
pond_area += lake_area
lake_area = 0
```

### Control File Parameters
All control file parameters are single file for the cohort. This file is then referenced as [cannon cohort type]_Control in the main control file. Other Lake/Pond values are specified in Lake Pond Control.

#### general 
* Transition_check_type: indicates type of transition to use. set to base_lake
* transitions_to: cohort to transition to.
