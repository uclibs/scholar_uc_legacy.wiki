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

1. Fixed batch edit:
    * https://github.com/uclibs/scholar_uc/commit/8d46f6a85e085589f8da34bb73f10ca8520dc3df
        * app/forms/sufia/forms/batch_edit_form.rb
        * spec/forms/sufia/forms/batch_edit_form_spec.rb
    * https://github.com/uclibs/scholar_uc/commit/6086af52d67028fe772be9456647236faba1b50b
        * app/views/batch_edits/edit.html.erb --Probably not!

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

**Feature**
1. Adds avatars to collections: 
    * https://github.com/uclibs/scholar_uc/commit/d0b22d755ebf4a70a357d7e9fbf02d526e1c314b
        * app/views/catalog/_thumbnail_list_collection.html.erb

1. Add submitter to work show page:
    * https://github.com/uclibs/scholar_uc/commit/85053ebbc99ef3ddcb5d2cdfcff8b449cef0b36d
        * app/presenters/curation_concerns/presents_attributes.rb

1. Disable Lease option:
    * https://github.com/uclibs/scholar_uc/commit/d3e3c0dcfc37be3dc9fc9f151600c08e2ef7e8f5
        * app/views/curation_concerns/base/_form_visibility_component.html.erb

1. Rename Contributors to People and allow searching:
    * https://github.com/uclibs/scholar_uc/commit/110e4b07719c65ecc2902d754975455af5f1003a
        * app/views/_controls.html.erb
    * https://github.com/uclibs/scholar_uc/commit/125c114ea0e76b6074a5bcf1b5029667ab70b94a
        * spec/controllers/users_controller_spec.rb

1. Install UV and RIIIF:
    * https://github.com/uclibs/scholar_uc/commit/a86caef865eabb5354b6a903911e6420bea9822c
        * app/views/curation_concerns/base/_representative_media.html.erb
        * app/views/curation_concerns/file_sets/media_display/_image.html.erb
        * spec/presenters/sufia/work_show_presenter_spec.rb
        * spec/presenters/sufia/file_set_presenter_spec.rb
    * https://github.com/uclibs/scholar_uc/commit/f03df88ad315cc73b0d4ddbd211267e85d500d43

1. Send emails:
    * https://github.com/uclibs/scholar_uc/commit/7fcab44e88d48cf2e64cc869cb3c6c3eae4a7d55
        * app/controllers/depositors_controller.rb
    * https://github.com/uclibs/scholar_uc/commit/4d7238f33d8896034f6ff01f0e23409997d7dfc2
        * spec/controllers/depositors_controller_spec.rb

1. Add New User Welcome page:
    * https://github.com/uclibs/scholar_uc/commit/7d2c429c781a4eb02e5896709ee17f02b0e240fe
        * app/controllers/concerns/sufia/controller.rb
        * app/jobs/user_edit_profile_event_job.rb

1. Use New Work page instead of Modal:
    * https://github.com/uclibs/scholar_uc/commit/bb5506f279cc05341191d55ff905c627e124da52
        * app/views/sufia/homepage/index.html.erb

1. DOI Minting: 
    * https://github.com/uclibs/scholar_uc/commit/fc9a593c050a699e86eab026cc275cddeb0681f2
        * app/views/curation_concerns/base/show.html.erb

1. Add ORCID Integration:
    * https://github.com/uclibs/scholar_uc/commit/3eb11200601b73224fe2126381c1c636aebedc40
        * app/views/users/_edit_primary.html.erb
        * app/views/users/_user_info.html.erb

1. Add multiple work types (Article, Document, Image, Video, ETD, Dataset, Student Work):
    * https://github.com/uclibs/scholar_uc/commit/ed964b92724110186dc75e01b1505c30bcb6f471
        * app/controllers/concerns/scholar/works_controller_behavior.rb

1. Show only contributers and non-admin in user list:
    * https://github.com/uclibs/scholar_uc/commit/228d32332566b06084cb266c8cc24a60b7dddfe3
        * app/views/users/_left_sidebar.html.erb
        * app/views/users/_search_form.html.erb
        * app/views/users/index.html.erb

1. Adds Permalinks:
    * https://github.com/uclibs/scholar_uc/commit/b53d158e4e87466927d644366b2c5b5b6d4f7649
        * app/controllers/concerns/sufia/collections_controller_behavior.rb
        * app/controllers/concerns/sufia/users_controller_behavior.rb

1. Add auto-populate for creator (over-writes guts_4_form to publish user names in the DOM):
    * https://github.com/uclibs/scholar_uc/pull/1005/commits/b9aff424abe1bd9b6b1a528e924e07810107f0cd
        * app/views/curation_concerns/base/_guts4form.html.erb

1. Add auto-populate for creator (over-writes guts_4_form to publish user names in the DOM):
    * https://github.com/uclibs/scholar_uc/pull/1005/commits/b9aff424abe1bd9b6b1a528e924e07810107f0cd
        * spec/models/user_spec.rb