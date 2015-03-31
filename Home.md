similaRpeak
=====================

### Metrics to estimate the level of similarity between two ChIP profiles.

The metrics are:

* **RATIO_AREA**: The ratio between the profile areas. The first profile is always divided by the second profile. `NA` is returned if minimal area threshold is not respected for at least one of the profiles.

* **DIFF_POS_MAX**: The difference between the maximal peaks positions. The difference is always the first profile value minus the second profile value. `NA` is returned if minimal peak value is not respected. A profile can have more than one position with the maximum value. In that case, the median position is used. A threshold argument can be set to consider all positions within a certain range of the maximum value. A threshold argument can also be set to ensure that the distance between two maximum values is not too wide. When this distance is not respected, it is assumed that more than one peak is present in the profile and `NA` is returned. 

* **RATIO_MAX_MAX**: The ratio between the maximal peaks values in each profile. The first profile is always divided by the second profile. `NA` if minimal peak value threshold is not respected for at least one of the profiles.

* **RATIO_INTERSECT**: The ratio between the intersection area and the total area of the two profiles. `NA` if minimal area threshold is not respected for the intersection area.

* **RATIO_NORMALIZED_INTERSECT**: The ratio between the intersection area and the total area of two normalized profiles. The profiles are normalized by dividing them by their average value. `NA` if minimal area threshold is not respected for the intersection area.

* **SPEARMAN_CORRELATION**: The Spearman's rho statistic between profiles.


![Metrics](https://cloud.githubusercontent.com/assets/7254636/4464418/8d20186a-48d3-11e4-8fda-65fe046cafa5.gif)


##How to do it…##

[Demo: Comparison of 2 profiles](https://github.com/adeschen/similaRpeak/wiki/Demo:-Comparison%C2%A0of%C2%A02%C2%A0profiles)

[Use metagene package To extract ChIP-Seq profiles used as input in similaRpeak package](https://github.com/CharlesJB/metagene/wiki/Extract-ChIP-Seq-profiles-using-metagene)

## Authors ##

[Astrid Louise Deschenes](http://ca.linkedin.com/in/astriddeschenes "Astrid Louise Deschenes"), Elsa Bernatchez, [Charles Joly Beauparlant](http://ca.linkedin.com/pub/charles-joly-beauparlant/89/491/3b3 "Charles Joly Beauparlant"), [Fabien Claude Lamaze](http://ca.linkedin.com/in/fabienlamaze/en "Fabien Claude Lamaze"), [Rawane Samb](http://ca.linkedin.com/in/rawanesamb "Rawane Samb"), [Pascal Belleau](http://ca.linkedin.com/in/pascalbelleau "Pascal Belleau") and [Arnaud Droit](http://ca.linkedin.com/in/drarnaud "Arnaud Droit").

See [Arnaud Droit Lab](http://bioinformatique.ulaval.ca/home/ "Arnaud Droit Lab") website.

## NOTE ##

To use this current development version, the use of the development version of the R6 package (>= 2.0) is mandatory.

## License ##

This package and the underlying similaRpeak code are distributed under the Artistic license 2.0. You are free to use and redistribute this software. 

For more information on Artistic 2.0 License see [http://opensource.org/licenses/Artistic-2.0](http://opensource.org/licenses/Artistic-2.0)

## Bugs/Feature requests ##

If you have any bugs or feature requests, [let us know](https://github.com/adeschen/similaRpeak/issues). Thanks!
