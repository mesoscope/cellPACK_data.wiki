## Default Ingredient
Property name (old schema) | Property name (new schema)   | Description | 
|---|---|---|
coordsystem | coord_system | 'left' or 'right' depending on generating software
cutoff_boundary
cutoff_surface
distExpression | distance_expression | Used to calculate weights as a function of distance. `overwrite_distFunc` is always true so this does not get used
distFunction | distance_function | Used to calculate weights as a function of distance. `overwrite_distFunc` is always true so this does not get used
encapsulatingRadius | removed from input props, calculated instead | radius of the smallest sphere that completely encapsulates the ingredient
excluded_partners_name
force_random
gradient
isAttractor | is_attractor
jitterMax | max_jitter | vector with maximum jitter distance in units of grid spacing
meshFile | mesh_file
meshName | mesh_name
meshObject | mesh_object
meshType | mesh_type
molarity
name
nbJitter | num_jitter | number of jitter attempts
nbMol | count | discrete number of entities, overrides molarity (?)
offset
orientBiasRotRangeMax | orient_bias_rot_range_max | maximum of the rotation range for orientation bias
orientBiasRotRangeMin | orient_bias_rot_range_min | minimum of the rotation range for orientation bias
overwrite_distFunc | overwrite_dist_func
packingMode | packing_mode
packingPriority | packing_priority
partners_name
partners_position
partners_weight
pdb
perturbAxisAmplitude | perturb_axis_amplitude
placeType | place_type
position | | Need disambiguation between `position`, `positions`, `positions2`
positions | | Need disambiguation between `position`, `positions`, `positions2`
positions2 | | Need disambiguation between `position`, `positions`, `positions2`
principalVector | principal_vector
proba_binding
proba_not_binding
properties
radii | | Need disambiguation between `radii`, `radius`
radius | | Need disambiguation between `radii`, `radius`
rejectionThreshold | rejection_threshold
resolution_dictionary
rotAxis | rotation_axis
rotRange | rotation_range
source
sphereFile | sphere_file
Type | type
useOrientBias | | should be removed (?)
useRotAxis | use_rotation_axis
weight

## Sphere
Property name (old schema) | Property name (new schema)   | Description | 
|---|---|---|

## Sphere Tree
Property name (old schema) | Property name (new schema)   | Description | 
|---|---|---|

## Mesh (?)
Property name (old schema) | Property name (new schema)   | Description | 
|---|---|---|

## Grow/Cylinder
Property name (old schema) | Property name (new schema)   | Description | 
|---|---|---|

## Cube
Property name (old schema) | Property name (new schema)   | Description | 
|---|---|---|