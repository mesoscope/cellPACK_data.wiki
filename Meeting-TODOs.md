## Old schema example:
3 containers
ingredients: 3 different sized spheres (single sphere), one with a sphere tree (multi sphere)
- cystoplasme: 
    - sphere tree (C)
- compartment A
    - interior: sphere A
    - surface: sphere B 
- compartment B
    - interior: sphere A
    - surface: sphere C
- compartment C
    - interior: sphere B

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
