## Environment

This element of the **'Project'** tree defines some useful environment data.

> :warning: The use of these information depend on the calculation code. See the reference guide of the numerical code for more details. The code can enable the calculation of the atmospheric absorption and of the meteorological effect (considerig a log_lin celerity gradient) with a ground description using the roughness parameters.

Property elements:
* **'Atmospheric absorption - User defined'**: enable/disable the selection of the value of the atmospheric absorption.
* **'Atmospheric absorption - Value'**: User value of the atmospehic absorption. This option is available only if the option **'Atmospheric absorption - User defined'** is enable;
* **'Atmospheric pressure (Pa)'**: Atmospheric pressure(Pa);
* **'Meteorolical effect - Celerity gradient a_log'**: Value of the `a_log` paremeter of the log_lin profile celerity. The default value is function of the option given by the **'Meteorolical effect - Profile'**, but can be modified by the user.
* **'Meteorolical effect - Celerity gradient b_lin'**: Value of the `b_lin` paremeter of the log_lin profile celerity. The default value is function of the option given by the **'Meteorolical effect - Profile'**, but can be modified by the user.
* **'Meteorolical effect - Profile'**: log_lin gradient profile. By selecting one of the following options, it sets the **'Meteorolical effect - Celerity gradient a_log'** and **'Meteorolical effect - Celerity gradient b_lin'** parameters. However, these values can be modified by the user.
    * **'Very favorable'**: `a_log`=+1, `b_lin`=+0.12;
    * **'Favorable'**: `a_log`=+0.4, `b_lin`=+0.04;
    * **'Homogenous'**: `a_log`=0, `b_lin`=0;
    * **'Unfavorable'**: `a_log`=-0.4, `b_lin`=-0.04;
    * **'Veryfavorable'**: `a_log`=-1, `b_lin`=-0.12.
* **'Relative humidity (%)'**: Relative humidity of air (%);
* **'Roughness - z0 (m)'**: value of the ground roughness (m);
* **'Roughness - Ground type (m)'**: Define the ground type. By selecting one of the following options, it sets the **'Roughness - z0 (m)'** parameter. However, this value can be modified by the user.
    * **'Water'**: z0=0.006;
    * **'Ground'**: z0=0.02;
    * **'Short lawn'**: z0=0.001;
    * **'Dense lawn'**: z0=0.02;
    * **'Wheat (1m height)'**: z0=0.16;
    * **'Sparse habitat (farm, trees, hedges)'**: z0=0.6;
    * **'Low concentration Suburb (residential areas, gardens)'**: z0=1.2;
    * **'Dense urban'**: z0=10;
    * **'Dense suburb'**: z0=1.8;
* **'Temperature (°C)'**: Temperature of air (°C);