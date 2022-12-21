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
