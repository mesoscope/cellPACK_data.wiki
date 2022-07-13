|Old recipe options   |  New config file   | New recipe settings | 
|---|---|---|
| ~~`saveResult`~~ | If an `out` file is provided, then save
| ~~`resultfile`~~ | `out`: folder to save result files to  |
| ~~`EnviroOnly`~~ | Removed, is set in the code but never read from the recipe | 
| ~~`cancelDialog`~~ | Removed, is set in the code but never read from the recipe | 
| ~~`pickWeightedIngr`~~ | Removed, is always set to true | 
| `pickRandPt` | `ordered_packing`, optional boolean, set to false | 
| ~~`ingrLookForNeighbours`~~ | Removed, inferred from the presence of these settings |
| `overwritePlaceMethod` | `overwrite_place_method`|
| `boundingBox`| `bounding_box`|
| ~~`smallestProteinSize`~~ | Removed, is calculated |
| | `spacing`: new, to set the grid spacing independent of ingredient size |
| ~~`largestProteinSize`~~ | Removed, is calculated |
| ~~`computeGridParams`~~ | Removed, is never read from the recipe | 
| ~~`windowsSize`~~ | Removed, is never read from the recipe | 
| `runTimeDisplay` | `live_packing`| 
| `placeMethod` | `place_methods` Can be either a single setting or a list of methods to run Default: `"jitter"` |
| ~~`use_gradient`~~ | Removed, if gradient is included, will be used |
| `gradients` | | `gradients`|
| `innerGridMethod` | `inner_grid_method` |
| ~~`freePtsUpdateThreshold`~~ | Removed,  never read from the file|
| `use_periodicity` | `use_periodicity` |
| ~~`_timer`~~ | Removed |
| ~~`_hackFreepts`~~ | Removed |
|| `dimensions` : Default to 3 |
|| `format`: format for the results file, default to `simularium` |
|| `show_grid_plot` : default to false, plots grid values via plotly | 
|| `save_analyze_results`: default to false, saves analysis plots to out folder |
|| `show_grid`: in 2D will use plotly to show grid, in 3D will add objects to the scene |


``` JSON
"config": {
        "place_method": "RAPID",
        "overwrite_place_method": true,
        "live_packing": false,
        "inner_grid_method": "bhtree",
        "spacing": 12,
        "out": "", 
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

TODO: add version to config file


Current command line: 

`~ analyze -p jitter -f json  -np -r /Users/meganriel-mehan/dev/allen-inst/cellPack/cellpack/cellpack/test-recipes/partner_packing.json`

New command line proposal: 

`~ pack -r PATH_TO_RECIPE -c PATH_TO_CONFIG`