## Default Ingredient
Property name (old schema) | Property name (new schema)   | Description | 
|---|---|---|
`color`|| [r, g, b]
 ~~`coordsystem`~~ | Moved to `representations`: coordinate_system | 'left' or 'right' depending on generating software
`cutoff_boundary`
`cutoff_surface`
distExpression | distance_expression | Used to calculate weights as a function of distance. `overwrite_distFunc` is always true so this does not get used
distFunction | distance_function | Used to calculate weights as a function of distance. `overwrite_distFunc` is always true so this does not get used
 ~~`encapsulatingRadius`~~ | removed from input props, calculated instead | radius of the smallest sphere that completely encapsulates the ingredient
~~`excluded_partners_name`~~ | move to `partners` |
force_random
gradient
isAttractor | is_attractor
jitterMax | max_jitter | vector with maximum jitter distance in units of grid spacing
~~`meshFile`~~ | Moved to `representations` |
~~`meshName`~~ | Moved to `representations` |
~~`meshObject`~~ | Moved to `representations` |
~~`meshType`~~ | Moved to `representations` |
molarity
~~`name`~~ | Removed from recipes, the key is the name |
nbJitter | jitter_attempts | number of jitter attempts
nbMol | count | discrete number of entities, overrides molarity (?)
offset
~~`orientBiasRotRangeMax`~~ | changed too an array `orient_bias_range` | maximum of the rotation range for orientation bias
~~`orientBiasRotRangeMin`~~ | changed too an array `orient_bias_range` | minimum of the rotation range for orientation bias
overwrite_distFunc | overwrite_distance_function
~~`packing`~~ | Old attribute, replaces with packingMode
packingMode | packing_mode
packingPriority | packing_priority
++ partners | Class Partners, see below |
~~`partners_name`~~ | moved to `partners.name`
~~`partners_position`~~ | moved to `partners.position`
~~`partners_weight`~~ | moved to `partners.weight`
~~`pdb`~~ | Moved to `representations` |
perturbAxisAmplitude | perturb_axis_amplitude
placeType | place_type
~~`position`~~ | Moved to specific subtypes| Need disambiguation between `position`, `positions`, `positions2`
~~`positions`~~ | Moved to specific subtypes| Need disambiguation between `position`, `positions`, `positions2`
~~`positions2`~~ | Moved to specific subtypes| Need disambiguation between `position`, `positions`, `positions2`
principalVector | principal_vector
~~`proba_binding`~~| moved to `partners.probability_binding`
~~`proba_not_binding`~~ | moved to `partners.probability_repelled`
~~`properties`~~
~~`radii`~~ | Removed for general, only in multi_sphere represenations | Need disambiguation between `radii`, `radius`
~~`rradius`~~ | Moved to specific subtypes | Need disambiguation between `radii`, `radius`
`rejectionThreshold` | `rejection_threshold`
++ `representations`
resolution_dictionary
rotAxis | rotation_axis
rotRange | rotation_range
~~`source`~~  | moved to `representations`
~~`sphereFile`~~ | moved to `representations`
Type | type
useOrientBias | | should be removed (?)
useRotAxis | use_rotation_axis
weight

```Json 
            "partners": {
                "names": [],
                "probability_binding": 0.5,
                "positions": [], // what is this used for? is it a relative position?
                "excluded_names": [],
                "probability_repelled": 0.5,
                "weight": 0.2,
            },
```

```Json
            "representations": {
                "mesh": {
                    "path": "",
                    "name": "",
                    "format": "",
                    "coordinate_system": "left"
                },
                "atomic": {
                    "id": "1hbv",
                    "format": "pdb",
                    "transform": { // optional 
                        "center": true,
                        "translate": [
                            55.3107,
                            -0.0190,
                            -50.2087
                        ],
                        "rotate": [
                            0.98901586336191682,
                            -0.0,
                            -0.14780941112961066,
                            -0.0
                        ]
                    }
                },
                // OR 
                "atomic": {
                    "path": "",
                    "name": "",
                    "format": "",
                },
                "packing": {
                    "path": "autoPACKserver/collisionTrees/",
                    "name": "HIV1_VPU_Hyb_0_1_0.sph",
                    "format": "sph",
                }
                // OR 
                "packing": {
                    "radii": [],
                    "positions": []
                }
            },
```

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