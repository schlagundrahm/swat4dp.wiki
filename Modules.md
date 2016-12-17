# swat-dp-tools (Engine)
this is the core project containing all 
* Ant tasks and macros
* XSL stylesheets
* SOMA templates
* DataPower management schemas (have to be downloaded from the appliance store:/// ifself)
* the splitting logic

# Swat4DP (GUI)
* mainly contains two Ant build files and a reference to swat-dp-tools
  1. build.xml
  2. build-hsm.xml → HSM specific Ant tasks
* builds actual access to the whole functionality via the Eclipse Ant View
