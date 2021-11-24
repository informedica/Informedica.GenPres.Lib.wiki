A library to map `Order` to `Equations` that can be solved by the `Informedica.GenSolver.Lib`, using the `Informedica.Units.Lib` to convert all values to base values.

The following model will be used for an `Order`:


![Order model](https://docs.google.com/drawings/d/e/2PACX-1vTgBB0m625rx2mrDYibTaQ2moIUVPkJNKTRm8yvvWu5JaOZE-HcyoDIFtfLjYQluqKkl23_p4qRJWQG/pub?w=1222&h=638)

So an `Order` consists of the following types:

- `Order`: models a specific order identified by an `Id`.
- `Prescription: models how an `Order` is prescribed. An `Order` can only be described in a single `Prescription`.
- `Orderable`: something that can be "ordered". An `Order` can have only one `Orderable`.
- `Component`: an `Orderable` can consist of 1 to `c` `Components`. 
- `Item`: a `Component` can contain 1 to `i` `Items`. An `Item` can have 1 to many `UnitGroup` variations.
- Each `Orderable`, `Component` and `Item` can have one or more `Dose`. The number of `Doses` depends on the `a` `Adust` of the `Order`

This means that you can express a `Dose` for example both per kg bodyweight and per BSA (body surface area). Each `Item` can be expressed both in, for example, mass units and molar units. 

The following quantities/values can be identified involved in calculation of an `Order`:




