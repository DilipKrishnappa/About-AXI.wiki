**YAML TESTBENCH**  
The test bench YAML data structure contains information about a bench’s name, top-level environment and a host of optional data regarding how to drive clocks and resets as well as active vs. passive mode settings for underlying BFMs. 
This information is used to create the following content:  
• Classes: Top level test, top level virtual sequence.  
• Package: Top level test package, top level sequence package, top level parameters package.  
• Modules: hdl_top, hvl_top  
• Compilation flow: File list and Makefile  

**code snippet for JTAG YAML**

      uvmf:  
        benches:  
         jtag:  
    
      active_passive:
      - bfm_name: jtag_agent_a
        value: ACTIVE
      - bfm_name: jtag_agent_b
        value: ACTIVE
        top_env: jtag

**syntax:**
             
              bfm_name: "<name>"
              value: "ACTIVE|PASSIVE"
Specifies if the given BFM (specified by "bfm_name") is ACTIVE or PASSIVE for this test bench. If left unspecified the BFM will be ACTIVE.

**Example:**

              active_passive:
               - bfm_name: jtag_agent_a
                 value: ACTIVE
               - bfm_name: jtag_agent_b
                 value: ACTIVE
               top_env: jtag

The top level testbench will instantiate the JTAG env (which in turn instantiates the ALU interface agents as well as the environment configuration class
1.  It facilitates the top-down configuration of the environment, which in turn configures the agents.
2.  It provides a default sequences and a default test to run
3.  It provides a simulation directory and makefile/run.do file for compiling and simulating the generated code
4. The code generated from the bench level config file is specific to the DUT it is testing and in general will be non-reusable 
code.