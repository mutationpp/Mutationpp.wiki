
```python
#!/usr/bin/env python
#
# This script computes the test conditions for a high enthalpy wind tunnel given
# a trajectory file.
#
# Usage: ./test_conditions trajectory_file species_list composition pressure
#
# Example ./test_conditions apollo4.dat "N O NO N2 O2" "N2:0.79, O2:0.21" 10000
#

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


def solve_for_temperature(mix, h, P, T, eps = 1.0e-8):
	"""Computes the temperature of the mixture given the enthalpy and pressure
	using Newton's method."""

	hcp = mppequil(mix, T, P, m = '10,9')
	while abs((hcp[0]-h)/h) > eps:
		T = max(T - (hcp[0] - h)/hcp[1], 300.0)
		hcp = mppequil(mix, T, P, m = '10,9')
	return T


# Entry point to the script
if __name__ == '__main__':
	
	# Get mixture and pressure from the command line
	mix = [sys.argv[2], sys.argv[3]]
	P = float(sys.argv[4])
	
	# Print table header
	print 'Altitude[km]', 'Velocity[m/s]', 'Temperature[K]'
	
	# Open trajectory file
	with open(sys.argv[1], 'r') as f:
		# Guess first temperature
		T = 10000.0
		
		# Loop over each altitude-velocity point in the file
		for line in f.readlines():
			altitude, velocity = [float(s) for s in line.strip().split()[1:3]]
			h = 0.5*velocity*velocity*1.0e6 # [km/s]->[m/s]
			T = solve_for_temperature(mix, h, P, T)
			print altitude, 1000*velocity, T
```


<b>5-species air</b>
<!-- ![5-species air](/uploads/a6b8849047803a64aabb8ad886bec1ee/Apollo4_T_air5_10000Pa.png) -->

<b>11-species Air</b>
<!-- ![11-species air](/uploads/236e8849a7cb7ea2462e06450fc77fc8/Apollo4_T_air11_10000Pa.png) -->
