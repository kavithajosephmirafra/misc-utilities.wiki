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

## VARIABLES  
_**UVM_HDL_MAX_WIDTH**_ 

parameter int UVM_HDL_MAX_WIDTH = UVM_HDL_MAX_WIDTH  

Sets the maximum size bit vector for backdoor access. This parameter will be looked up by the DPI-C code  
 using: vpi_handle_by_name( “uvm_pkg::UVM_HDL_MAX_WIDTH”, 0);  
  
## METHODS  
  
**_uvm_hdl_check_path_**  

import "DPI-C" context function int uvm_hdl_check_path(string path) 

Checks that the given HDL path exists.  Returns 0 if NOT found, 1 otherwise.  

**_uvm_hdl_deposit_**    

import "DPI-C" context function int uvm_hdl_deposit(string path,uvm_hdl_data_t value)

Sets the given HDL path to the specified value.  Returns 1 if the call succeeded, 0 otherwise.  
  
_**uvm_hdl_force**_  

import "DPI-C" context function int uvm_hdl_force(string path,uvm_hdl_data_t value)  

Forces the value on the given path.  Returns 1 if the call succeeded, 0 otherwise.  

_**uvm_hdl_force_time**_  

task uvm_hdl_force_time(string path,uvm_hdl_data_t value,time force_time = 0)  

Forces the value on the given path for the specified amount of force_time.  If force_time is 0, `uvm_hdl_deposit` is called.  Returns 1 if the call succeeded, 0 otherwise.  


