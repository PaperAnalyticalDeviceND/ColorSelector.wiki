## Defines for printers and parts
Constants
```
# Synthetic data code
# defines
model_outputs = 4

# printer defines, assumes common part locations
print_data_length = 9 # we need 9 randoms to represent the printer data
print_3D_loc = 0
print_3D_length = 3
print_3D_x_loc = 0
print_3D_y_loc = 1
print_3D_z_loc = 2
print_tolerence_loc = 3
print_overhang_loc = 4
print_material_loc = 5

# materials locations
print_material_Stainless_loc = 5
print_material_PLA_loc = 6
print_material_ABS_loc = 7
print_material_ABS_M30_loc = 8

# part defines
part_data_length = 11   # we need 11 randoms to represent the part data
part_orientation_xz_loc = 9
part_orientation_yz_loc = 10

# materials locations
part_material_Steel_loc = 5
part_material_Aluminum_loc = 6
part_material_PLA_loc = 7
part_material_ABS_loc = 8
```

## Failing example data for printer/part

Data
```
def test_eval():
    printer = Printer(
        manufacturer="Creality3D",
        model="Ender 5",
        location="POINT(41.6620 -86.1586)",
        volume_x=220.0,
        volume_y=220.0,
        volume_z=300.0,
        print_tolerance=0.04,
        max_overhang=45.0,
        min_feature_size=0.1,
        materials=["PLA", "ABS"],
        preferred_material="PLA",
        material_tensile_strength=37.0,
        material_density=0.00125,
        max_thermal_range=60.0,
        min_thermal_range=-5.0,
        technologies=["Material Extrusion"],
    )

    part = Part(
        description="bullet tube adapter v4_0",
        volume_x=40.1,
        volume_y=20.3,
        volume_z=10.6,
        minimum_tolerance=0.3,
        material=["Steel"],
        finish="Chrome Plate",
        original_manufacture_method="Casting",
        threaded=False,
        special_surface_finish=False,
        tight_tolerance_bore=False,
        preferred_orientation="x_y",
        overhang=47.0,
        overhang_geometry_type="Cantilever",
        minimum_feature_size=0.01,
        enclosed_volume=False,
        orientation_feature="Concentric Structure",
        support_required=True,
        is_it_printable=True,
        proposed_material=["Stainless steel"],
        infill=70.0,
        infill_geometry="Hexagonal",
        post_processing_required=True,
        post_processing="drill 5.7 mm hole",
        finishing_required=True,
        finishing="Hand Polish",
        corrosion_resistance_met=True,
    )
```

Input to NN after processing
```
//Printer
[[0.73333333 0.73333333 1. //XYZ
0.13333333 // tol
1. //over  should be 0.96       
0.      1.         1.         0. // PLA/ABS

//Parts
0.13366667 0.06766667 0.03533333 //XYZ
1.   //tol      
1.    //over     
1.          0.         0.         0. //material
0.         0.        ]]
```

NN Output
```
[9.7164166e-01 9.9988902e-01 4.3883970e-06 3.9421229e-05 1.0430402e-10]
```

## Passing example data for printer/part

Data
```
part = Part(
        description="D11772 RevB",
        volume_x=13,
        volume_y=11,
        volume_z=9,
        minimum_tolerance= 2.54, # 0.1*25.4, #in
        material=['PLA','ABS'],
        finish="Acetone Smoothing",
        original_manufacture_method="rolled stock",
        threaded=True,
        special_surface_finish=False,
        tight_tolerance_bore=True,
        preferred_orientation="x-z",
        overhang=40,
        overhang_geometry_type="curve",
        minimum_feature_size=1.016, # 0.04*25.4, #in
        enclosed_volume=True,
        orientation_feature="null",
        support_required=True,
        is_it_printable=True,
        proposed_material=['PLA','ABS'],
        infill=25,
        infill_geometry="hexagonal",
        post_processing_required=True,
        post_processing="Sand off supports",
        finishing_required=True,
        finishing="hand polishing",
        corrosion_resistance_met=True,
    )
```
```
[[0.73333333 0.73333333 1.         0.01574803 0.9        0.
  1.         1.         0.         0.04333333 0.03666667 0.03
  1.         1.         0.         0.         1.         1.
  1.         0.        ]]
output`
[9.9993086e-01 9.9999893e-01 1.7534214e-08 9.9989212e-01 7.9844904e-05]
The part is not printable.
```

