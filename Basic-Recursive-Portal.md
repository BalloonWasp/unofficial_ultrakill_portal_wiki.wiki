If your Portal is meant to be infinitely recursive, or is able to see itself, the setup in [[Basic Portal Usage]] will render its `entry` & `exit` as a black quad, or nothing at all.

Why's that? Well there's a little more setup.

Here we'll change some more fields:
* `CanSeeItself` to true
* `AppearsInRecursions` to true
* `SupportInfiniteRecursions` to true
* `MaxRecursions` to at least 3, not recommended to go higher

Refer to the [[Portal]] page for further clarification on what the above variables do