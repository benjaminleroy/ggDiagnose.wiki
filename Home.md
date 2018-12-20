Welcome to the ggDiagnose wiki!

This wiki contains documentation on the motivation for the project and structure recommendations and todos 😄.

---

`ggDiagnose` consists of 2 major functions; `ggDiagnose` and `dfCompile`.

The first, `ggDiagnose` provide ggplot2 graphics similar to what the base plot function would provide for the specific R objects. 

`dfCompile` provides the user with a data frame that could be used to create the `ggDiagnose` graphics for that specific object (or at least the vast majority of the graphic/graphics). This function is similar to `broom`'s `augment` and `tidy` functions.