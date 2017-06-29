`
<h1>BlueROV AI Project</h1>
<h2>Summary</h2>
<p>
This code project will create an AI behavior for a BlueROV Autonomous Underwater Vehicle, using an Arduino Mega 2560 microprocessor as the main platform for sensor reading, calculations and motor control output.<br />
Other useful code will be included in this repository, including code used for various tests and configuring hardware.<br />
</p>
<h2>Note: Please see the reference list for a rundown of the various Arduino sketches in this repository</h2>
<h2>Goal</h2>
<p> We aim to implement a series of simple AI behaviors, using states which change after specific conditions are detected by the array of sensors connected to the AUV.<br />
Currently, the aim is to program the AUV to explore the environment randomly. Orientation and depth will change to provide the AUV a new path to explore. A collision detection system will be implemented to detect an obstruction so that the AUV can randomly generate a new path, test whether the obstruction is gone, before continuing to explore.
</p>

`