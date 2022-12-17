# YAML interface structure
All interface ports, transaction data, and configuration are declared and initialized with in the interface names in the interface YAML data structure.

template code:  

     uvmf:  
     interfaces:  
     "interface_nameA"  
      properties  
      environments:  
     "env_nameA"  
      properties 
     "env_nameB"  
     properties  


# JTAG interface block Diagram
![Untitled Diagram (22)](https://user-images.githubusercontent.com/110412474/208255765-0977f7c7-4bc5-49fb-8b7f-7816ffc9da21.jpg)


# YAML JTAG interface structure code snippet

  
     uvmf:
     #interface name
      interfaces:
      "jtag":
       clock: "clk"
       reset: "rst"
       reset_assertion_level: 'False'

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
         type: "output"
       - name: "tms"
         type: "output"
       - name: "tdi"
         type: "output"
       - name: "tdo"
         type: "input"

    #congiguration variables
      config_vars:
       - name: "is_active"
         type: "bit"
         value: '1'
       - name: "no_of_slaves"
         type: "int"
         value: '1'

The above code shows the code structure of the YAML JTAG interface structure it is found in the directory UVMF_JTAG with the file name jtag_interface.yaml




