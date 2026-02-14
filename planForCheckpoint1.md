1. Goals (Data preparation)
- Access JSC systems (JURECA / Jupyter-JSC)
- Retreive Sentinel-2 satelite data
- Organize project storage properly
- Select some scientifically valid products to work with
- Visualize at least one of those products


An Aquisition means one satelite pass over some specific tile at a specific date, its composed of the following:
- mutlispectral image bands
- XML based metadata
- quality masks (clouds, shadows)
- geographical data
- EXAMPLE: S2A_MSIL2A_20180615T112121_N0214_R037_T22WEB_20180615T142955.SAFE


Level-2A products
- They are atmospherically corrected? (does that just mean auto edited or adjusted by some standard?)
- Surface reflectance data
- Directly suitable for any analysis (probably just means that these 2A products are parsed from raw images into malleable form for analysis?)


Level-1C products
- taken as a reflection from the top of the atmosphere (just the image gotten from reflected light from the sun into the satelite scope?)
- needs more processing as im assuming its more raw in form



Finland being selected implications:
- will be working with latXlon coordinates
- Worth talking over how snow affects the landscape


Time window:
- march - october 2018

- can use:
-   March 2018
-   June 2018
-   September 2018
-   October 2018


Data must be stored in the project storage:
- /p/scratch/training2600/myTeam/data/
- data/
-   S2_march_2018/
-   S2_june_2018/
-   S2_september_2018/
-   S2_october_2018/