**Fix**

1. Allow owner to edit work created by proxy:
    * https://github.com/uclibs/scholar_uc/commit/fe6cfa43199eecbf681c82a43fabc534c8e72f6e
        * app/jobs/attach_files_to_work_job.rb
        * spec/jobs/attach_files_to_work_job_spec.rb

1. Modifies show views to remove empty relationships:
    * https://github.com/uclibs/scholar_uc/commit/f42b4026e5fee356f44e95d3d69eb851154e248a
        * spec/views/curation_concerns/base/_relationships.html.erb_spec.rb

1. Fix SOLR file size:
    * https://github.com/uclibs/scholar_uc/commit/55fee00fe09a8489e7de4e83a1dacc083e9b5ad6
        * app/indexers/curation_concerns/file_set_indexer.rb
        * app/models/concerns/curation_concerns/collection_behavior.rb
        * spec/indexers/curation_concerns/file_set_indexer_spec.rb
        * spec/support/curation_concerns/factory_helpers.rb

1. Fixe batch edit:
    * https://github.com/uclibs/scholar_uc/commit/8d46f6a85e085589f8da34bb73f10ca8520dc3df
        * app/forms/sufia/forms/batch_edit_form.rb
        * spec/forms/sufia/forms/batch_edit_form_spec.rb
    * https://github.com/uclibs/scholar_uc/commit/6086af52d67028fe772be9456647236faba1b50b
        * app/views/batch_edits/edit.html.erb

1. Set file size upload and download limits:
    * https://github.com/uclibs/scholar_uc/commit/8d3110fc3f4eddea0340e8e705613f9ae629fd17
        * app/assets/javascripts/sufia/uploader.js
        * app/helpers/file_set_helper.rb
        * app/views/curation_concerns/file_sets/_actions.html.erb
        * app/views/curation_concerns/file_sets/media_display/_audio.html.erb
        * app/views/curation_concerns/file_sets/media_display/_default.html.erb
        * app/views/curation_concerns/file_sets/media_display/_office_document.html.erb
        * app/views/curation_concerns/file_sets/media_display/_pdf.html.erb
        * app/views/curation_concerns/file_sets/media_display/_video.html.erb
        * spec/helpers/file_set_helper_spec.rb
        * vendor/assets/javascripts/fileupload/jquery.fileupload-validate.js

1. Hide group share tab:
    * https://github.com/uclibs/scholar_uc/commit/6fc70b431a3ebf62d90769517a5081c35b09c344
        * app/views/curation_concerns/base/_form_share.html.erb


1. Fix batch upload:
    * https://github.com/uclibs/scholar_uc/commit/49f6ba54182435aecc7773fa88ab575196c47097
        * spec/controllers/sufia/batch_uploads_controller_spec.rb
    * https://github.com/uclibs/scholar_uc/commit/704f87dc980ee38d192839eba47e62e93e0fb87f
        * app/jobs/batch_create_job.rb
        * app/views/sufia/uploads/_js_templates.html.erb
        * spec/factories/operations.rb
        * spec/jobs/batch_create_job_spec.rb
    * https://github.com/uclibs/scholar_uc/commit/ab2a29c2c1f0fa623170381a2200ace16bd08cd3
        * app/forms/sufia/forms/batch_upload_form.rb
        * app/views/curation_concerns/base/_form_metadata.html.erb
        * spec/forms/sufia/forms/batch_upload_form_spec.rb
    * https://github.com/uclibs/scholar_uc/commit/4214c5b2c87c87e00c42298340a10ed0c7921372
        * app/models/batch_upload_item.rb
    * https://github.com/uclibs/scholar_uc/commit/df70d2be26a5b116a1bb241951e012fb8ec1332b

1. Fix smart title sort in catalog and dashboard:
    * https://github.com/uclibs/scholar_uc/commit/75d268455f47a23193bdfe41931eff7ba5c94287
        * app/indexers/curation_concerns/collection_indexer.rb
        * app/indexers/sufia/work_indexer.rb
        * spec/indexers/curation_concerns/collection_indexer_spec.rb

1. Auto-populate creator field and switch names for proxy:
    * https://github.com/uclibs/scholar_uc/commit/b9aff424abe1bd9b6b1a528e924e07810107f0cd
        * app/views/curation_concerns/base/_guts4form.html.erb
        * spec/models/user_spec.rb

1. Fix floating footer bug and affix to bottom of browser window at all times:
    * https://github.com/uclibs/scholar_uc/commit/c041c656889743aacc1c3566cfdc4c23ed6cf364
        * app/views/layouts/curation_concerns/1_column.html.erb
        * app/views/layouts/homepage.html.erb
        * app/views/shared/_footer.html.erb

1. Style cleanup on + Add Additional: 
    * https://github.com/uclibs/scholar_uc/commit/0f2838e6dac3c0055288906d0d2e08462ce0c716
        * app/views/_logo.html.erb

1. Make rights field a non-repeatable field: 
    * https://github.com/uclibs/scholar_uc/commit/36078804e54d70b628841861478bd559403bb50f
        * app/views/records/edit_fields/_rights.html.erb