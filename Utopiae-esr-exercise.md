# UTOPIAE ESR Exercise

This exercise was created for the UTOPIAE ESR Training program which took place at the University of Strathclyde in Glasgow, UK in February, 2018.

## Overview
In this exercise you will learn
1. how to compute and plot thermodynamic and transport properties of equilibrium gas mixtures using the `mppequil` tool shipped with the Mutation++ library, and
2. how to interface with `mppequil` using python to compute values "on the fly".

From these tools, you will then develop a python script which computes the necessary conditions in which to run the VKI Plasmatron (pictured above) in order to represent atmospheric entry flight trajectories in both Earth and Martian atmospheres.

### A brief interlude into plotting with matplotlib
If you are not already familiar with the python module [matplotlib](https://matplotlib.org/), then it is recommended that you check it out after this exercise to see some of the really useful features available.  The following python code snippet can be used to plot ASCII column data with legends specified as column headers in the first row of the file.
```python
#!/usr/bin/env python
import sys
import matplotlib.pyplot as plt
import numpy as np

# Load the headers
legends = open(sys.argv[1], 'r').readline().strip().split()

# Load the data
columns = np.loadtxt(sys.argv[1], skiprows=1)

num_colors = min(5,columns.shape[1]-1)
line_styles = ['solid', 'dashed', 'dashdot', 'dotted']
num_styles = len(line_styles)
cm = plt.get_cmap('gist_rainbow')

# Plot the data with legends
plt.rc('lines', linewidth=4)
for i,column in enumerate(columns[:,1:].T):
    plt.plot(columns[:,0], column, label=legends[i+1],
        linestyle=line_styles[i%num_styles], color=cm(float(i%num_colors)/num_colors))
plt.xlabel(legends[0])
plt.legend()
plt.show()
```
Copy the above code into a file `plot_ascii.py` or download it directly [here](/uploads/1120a0ee68996de3139fd0127f6e90d8/plot_ascii.py).  Then make the script executable using `chmod`.
```bash
chmod +x plot_ascii.py
```
The `plot_ascii.py` script will be used during the rest of the exercise for plotting various results.

## Getting started with `mppequil`
The `mppequil` tool comes shipped with the Mutation++ library and provides a command line interface to many of the features available in the library, specifically for chemical equilibrium.  If you do not already have Mutation++ installed on your particular machine, please follow the [installation instructions](installation-guide).

Once installed, checkout the help provided with `mppequil` to see the structure of running the command line tool.
```bash
mppequil -h
```
In this exercise, we will only use the following command line options:
```
-h, --help          prints this help message
    --no-header     no table header will be printed
-T                  temperature range in K "T1:dT:T2" or simply T (default = 300:100:15000 K)
-P                  pressure range in Pa "P1:dP:P2" or simply P (default = 1 atm)
-m                  list of mixture values to output (see below)
-s                  list of species values to output (see below)
    --species-list  instead of mixture name, use this to list species in mixture
    --elem-x        set elemental mole fractions (ex: N:0.8,O:0.2)
```
The following exercises will help you understand how to use `mppequil`.

### Exercises
1. Earth's atmosphere is predominantly composed of nitrogen and oxygen molecules.  A reasonable approximation is 79% N2 and 21% O2, by volume.  We are interested in how this composition may change when we heat air.  Plot the equilibrium mole fractions for 5-species air mixture { N O NO N2 O2 } at a constant pressure of 1 atm and range of temperatures from 300 K to 15,000 K.
   
    ```bash
    mppequil --species-list "N O NO N2 O2" --elem-x "N2:0.79, O2:0.21" -m 0 -s 0 > air5_x.dat
    ./plot_ascii.py air5_x.dat
    ```

    <b>Q:</b> What is happening as the temperature increases?

2. The above model does not take into account species ionization.  Plot equilibrium mole fractions for an 11-species air mixture { e- N+ O+ NO+ O2+ N2+ N O NO N2 O2 } at the same conditions.
   
    ```bash
    mppequil --species-list "e- N+ O+ NO+ N2+ O2+ N O NO N2 O2" --elem-x "N2:0.79, O2:0.21" -m 0 -s 0 > air11_x.dat
    ./plot_ascii.py air11_x.dat
    ```
    
    <b>Q:</b> How does this differ compared to the 5-species air mixture?  

    <b>Q:</b> What does that tell us about our choice of models?

3. Now we are interested in how energy is stored in the heated air mixture.  Atoms and molecules store energy in several different modes.  For atoms and molecules energy can be stored in translation of the particle and through the motion of the bound electrons, known as electronic energy.  Molecules have additional degrees of freedom through rotation and vibrational energy modes, representing the relative motion of the molecules constituent atoms.  Finally all particles have what is called a formation enthalpy, which is the energy required to create that atom or molecule from the stable configuration of its constituent atoms.  For example, oxygen and nitrogen have stable configurations as diatomic molecules at room temperature.  Plot the components of the equilibrium air specific enthalpy under the same conditions as before.

    ```bash
    mppequil --species-list "e- N+ O+ NO+ N2+ O2+ N O NO N2 O2" --elem-x "N2:0.79, O2:0.21" -m 0,10,25-29 > air11_enthalpy.dat
    ./plot_ascii.py air11_enthalpy.dat
    ```

    <b>Q:</b> What is the dominant energy mode above 5000 K and why? Hint: consider the mixture composition from the previous plot. 

3. Finally, consider how the above plots might change for different atmospheres.  The Martian atmosphere, for example, is composed predominantly CO2 gas.  The atmospheric pressure at the surface of Mars is significantly less than that of Earth at about 600 Pa. Plot the equilibrium mole fractions and enthalpy for the Martian atmosphere using an 8-species CO2 mixture { e- C+ O+ C O CO O2 CO2 }.  Hint: use the `-P` option in `mppequil`.

    <b>Q:</b> How does the Mars atmosphere entry flow differ in composition from Earth reentry flow?

    <b>Q:</b> Can you make any generalizations about the chemistry on both planets?

## Calling `mppequil` in python

Now that we understand how to run `mppequil` as a stand-alone program and plot / interpret the results, it's time to see how to use `mppequil` in a python script.  This will enable us  to write more complex calculations which use `mppequil` results.  For this we will use the python `subprocess` module which provides support for running commands in the shell and capturing the output.  The following code snippet implements a python function which calls `mppequil` for a single temperature and pressure through subprocess and captures the resulting output.  The output is then returned by the function as a list of floats corresponding to the columns of output from `mppequil`.  

```python
import sys
import numpy as np
import subprocess

def mppequil(mix, T, P, m = None, s = None):
    """Returns a list consisting of the results obtained by calling the
    mppequil program with the given mixture and species output options.

    :param mix: A tuple of the species list and elemental mole fraction strings.
    :param T: A single temperature as a float.
    :param P: A single pressure as a float.
    :param m: List of strings representing mixture property indices in mppequil.
    :param s: List of strings representing species property indices in mppequil. """

    # Build the mppequil command as a list of options
    cmd = ['mppequil', '--no-header', '--scientific', '10']
    cmd.extend(['--species-list', mix[0]])
    cmd.extend(['--elem-x', mix[1]])
    cmd.extend(['-T', str(T)])
    cmd.extend(['-P', str(P)])
    if m:
        cmd.extend(['-m', m])
    if s:
        cmd.extend(['-s', s])
    
    # Uncomment to see the command line string    
    #print subprocess.list2cmdline(cmd)

    # Run mppequil with the given options
    process = subprocess.Popen(cmd, stdout=subprocess.PIPE)
    (output, err) = process.communicate()
    exit_code = process.wait()

    # Return the output as a list of floats
    return [float(f) for f in output.strip().split()]
```

Note the use of the `--no-header` and `--scientific` options when building the command called by subprocess.  These options simplify the processing of the output from `mppequil`.  If you are curious, try rerunning one of the examples from above with these options included on the command line.

### Exercises

1. Use the `mppequil` function in python to compute the species mole fractions at 500 K and 1 bar (1 bar = 1e5 Pa).

    ```python
    mix = ['N O NO N2 O2', 'N2:0.79, O2:0.21']
    print mppequil(mix, 500.0, 100000.0, m = '0', s = '0')
    ```
    
    Note that when this code is run, the output appears as a python list:

    ```bash
    [500.0, 4.3282164713e-47, 5.6331764321e-24, 5.7173755606e-10, 0.78999999971, 0.20999999971]
    ```

    This is because the return type of the `mppequil` function is a list of floats representing the output of the `mppequil` command line tool, and the python print function can be used print more complicate types other than strings (like list).

2. Use the `mppequil` function to redo exercise 3 in the above section by looping over temperature values.

    ```python
    mix = ['e- N+ O+ NO+ N2+ O2+ N O NO N2 O2', 'N2:0.79, O2:0.21']
	for T in xrange(300, 15001, 100):
		print ' '.join(str(f) for f in mppequil(mix, T, 101325.0, m = '0,10,25-29'))
    ```

    Note the use of the `xrange` and `join` functions used to loop over a range of temperatures and combine the list of outputs as space-separated strings.

    <b>Q:</b> Was this method of computing the mixture enthalpy faster or slower than calling `mppequil` directly from the command line? Why?



