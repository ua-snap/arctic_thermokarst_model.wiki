For versions greater than 0.4.0

# Add a Function

Create a branch

Edit the file functions.py

Before the table dictionary, add a function that matches this format:

```
def my_function (x, parameters):
    """my function
    POI = x * p1 + p2
    
    Parameters
    ----------
    x: float or array of floats
        variable
    parameters: dict
        dictionary containing 'my_func_p1', 'my_func_p2'
    Returns
    -------
    float or array of floats:
        function  result
    """
    p1 = parameters['my_func_p1']
    p2 = parameters['my_func_p2']
    return x * p1 + p2
```

Add the function to the table dictionary at the end of the file

```
table = {
    'sigmoid': sigmoid,
    'linear': linear,
    'sigmoid2': sigmoid2,
    'hill': hill,
    'my_function': my_function, # <- new
}
```

# Use the new Function

In any of the control files for a transition using the Poi based method where you wish to use the new function
add your parameters to the above and below parameters sections

```
Parameters:
    # Parameter values for cohorts above the drainage threshold
    above:
        sigmoid_A1: -1.186e-1
        sigmoid_A2: 1.01
        sigmoid_x0: 4.856e-1
        sigmoid_dx: 1.398e-1

        my_func_p1: 1
        my_func_p2: 2

    # Parameter values for cohorts below the drainage threshold
    below:
        sigmoid_A1: 3.454e-2
        sigmoid_A2: 1.01
        sigmoid_x0: 1.04
        sigmoid_dx: 1.617e-1

        my_func_p1: 1
        my_func_p2: 2

```

Now change the POI_Function to my_function

```
POI_Function: my_function
```

With the example parameters section above one can easily change between the my_function and sigmoid functions 
by changing POI_Function, as both sets of parameters are present.