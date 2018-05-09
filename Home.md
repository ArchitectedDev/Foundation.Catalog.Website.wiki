# Required steps to get this working

## Content Editor
1. Go to /sitecore/templates/Foundation/Commerce Experience Accelerator/Commerce Control Panel/Storefront Settings/Catalog/Catalog Configuration we need to add the following items to the **Commerce Control Panel** group (Both are single line text and shared checkbox checked):-
* Default Store ID
* Start Navigation Category Path
1. Set the **Default Store ID** as appropriate and the **Start Navigation Category Path** as desired, e.g. _Departments_.
1. Go to _/sitecore/templates/System/Layout/Sections/Caching_ add **VaryByStoreCatalog** as _Checkbox_ with _Shared_ checked.
1. Go to _/sitecore/templates/System/Layout/Sections/Caching/Caching/VaryByStoreCatalog_ and update Title to Vary By Store Catalog
1. For the following items under /sitecore/layout/Renderings/Feature/Commerce Experience Accelerator/Commerce Catalog/Category Navigation check Vary By Store Catalog.
* Product List
* Subcategory Navigation
* Category Navigation
1. Go to _/sitecore/content/Sitecore/<Site Name>/Home/Product Catalog_ and set the **Category Datasource** to _/sitecore/Commerce/Catalog Management/Catalogs_.
1. Publish/Reindex.

## Project
1. In **CatalogConstants**, the IDs of the items will need to be updated to those created in the content editor above. (Potentially move to get by path instead)
1. Once the code has been deployed, I have been setting the cookie via the console window using the following document.cookie="STORE_ID=Habitat_Master|false"