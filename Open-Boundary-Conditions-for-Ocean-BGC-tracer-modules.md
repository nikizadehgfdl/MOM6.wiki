## Design notes for querying OBGC modules for OBC properties of tracers
We intend to query the OBGC modules for properties such as the boundary condition filenames and variables to be read for segment data.
E.g., the generic tracer gtr1 has the following properties known to its modules and we want to pass on this information to MOM6
```
gtr1_OBC_SEGMENT_001_DATA_FILE = "obcs_001.nc"
gtr1_OBC_SEGMENT_001_DATA_VAR = "salt"
gtr1_OBC_SEGMENT_002_DATA _FILE= "obcs_002.nc"
gtr1_OBC_SEGMENT_002_DATA_VAR = "salt"
gtr1_OBC_SEGMENT_003_DATA _FILE= "obcs_003.nc"
gtr1_OBC_SEGMENT_003_DATA_VAR = "salt"
```
 

### Goal
Currently MOM6 can read the above info directly from its input paramfile (MOM_override).
The goal is to query the OBGC modules for this info rather than read it from MOM_override. 

### Call Stack
Currently this happens in the following call stack:

```
ocean_model_init:
  initialize_MOM:(MOM.F90)
    MOM_initialize_fixed:
      open_boundary_config:
        initialize_segment_data:
          allocate(segment%field(segment%num_fields))
          _allocate/init src buffers for the fields to be read later_	
    ... 
    call_OBC_register
    tracer_registry_init !this call only allocates CS%tracer_Reg 
    ...
    register_tracer(T&S)
    register_temp_salt_segments
    ...
    call_tracer_register(tracer/MOM_tracer_flow_control.F90)
      register_MOM_generic_tracer
        setup CS%tracer_Reg
     _At this point CS%tracer_Reg has all the tracers and can be queried._
    ...
    open_boundary_register_restarts

    tracer_flow_control_init
```

Note that the segment buffer initialization happens before the tracer registry so the external tracers are not yet registered to be queried. 
We need to postpone the segment initialization for external tracers to after the call to  call_tracer_register in MOM.f90 above.
