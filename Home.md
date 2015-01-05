Welcome to the bnt_time_varying wiki!

# Using drake to visualise the iCub

The drake urdf parser creates a model which can be easily visualised, even if the visualiser requires an additional dependency, the "Simulink 3D Animation Viewer". The visualiser can be instantiated as follows:

    R = RigidBodyManipulator([robotPath,filesep,robotName,'.urdf']);
    v = R.constructVisualizer();
