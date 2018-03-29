Hyrax 2.0.0 includes many new features and bug fixes. Highlights include:

1.  Consolidated user and admin dashboards into a single, collapsible dashboard, including new functionality to:
1.  Change site colors via dashboard settings UI
1.  Customize About, Help, Terms, and Agreement pages in an in-browser editor
1.  Translated user interface into five new languages: German, French, Italian, Portuguese, and Chinese (adding to English and Spanish)
1.  Added embargo and lease management views
1.  Disentangled licenses from rights statements, making rights statements a required field by default. You may need to update your translation files to use the new rights_statement_tesim instead of the old rights_tesim
1.  Moved editable content blocks from homepage into dashboard settings UI
1.  Improved ingest job pipeline, now agnostic with regard to whether ingest is happening in a single-filesystem context or a multi-node/cloud context
1.  Improved support for nested data structures and controlled vocabularies in metadata fields, connecting GeoNames to the Location field and persisting both labels and URIs
1.  Added a new background job for invoking the Fedora import-export tool
1.  Granted all administrative users the ability to manage all administrative sets