# Using drake to visualise the iCub

The drake urdf parser creates a model which can be easily visualised, even if the visualiser requires an additional dependency, the "Simulink 3D Animation Viewer". The visualiser can be instantiated as follows:

    % this code should work by defining the following quantities
    % 
    % urdf_file : a string containing the urdf of file describing the robot to be visualised
    % t         : the current time, not really important here (i.e. t = 0)
    % q         : the position of the robot, expressed in radians (e.g. q = rand(32,1) for the iCub)

    R = RigidBodyManipulator('icub.urdf');
    v = R.constructVisualizer();
    draw(v, t, q);