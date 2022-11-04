# Misc Utilities  

## HDL access routines  
These routines provide an interface to the DPI/PLI implementation of backdoor access used by registers.  
  
### VARIABLES  

* `UVM_HDL_MAX_WIDTH`-Sets the maximum size bit vector for backdoor access.
  
### METHODS  

* `uvm_hdl_check_path`-Checks that the given HDL path exists.  

* `uvm_hdl_deposit`-Sets the given HDL path to the specified value.  

* `uvm_hdl_force`-Forces the value on the given path.  

* `uvm_hdl_force_time`-Forces the value on the given path for the specified amount of force_time.  

* `uvm_hdl_release_and_read`-Releases a value previously set with uvm_hdl_force.  

* ` uvm_hdl_release`-Releases a value previously set with uvm_hdl_force.  

* `uvm_hdl_read()`-Gets the value at the given path.  


