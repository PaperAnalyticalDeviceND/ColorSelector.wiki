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

Input
```
[[0.73333333 0.73333333 1.         0.13333333 1.         0.      1.         1.         0.         0.13366667 0.06766667 0.03533333
  1.         1.         1.         0.         0.         0.     0.         0.        ]]
```

Output
```
[9.7164166e-01 9.9988902e-01 4.3883970e-06 3.9421229e-05 1.0430402e-10]
```


