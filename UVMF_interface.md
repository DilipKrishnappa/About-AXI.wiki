# YAML interface structure
All interface ports, transaction data, and configuration are declared and initialized with in the interface names in the interface YAML data structure.
This information is used to create the following content:
Classes: Transaction, interface level sequence base, random sequence, coverage, driver, monitor, agent, agent configuration, UVM reg predictor.  
• Package: Protocol package including all classes listed above.   
• BFMs: Driver and monitor.  

# JTAG interface block Diagram
![Untitled Diagram (22)](https://user-images.githubusercontent.com/110412474/208255765-0977f7c7-4bc5-49fb-8b7f-7816ffc9da21.jpg)

                                          fig: JTAG interface block diagram 

The fig shows the port declaration with respect to the testbench.

# YAML JTAG interface structure code snippet

  
     uvmf:
     #interface name
      interfaces:
      "jtag":
       clock: "clk"
       reset: "rst"
       reset_assertion_level: 'False'
       veloce_ready: 'true'

      #port declaration
       ports:
       - name: "tck"
         dir: "output"
         width: "1"
       - name: "tms"
         dir: "output"
         width: "1"
       - name: "tdi"
         dir: "output"
         width: "1"
       - name: "tdo"
         dir: "input"
         width: "1"

     #transaction variables
      transaction_vars:
       - name: "tck"
         type: "bit"
       - name: "tms"
         type: "bit"
       - name: "tdi"
         type: "bit"
       - name: "tdo"
         type: "bit"

    #configuration variables
      config_vars:
       - name: "is_active"
         type: "bit"
         value: '1'
       - name: "no_of_slaves"
         type: "int"
         value: '1'
       - name: "has_coverage"
         type: "bit"
         value: '1'


The above code shows the code structure of the YAML JTAG interface structure it is found in the directory UVMF_JTAG with the file name jtag_interface.yaml

**Interfaces:**    
The Interface as the "jtag" namely it is used to hold the data information or signals related to JTAG.  

**clock**  
Identifies the primary clock to be used in the interface agent as ‘clk’.

**reset**  
Name of primary reset.

**reset_assertion_level**  
Identifies the primary reset to be used in the interface agent as ‘rst’ with active low polarity. if reset_assertion_level is true then it is active high polarity else active low.

**veloce_ready**   
Run a Testbench simulation with HDL components running on the Veloce emulator.

**ports:**  
Defines a port definition for use in an interface wire bundle. port declaration we declare the input and output signal of JTAG in perspective of Jtag_testbench.

code_structure:
     
     ports:
     name: "name"  
     width: "width"  
     dir: "dir"  

- name: describes the names of the protocol related signals for example JTAG the signals are TCK,TMS,TDO and TDI
- width: Related to the range of the signal. 
- dir: Describe the direction of the signal.

The port declaration related to JTAG protocol is shown in below snippet
  
      ports:
       - name: "tck"
         dir: "output"
         width: "1"
       - name: "tms"
         dir: "output"
         width: "1"
       - name: "tdi"
         dir: "output"
         width: "1"
       - name: "tdo"
         dir: "input"
         width: "1"

**transaction_variables:**  
   Defines a transaction to be placed within an interface’s sequence item definition. This Transaction_vars is a packet used to send the data between the classes

code_structure:  
         
         transaction_vars:
         name: "<name>"
         type: "<type>"
-name: related to the name of the signal
-type: Related to the type of data example: int_type, bit_type, byte_type

The transaction variables related to JTAG protocol is shown in below snippet

      transaction_vars:
       - name: "tck"
         type: "bit"
       - name: "tms"
         type: "bit"
       - name: "tdi"
         type: "bit"
       - name: "tdo"
         type: "bit"

**configuration variables**  
 Defines a configuration variable to use in the given interface. we can declare the conditions, declare the no of slaves.

code_structure:  
         
         config_vars:
         name: "<name>"
         type: "<type>"
         value: "value" 
-name: signals related to setting the configuration to the defined protocol.  
-type: Related to the type of data example: int_type, bit_type, byte_type.  
-value: is provided, this will initialize the variable with the specified value at the beginning of simulation.  


The configuration variables related to JTAG protocol is shown in below snippet

     #configuration variables
      config_vars:
       - name: "is_active"
         type: "bit"
         value: '1'
       - name: "no_of_slaves"
         type: "int"
         value: '1'
       - name: "has_coverage"
         type: "bit"
         value: '1'




