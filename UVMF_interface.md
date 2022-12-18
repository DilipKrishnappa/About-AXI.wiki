# YAML interface structure
All interface ports, transaction data, and configuration are declared and initialized with in the interface names in the interface YAML data structure.
This information is used to create the following content:
Classes: Transaction, interface level sequence base, random sequence, coverage, driver, monitor, agent, agent configuration, UVM reg predictor.  
• Package: Protocol package including all classes listed above.   
• BFMs: Driver and monitor.  
• Compilation flow: File list and Makefile.  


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
       - name: "has_coverage"
         type: "bit"
         value: '1'


The above code shows the code structure of the YAML JTAG interface structure it is found in the directory UVMF_JTAG with the file name jtag_interface.yaml

1. The Interface as the "jtag" namely it is used to hold the data information.
2. The clock and reset are used in the interface agent as 'clk' and 'rst' is a active low signal.
3. In the port declaration we declare the input and output signal of JTAG in perspective of Jtag_testbench
4. In transaction variable we can declare the signals that can used across any class it is like a transaction item
5. In configuration variable, we can declare the conditions, declare the no of slaves.




