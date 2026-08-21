# Replication data

This analysis uses the replication package for:

> Narasimhan, S. & Weaver, J. (2024). "Polity Size and Local Government
> Performance: Evidence from India's Gram Panchayats."
> *American Economic Review*, 114(11): 3385–3426.

The data are not redistributed here. To reproduce:

1. Download the replication package from the AEA data archive
   (openICPSR, linked from the article page).
2. Place the cleaned Stata files in `data/cleandata/`.
3. The notebook globs `data/cleandata/*.dta` and loads every file it finds.

Expected: `.dta` files keyed on village-level 1991 and 2011 census records.
