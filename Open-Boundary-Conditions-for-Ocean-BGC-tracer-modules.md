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
  initialize_MOM:
    MOM_initialize_fixed:
      open_boundary_config:
        initialize_segment_data:
          allocate(segment%field(segment%num_fields))
          allocate/init src buffers for the fields to be read later	
```

