### Users
- Hide users until they have contributed content. 
  - TS: Users are not displayed in the catalog view in Sufia
  - See Github Scholar/[#1049](https://github.com/uclibs/scholar_uc/issues/1049)
- Hide users with the admin (manager) role  (LN: evaluate whether admin role is different with functionality in Sufia 7.x) 
  - TS: Users are not displayed in the catalog view in Sufia
  - See Github Scholar/[#1050](https://github.com/uclibs/scholar_uc/issues/1050)
- ~~Add new admins by adding them to a .yml file.~~
- ~~TS:  Here are the procedures for creating Admins in Sufia: https://github.com/uclibs/scholar_uc/wiki/Administrative-User~~
- Implement an ETD manager role  
  - LN: - I assume that this is to limit the ability to submit a particular work type to a particular account, the ETD manager. 
  - JV: Correct
  - See Github Scholar/[#1051](https://github.com/uclibs/scholar_uc/issues/1051)
- Rake task to generate users (for migrating content)
  - SC: This is a low priority 3.x task
  - See https://github.com/uclibs/scholar_uc/issues/1052
- Display welcome page to user when they log in first time
  - See https://trello.com/c/fDg3xVz0/62-as-a-new-user-i-want-to-receive-a-welcome-page-with-useful-information-please-advise-on-content-and-redirection-after-click-thro
- Email welcome message to user when they log in first time
  - See https://trello.com/c/0nnHoZWH/63-as-a-new-user-i-want-to-receive-and-email-notification-on-my-first-login-advise-on-content-of-email
- Allow users to change their password  
  - LN: non-shibboleth users
  - See https://trello.com/c/y3T1xMMF/64-as-a-non-uc-user-i-want-to-be-able-to-change-my-password-should-we-change-labeling-on-forget-password-mechanism-or-should-we-pro

### Collections
- Create collections within collections
  - See https://trello.com/c/jkc7h9Uo/66-as-a-collection-owner-i-want-to-be-able-to-add-nested-collections-is-this-functionality-we-want-need
- Browse within collections (button)
  - TS:  We have browse and search capabilities in the Collection Show page:  http://curly.libraries.uc.edu:3001/collections/x633f100h
  - See https://trello.com/c/EYIat25H/65-as-a-collection-browser-i-want-to-be-able-view-a-collection-in-a-catalog-experience-with-facets-and-limits-is-this-important

### Permissions
- Rename "proxies" to "delegates"  
  - LN: - this has been posted to P.O.s in Trello - whether they might want to keep the new name since functionality is more limited.  Also whether they are ok with that more limited functionality.
  - See https://trello.com/c/K3ZGkyVR/57-as-a-submitter-i-am-satisfied-with-the-narrower-definition-and-new-name-of-proxy-in-scholar-3-i-do-not-need-the-broader-definiti
- Allow admins to change the owner of a work via GUI
  - See https://github.com/uclibs/scholar_uc/issues/1053
- Implement groups (groups in Sufia cannot currently be created by users)
  - See https://trello.com/c/09fW1GcR/67-as-a-repository-user-i-want-to-be-able-to-make-user-groups-for-managing-of-works-do-we-want-need-this

### Content
- Add external links to works
  - TS:  We have related URL in our metadata that might cover this
  - See https://trello.com/c/sOyNF8QN/23-as-a-product-owner-i-want-to-research-the-relationship-between-related-url-on-submission-form-ux-and-modeling-so-that-we-can-mak
- Seed content for test data
  - See https://github.com/uclibs/scholar_uc/issues/1054
- Limit maximum upload/download size to 3GB per file
  - https://github.com/uclibs/scholar_uc/issues/1055

### UI
- Refine the error/404/422 pages
  - See https://github.com/uclibs/scholar_uc/issues/1056
- Footer: add terms of use and non-discrimination links
  - See https://github.com/uclibs/scholar_uc/issues/1057
- Add "3.0 beta" tag
  - See https://github.com/uclibs/scholar_uc/issues/1058
- LN: Create new splash screen
  - See https://trello.com/c/yIeDKGVS/68-as-an-unauthenticated-user-what-should-the-splash-page-look-like
- LN: Make other changes to reflect our branding, perhaps carrying over some look and feel from Scholar 2.x.
  - See https://trello.com/c/O74I03uO/70-what-should-the-uc-branding-look-like-on-the-application-home-title-bars-and-footer

### Needed for deployment
- Modify cron jobs
  - See https://github.com/uclibs/scholar_uc/issues/1059
- Modify current deploy tasks
  - See https://github.com/uclibs/scholar_uc/issues/1060
- Modify scripts that start/check services
  - See https://github.com/uclibs/scholar_uc/issues/1061
- Set bamboo variables in our code
  - See https://github.com/uclibs/scholar_uc/issues/1062
- Date and time of last deploy displayed in the footer
  - See https://github.com/uclibs/scholar_uc/issues/1063

### Needed for production
- robots.txt file
  - See https://github.com/uclibs/scholar_uc/issues/1064
- Integrate Google Analytics
  - See https://github.com/uclibs/scholar_uc/issues/1065
- Move minter state file to safe location
  - See https://github.com/uclibs/scholar_uc/issues/1066
- Log error details and send notification
  - See https://github.com/uclibs/scholar_uc/issues/1067
- Set fedora timeout for larger files
  - See https://github.com/uclibs/scholar_uc/issues/1068

### Accessibility fixes
- Pages with PDFs include link to download Adobe Reader
  - See https://github.com/uclibs/scholar_uc/issues/1069
- Add legends to all fieldset tags
  - See https://github.com/uclibs/scholar_uc/issues/1070
- Add image alt text to thumbnails
  - See https://github.com/uclibs/scholar_uc/issues/1071

### Security
- Get Hailstorm to pass 
  -LN: or whatever tool may have replaced it at the time of moving to production
  - See https://github.com/uclibs/scholar_uc/issues/1072












