# MOTOR SIZING AND ADAPTOR SELECTION 
# DC Motor Selection

# Torque = F*r 
# Where , F = force r = radius
        
# F = umg 
# Where , u = coefficient of friction 
# m = mass 
# g = acceleration due to gravity 
# volume of acrylic sheet = 12cm^3 
# Density of acrylic sheet =1.185g/cm^3 
# Mass of acrylic sheet = Density of acrylic sheet * volume of acrylic sheet                                                                                    
                      = 1.185 * 12
                      = 14.22g
                      = 0.0142kg
# F = mg
  = 0.0142*9.8
  = 0.139N
# Torque = F*r
       = 0.139*3
       = 12.02kg-cm
# F = umg
    = 0.5 * 12.02 * 9.8
    = 7.68N
# Rated RPM at 10V
 # DC motor to be used Tower Pro SG5010
 
 # Power Supply
#  DC motor 1 = 10 rpm
#  DC motor 2 = 3.5 rpm
 # Current through 10 rpm DC motor = 750mA        
 # Factor of safety (FOS) = 1.5        
 # Torque with FOS = 1.5*9.84
                 = 30.18kg-cm
 # For 750mA we require 12V Adapter
#  For 0.625kg-cm torque we require 12V Adapter 