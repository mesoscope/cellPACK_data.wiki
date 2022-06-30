1. pull out config options into a separate file (remove from the recipe file and also add our new command line options)
```Json
    "config": {
        "place_method": "RAPID",
        "overwrite_place_method": true,
        "live_packing": false,
        "inner_grid_method": "bhtree",
        "spacing": 12,
        "out": "", // if provided, saveResult is
        "periodic_boundary": false,
        "bounding_box": [
            [
                -2482,
                -2389,
                100
            ],
            [
                2495,
                2466,
                2181
            ]
        ]
    }
```
2. new recipe: 
```Json
{
    "version": "1.6",
    "format_version": "2", 
    "name": "HIV",
    "gradients": [
        {
            "name": "gradRadSPIKE",
            "direction": [
                -480,
                -480,
                0
            ],
            "radius": 1380,
            "description": "",
            "weight_mode": "linear",
            "pick_mode": "rnd",
            "gblob": 4,
            "mode": "radial",
            "active": true
        },
        {
            "name": "gradRadMA",
            "direction": [
                480,
                480,
                0
            ],
            "radius": 1380,
            "description": "",
            "weight_mode": "linear",
            "pick_mode": "rnd",
            "gblob": 4,
            "mode": "radial",
            "active": true
        }
    ],
    "objects": {
        "id-high-conc": {
            ...settings
        },
        "HIV1_envelope_Pack_145_0_2_0": {
            ...settings
        },
        "HIV1_envelope_inside": {
            is_container: true,
            ...settings,
            "name": "Blood Plasma",
            "geometry": {
                "path": "",
                "name": "",
                "format": ""
            },
            "available_regions": {
                "inner-leaflet": {
                    ...settings,
                }
            }
        },
        "HIV1_VPU_Hyb_0_1_0":{
            "version": 1,
            "jitter_attempts": 10,
            "orient_bias_range": [-3.1415927, 3.1415927],
            "rotation_range": 6.2831,
            "gradient": "",
            "representations": {
                "mesh": {
                    "path": "",
                    "name": "",
                    "format": "",
                    "coordinate_system": "left"
                },
                "atomic": {
                    "id": "",
                    "format": "pdb"
                },
                "packing": {
                    "path": "autoPACKserver/collisionTrees/",
                    "name": "HIV1_VPU_Hyb_0_1_0.sph",
                    "format": "",
                    "radii": [],
                    "positions": []
                }
            },
            "cutoff_boundary": 0,
            "jitter_max": [
                0.2,
                0.2,
                0.01
            ],
            "perturb_axis_amplitude": 0.1,
            "encapsulating_radius": 42,
            "partners": {
                "names": [],
                "probability_binding": 0.5,
                "positions": [], // what is this used for? is it a relative position?
                "excluded_names": [],
                "probability_repelled": 0.5,
                "weight": 0.2,
            },
            "principal_vector": [
                0,
                0,
                1
            ],
            "packing_mode": "random",
            "type": "multi_sphere",
            "rejection_threshold": 50,
            "place_type": "panda_bullet",
            "cutoff_surface": 42,
            "use_mesh_rb": false,
            "rotation_axis": []
        },
         // use this format to over write specific keys while using the database defaults for everything else
        "database_ingredient": {
             "mesh": "new_mesh", 
             "inherit": [path_to_database]
    },
    "composition": [
        {   "id": "top_level", // this is the root of the tree (ie holds all other containers), it will get the bounding box as it's geo
            "regions: {
                "interior": ["HIV1_envelope_inside", "HIV1_envelope_Pack_145_0_2_0", "result_file.json"]
                
        {
            "id": "HIV1_envelope_inside",
            "regions": {
                "inner-leaflet": [],
                "surface": [{"id": "HIV1_envelope_Pack_145_0_2_0", "count": 0, "priority": -1, version: "1"}],
                "interior": ["HIV1_envelope_Pack_145_0_2_0"]
            }
        },
        {
            "id": "HIV1_envelope_Pack_145_0_2_0",
            "regions": {
                "inner-leaflet": [],
                "surface": [
                    "HIV1_envelope_Pack_145_0_2_0"
                ],
                "interior": [
                    "HIV1_envelope_Pack_145_0_2_0"
                ]
            }
        }

    ]
}
```