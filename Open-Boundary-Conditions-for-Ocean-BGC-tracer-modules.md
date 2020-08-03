## Design notes for querying OBGC modules for OBC properties of tracers
We intend to query the OBGC modules for properties such as the boundary condition filenames and variables to be read for segment data.

### Current Scheme for getting the OBC parameters for external tracers
Use MOM6 get_param mechanism to get the properties from MOM_override. 
This could get tedious for 50 or so OBGC tracers in COBALT.
E.g.,
```
#override OBC_SEGMENT_001_DATA = "U=file:obcs.nc(u),V=file:obcs.nc(v),SSH=file:obcs.nc(zeta),TEMP=file:obcs.nc(temp),SALT=file:obcs.nc(salt),OBGC1=file:obgcs.nc(obgc1),OBGC2=file:obgcs.nc(obgc2),... 40 more"
#override OBC_SEGMENT_002_DATA = "U=file:obcs.nc(u),V=file:obcs.nc(v),SSH=file:obcs.nc(zeta),TEMP=file:obcs.nc(temp),SALT=file:obcs.nc(salt),OBGC1=file:obgcs.nc(obgc1),OBGC2=file:obgcs.nc(obgc2),... 40 more"
#override OBC_SEGMENT_003_DATA = "U=file:obcs.nc(u),V=file:obcs.nc(v),SSH=file:obcs.nc(zeta),TEMP=file:obcs.nc(temp),SALT=file:obcs.nc(salt),OBGC1=file:obgcs.nc(obgc1),OBGC2=file:obgcs.nc(obgc2),... 40 more"
```

### Goal: shift the burden to OBGC modules
A set of subroutine calls in MOM6 to query the OBGC modules for this info rather than read it from MOM_override. 
Ocean-BGC has its own mechanism to set these when tracers are added in source code and runtime override if necessary. 
 
### Challenges 
#### Where to put the query calls?
We have to delay these calls until after the OBGC tracers are registered and known by MOM6.
#### pre-allocate segment fields before their exact number is known. 
Current MOM6 scheme allocates segment fields based on the number of fields read from MOM_override in the above example.
However the exact number of OBGC tracers are not known before they registered, which happens much later in the call stack.
##### Quick&Dirty solution
Allocate a guessed at MAXIMUM number of additional fields. These fields are array of structs of pointers and don't take up much memory if the pointers are not allocated. 
##### Proper solution needs design change
Since the number of external tracers are not known to MOM6 at coding time a better data structure to have been used for segment fields would have been linked-list rather than array of types.

### Current call stack:

```
ocean_model_init:
  initialize_MOM:(MOM.F90)
    MOM_initialize_fixed:
      open_boundary_config:
        initialize_segment_data:                              <-- This is where it happens via MOM6 getparam
          allocate(segment%field(segment%num_fields))
          _allocate/init src buffers for the fields to be read later_	
    ... 
    call_OBC_register
    tracer_registry_init !this call only allocates CS%tracer_Reg 
    ...
    register_tracer(T&S)
    register_temp_salt_segments
    ...
    call_tracer_register(tracer/MOM_tracer_flow_control.F90) <-- This is where we first know about OBGC tracers
      register_MOM_generic_tracer
        setup CS%tracer_Reg
     _At this point CS%tracer_Reg has all the tracers and can be queried._
    ...
    open_boundary_register_restarts
    ...
    tracer_flow_control_init
```

Note that the segment buffer initialization happens before the tracer registry so the external tracers are not yet registered to be queried. 
We need to postpone the segment initialization for external tracers to after the call to  call_tracer_register in MOM.f90 above.

### Proposed (Quick&Dirty) call stack:

```
ocean_model_init:
  initialize_MOM:(MOM.F90)
    MOM_initialize_fixed:
      open_boundary_config:
        initialize_segment_data:                              <-- This is where it happens via MOM6 getparam
          allocate(segment%field(segment%num_fields + MAX_NUM_EXT_TRACERS))   <-- Proposed Quick change in MOM_open_boundary.F90
          _allocate/init src buffers for the fields to be read later_	
    ... 
    call_OBC_register
    tracer_registry_init !this call only allocates CS%tracer_Reg 
    ...
    register_tracer(T&S)
    register_temp_salt_segments
    ...
    call_tracer_register(tracer/MOM_tracer_flow_control.F90) <-- This is where we first know about OBGC tracers
      register_MOM_generic_tracer
        setup CS%tracer_Reg
        
        add_obgc_segment_data                                             <-- Proposed changes in MOM_generic_tracers.F90    
          loop_over_OBGC_tracers:
             segment%num_fields = segment%num_fields + 1                  <-- Dirty trick. Hope we are "friends".
             allocate and initialize segment%field(segment%num_fields)
    ...
    open_boundary_register_restarts

    ...
    MOM_initialize_state     <-- Proposed location of initialize_segment_data, Matt's working on this. No need for dirty tricks if this works
    ...

    tracer_flow_control_init
```