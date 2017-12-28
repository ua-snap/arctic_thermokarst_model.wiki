Functions used in the ATM model POI calculations.

## The Sigmoid Function

### parameters for control file
* sigmoid_A1: float
* sigmoid_A2: float
* sigmoid_x0: float
* sigmoid_dx: float

### defintion 
F(x) = A2 + (A1 - A2) / (1. + exp((x - x0) / dx))

## The Sigmoid2 Function

### parameters for control file
* sigmoid2_K: float
* sigmoid2_C: float
* sigmoid2_A: float
* sigmoid2_B: float

### defintion 
F(x) = K / (C + (A*x**B))

## The Hill Function

### parameters for control file
* hill_B: float
* hill_N: float

### defintion 
F(x) = (B*(x^N))/(1+(x^N))

## The Linear Function

### parameters for control file
* linear_a: float
* linear_b: float

### defintion 
F(x) =  a + (b * x )