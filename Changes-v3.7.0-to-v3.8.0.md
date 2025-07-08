# Release notes

## DaeBuilder / FMI interoperability
 * The `DaeBuilder.export_fmu` function now returns a dictionary with the relative path for each generated file instead of just a list of generated files.
 * FMUs exported from CasADi now contains the serialized CasADi expressions defined by a so-called FMI Layered Standard. If the same FMU is imported into CasADi, a symbolic DaeBuilder instance instead of a standard (black-box C API) instance is created.