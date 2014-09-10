ChIPprofileSimilarity
=====================

This package calculates metrics to estimate the level of similarity between two ChIP profiles.

The four metrics are:

* **RATIO_AREA**: The ratio between the areas. The larger value is always divided by the smaller value. `NA` if minimal threshold is not respected.

* **DIFF_POS_MAX**: The difference between the maximal peaks positions. The difference is always a positive value.

* **RATIO_MAX_MAX**: The ratio between the maximal peaks values. The larger value is always divided by the smaller value. `NA` if minimal threshold is not respected.

* **RATIO_INTERSECT**: The ratio between the intersection area and the total area. `NA` if minimal threshold is not respected.

## NOTE ##

To use this current development version, the use of the development version of the R6 package is mandatory. To be installed, it requires the devtools package :

```
install.packages("devtools")
devtools::install_github('wch/R6', build_vignettes = FALSE)
```

## Authors ##

[Astrid Louise Deschenes](http://ca.linkedin.com/in/astriddeschenes "Astrid Louise Deschenes"), Elsa Bernatchez, [Charles Joly Beauparlant](http://ca.linkedin.com/pub/charles-joly-beauparlant/89/491/3b3 "Charles Joly Beauparlant"), [Fabien Claude Lamaze](http://ca.linkedin.com/in/fabienlamaze/en "Fabien Claude Lamaze"), [Rawane Samb](http://ca.linkedin.com/in/rawanesamb "Rawane Samb"), [Pascal Belleau](http://ca.linkedin.com/in/pascalbelleau "Pascal Belleau") and [Arnaud Droit](http://ca.linkedin.com/in/drarnaud "Arnaud Droit").

See [Arnaud Droit Lab](http://bioinformatique.ulaval.ca/home/ "Arnaud Droit Lab") website.

## License ##

This package and the underlying metagene code are distributed under the Artistic license 2.0. You are free to use and redistribute this software. 

For more information on Artistic 2.0 License see [http://opensource.org/licenses/Artistic-2.0](http://opensource.org/licenses/Artistic-2.0)

## Bugs/Feature requests ##

If you have any bugs or feature requests, [let us know](https://github.com/adeschen/ChIPprofileSimilarity/issues). Thanks!

