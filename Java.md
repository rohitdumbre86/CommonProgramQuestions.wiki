# Data Type Casting

Changing the data types can increase and decrease the memory bytes occupied. If the memory is decreasing it would require 
explicit casting.

Shown below the memory is increasing left to right.

**byte –> short –> int –> long –> float –> double**

double to any type would require fasting

double j = 0d;
float i = j; // compilation error.

However increasing memory as you probably would know requires no casting.

So 
float j = 0f;
double i = j; // Is completely fine. 





 