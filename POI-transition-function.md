## The POI transition function

### Overview 
The POI transition function operates by finding the Probability of Initialization(POI) that a cohort may change for each grid element, and then calculating a rate of change. The rate of change is used to transition the cohort area. The protective layer is also potentially updated.

### Method
The POI for a year is calculated as a function of the ratio of the Active Layer Depth(ALD) to the Protective Layer(PL) for a cohort if the ALD is greater than the PL for that cohort. The POI for the year is then added to the cumulative POI, which is bounded between 0 and 1. The  cumulative POI resets to 0 if the ALD is less than the PL. The function used is specified in the control file. 

```
IF ALD > PL: POI[n] = F((ALD/PL) - 1) + POI[n-1], WHERE F is a function defined in control file
ELSE: POI[n] = 0
```

The POI is then used to find the rate of transition(Rt) for the cohort. Rt is calculated from the maximum rate of transition(max_Rt), the POI, and the ice slope coefficient(Ic). max_Rt is considered the ceiling for Rt

```
Rt = minimum ( POI[n] * max_Rt * Ic, max_Rt)
```

The change in area is calculated from the current area and the rate of transition(Rt). The change in area is subtracted from the current cohort and added to the next cohort. The next cohort is defined in the control file.
If the change in area is greater than the area in the current cohort, all of the current cohort area is transferred, and the current cohort area becomes 0.

```
change = Rt * area[current cohort]
area[current cohort] = area[current cohort] - change
area[next cohort] = area[next cohort] + change
```

The change in the PL is calculated if the ALD > PL. The porosity of the soil is used in the calculation and defined in the control file.

```
PL[n] = PL[n-1] + (ALD[n] - PL[n-1]) * porosity
```

### Control File Parameters
All control file parameters are single file for the cohort. This file is then referenced as [cannon cohort type]_Control in the main control file.

#### general 
* Transition_check_type: indicates type of transition to use. For POI transition function set as POI
* POI_Function: function to use when calculating POI ([[Hill|https://github.com/gina-alaska/arctic_thermokarst_model/wiki/Functions#the-hill-function]], [[Sigmoid|https://github.com/gina-alaska/arctic_thermokarst_model/wiki/Functions#the-sigmoid-function]], [[Sigmoid2|https://github.com/gina-alaska/arctic_thermokarst_model/wiki/Functions#the-sigmoid2-function]], or [[Linear|https://github.com/gina-alaska/arctic_thermokarst_model/wiki/Functions#the-linear-function]])
* transitions_to: cohort to transition to.
* Figures: save a figure for each year
* Movie: save a movie of the model period for the cohort 

#### function parameters
* A1_above, A2_above, x0_above, dx_above:  The Sigmoid Function parameters when cohort is above drainage threshold. 
* A1_below, A2_below, x0_below, dx_below:  The Sigmoid Function parameters when cohort is below drainage threshold.
* K_above, C_above, A_above, B_above: The Sigmoid 2 Function parameters when cohort is above drainage threshold.
* K_below, C_below, A_below, B_below: The Sigmoid 2 Function parameters when cohort is below drainage threshold.
* a_above, b_above: The Linear Function parameters when cohort is above drainage threshold.
* a_below, b_below: The Linear Function parameters when cohort is below drainage threshold.
* HillB_above, HillN_above: The Hill Function parameters when cohort is above drainage threshold.
* HillB_below, HillN_below: The Hill Function parameters when cohort is below drainage threshold.	

#### other constants 
* max_terrain_transition: Maximum rate of transition out of cohort.
* porosity: Porosity of soil for cohort.
* ice_slope_poor,ice_slope_pore, ice_slope_wedge, ice_slope_massive: Ice slope coefficients, for each type of ice. 


