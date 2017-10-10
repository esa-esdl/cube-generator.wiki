There is a need to create a meaningful pattern of the generated cube so that it can be easily identifiable and also easily integrated with any potential tools that consume the data.

For that, the following structure has been defined:

## Naming convention

```
esdc-${temporal_resolution}-${spatial_resolution}-${chunk_size}-${cube_model} 
```

## Directory structure

```
any-directory
  |- esdc-8d-0.25deg-1x720x1440-1.0.1_1
  |- esdc-8d-0.25deg-46x100x100-1.0.1_1
  |- esdc-8d-0.25deg-no_chunking-0.2.3_1
  |- esdc-8d-0.25deg-no_chunking-1.0.0_1
  |- esdc-8d-0.083deg-1x1080x1080-1.0.1_1
  |- esdc-8d-0.083deg-46x100x100-1.0.1_1
  |- esdc-8d-0.083deg-no_chunking-0.2.3_1
```