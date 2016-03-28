# Welcome to the flexible_features wiki!

## Example Usage

A shop has a catalog of products.
But often the catalog is arranged in a tree of catalogs.
Each subcatalog has its own type of products.
For instance the master catalogue can have these two subcatalogs: books and movies.

Books have authors and movies have a director.
In our Product class we will soon get swamped with attributes if we add an author and a director attribute.
Because each category of product has its own set of attributes with little overlap.
An attribute which all products have for instance, is a price.

This gem tries to solve that problem by introducing a list of feature descriptors for the catalog.
And a list of features for the product. Each feature also belongs to a feature descriptor.

The feature descriptor has to contain as much information which is needed to let a feature act as an attribute.
All that is needed for instance for a product form to present the feature field.

