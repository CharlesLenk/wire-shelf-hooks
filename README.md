# Handy Wire Shelf Hook

The Handy Wire Shelf Hook is designed to clip onto the rods of a wire shelf and hold most light-weight items you may put in a closet, such as umbrellas, lint rollers, and reusable shopping bags.

![](images/print.png)

## Printing

This model is designed to be printed on a standard consumer grade FDM printer using PETG or similar filament that
doesn't loosen easily under tension. PLA is not recommended because it's more likely to fail over time.

## Dimensions

With the default settings, the hook has a 20mm interior diameter, a 30mm exterior diameter, a width of 5mm, and
will clip to a 6.5mm rod. The export script generates hooks for rods from 4mm to 7mm in diameter, in 0.5mm increments.

These values and more can be edited directly in `hook.scad`, or by setting additional parameters in the included export script.

## Models in this Project

|Image|Name|File|Description|
|-|-|-|-|
|![](images/model.png)|`Hook`|`hook.scad`|The hook.|

# Project Setup for Local Editing

Everything below this point is only relevant if you want to download this project and make edits.

## Cloning this Repository

This project uses a submodule for common SCAD code. If the submodule is not initialized, the `openscad-utilities`
directory will be empty, and the project won't render.

To get the submodule code when cloning, add the `--recurse-submodules` option to the clone command. For example:
> `git clone [Project URL] --recurse-submodules`

If you've already cloned the project, run this command in the project root to pull down the submodule:
> `git submodule update --init`

## Exporting Model Files

There are two options for exporting the models:

1. Through the provided [SCAD Export](https://github.com/CharlesLenk/scad_export) script.
2. Manually through the [OpenSCAD](https://openscad.org/) UI.

Using a version of OpenSCAD with the Manifold rendering engine enabled is recommended. Manifold renders the models many
times faster than the older CGAL engine, regardless of how you export this project.

### 1. Exporting with the Script

The `export.py` script depends on SCAD Export. To set up SCAD Export and run the script, follow the
[SCAD Export quick start guide](https://github.com/CharlesLenk/scad-export/wiki/1.-Usage#quick-start).

### 2. Exporting Manually

1. Open `export map.scad` in OpenSCAD. This is the file that's used by the export script, and has a reference to the models in the project. For more advanced control over the model, or if no `export map.scad` exists in the project, the project `.scad` files can be used instead.
2. Set `name` at the top of `export map.scad` to the model to export, for example `name = "example_model";`. The available names
are listed in the `if/else` block in the same file.
3. If the file has other variables at the top, such as a size, set those to the values you want.
4. Using OpenSCAD's menu options, render the model, then export it.
