## Old schema example:
3 containers
ingredients: 3 different sized spheres (single sphere), one with a sphere tree (multi sphere)
- cystoplasme: 
    - sphere tree A (sphere_tree_A.sph)
- compartment A
    - interior: sphere A (radius 25)
    - surface: sphere B (radius 50)
- compartment B
    - interior: sphere A (radius 25)
    - surface: sphere C (radius 75)
- compartment C
    - interior: sphere B (radius 25)

[Example recipe link](https://alleninstitute-my.sharepoint.com/:u:/g/personal/saurabh_mogre_alleninstitute_org/Ednj-_S2kalIr71KFcbgmxcBxbDy9m2qBPXeHT5PJ0QD_g?e=gHvfzE)

## New schema example
1. 3 containers (identical to the old example)
2. 1 nested (couldn't do before)
3. config file

Improvements:
- Representations are grouped and clearer
- Reusing ingredients (clearer)
- Separate object and composition section
- Pull out non intrinsic properties (ie count/priority)
    - Separate out non intrinsic properties of the recipe (config file)
- Over ride specific settings of an ingredient 
    - Less repetitive properties/ less room for human error 
- key names, flags, radii/ecap radius etc 
- Generalized representations for regions

List of deprecated features
