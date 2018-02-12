These tasks are usually performed on http://scholar-qa.uc.edu after a deployment.

### Users
* Administrator = admin@example.com
* Student Delegate = delegate@example.com
* Professor Nodeposits = nodeposits@example.com
* Professor Manydeposits = manydeposits@example.com

### Create Article
1. Log in as yourself
1. Create article with private access controls
1. Fill out all the metadata fields
1. Switch to the File tab
1. Add a PDF
1. Add a Word Doc (doc/docx)
1. Add an image
1. Verify it works as expected

### Edit Article
1. Edit the article
1. Change the PDF's visibility to private
1. Change the Word Doc's visibility to public
1. Change the image's visibility to private
1. Save the article
1. Click 'Update Manually' when prompted
1. Edit the article
1. Change article's overall visibility to public
1. Save the article
1. Click 'Yes please' when prompted.
1. Wait a moment for background workers to process
1. Refresh the page 
1. Verify all attached files' visibility changes to public
1. View the list of files at the bottom of the work view page
1. Remove the first file via the dropdown
1. Edit the article
1. Add to Collection
1. Add External Link
1. Update related Works
1. Save the article

### View Article
1. Verify all metadata displays correctly
1. Delete Work

### Batch Uploads
1. Navigate to Works > Batch Create
1. Add a couple files
1. Fill out all the metadata fields
1. Click Save
1. Verify the works were properly created

### Batch Edit (Dashboard)
1. Navigate to My Works.
1. Select Multiple works.
1. Select Edit Selected.
1. Change a metadata field.
1. Save.
1. Confirm change on all works.

### Create Collection and Share
1. Log in as yourself
1. Create a collection
1. Add a title, description, creator
1. Set access control to your institution
1. Create another collection
1. Add a title, description, creator
1. Set access control to public
1. Create another collection
1. Add a title, description, creator
1. Set access control to private
1. Add at least 10 items to each collections, a mix of your own content and others
1. Log out
1. Verify you can discover the publicly accessible but not the other two
1. Verify that the items are listed alphabetically.
1. Login as Professor Nodeposits
1. Verify you can discover the publicly accessible, the your institution but not the private
1. Log in as yourself
1. Verify you can discover all three
1. Navigate to one of your collections
1. Edit the access controls
1. Verify access controls
1. Delete several items from the collection
1. Delete a collection
1. Verify collection is not listed

### Profile Curation
1. Log in as yourself
1. Change your profile picture
1. Add a highlighted work to your profile
1. Remove the highlighted work from your profile

### Embargo
1.  Write up procedure

### DOI
1.  Create Work with a manual DOI.
1.  Change DOI and save work.

### Proxy
1. Add "Professor Manydeposits" as a proxy to your account
1. Log in as Professor Manydeposits
1. Add a work as Manydeposits
1. Make sure the Author field is listed as Manydeposits, Professor.
1. Add "Student Delegate" as a proxy to Professor Manydeposit's account
1. Log in as Student Delegate
1. As Student Delegate - Add work on behalf of Manydeposits
1. Log in as Manydeposits
1. Verify the work is listed under your works
1. Verify Manydeposits is listed as a contributor
1. Edit the work, add a file
1. Remove Student Delegate from your proxies
1. Log in as Student Delegate
1. Verify Student Delegate does not have access to Manydeposit's work (BUG #56)
1. Verify Student Delegate does not have access to your work (BUG #499)
1. Log in as yourself
1. Remove Professor Manydeposits from your proxies

### Transferring a Work
1. Go to the My Works page
1. Pick any work on this list and from the Select an Action dropdown select Transfer Ownership of Work
1. Search for Manydeposits 
1. Add a comment 
1. Click Transfer and then click okay when prompted
1. Log in as Manydeposits
1. Go to Dashboard > Transfer
1. Accept the transfer, keeping yourself as an editor
1. Verify the Manydeposits now owns the work
1. Verify that you still have edit access to the work

### Collaborate on Private Work
1. Log in as Professor Manydeposits
1. Create a private work with many files attached
1. Add Professor Nodeposits as an editor
1. Log in as Professor Nodeposits
1. Navigate to the work just created
1. Edit metadata
1. Replace an existing file
1. Add relationships

### Administrative Actions
1. Log in as the Administrator account
1. Verify you see an edit button on results in the index view
1. Choose a work to edit that is not your own
1. Edit description of that work
1. Verify the edits persist
1. Change the access control settings to private
1. Verify you can still access a private item
1. Edit the item/change the access control settings back
1. Add yourself (not repo manager, but your acct) as an editor to work
1. Log in as yourself
1. Navigate to the item in link 14
1. Verify you can access/edit the item
1. Log in as Repository Manager
1. Navigate to a collection that is not owned by you
1. Edit the collection description and access control settings
1. Verify the edits persist
1. Navigate to a work that is not owned by Repository Manager
1. Add a new file
1. Delete a previous file
1. Verify changes persist

### Search and Discovery
1. Test next and previous page buttons in search results
1. Verify works and collections that are open access are discoverable via search and browse while logged out
1. Verify works and collections that are not your own "University of Cincinnati" are discoverable via search and browse while logged in.
1. Verify works and collections that have "University of Cincinnati" access rights are NOT discoverable via search or browse while logged out.
1. Verify that works and collections that are not your own, but are marked as private are not discoverable via search or browse when you are logged in
1. Verify that works and collections that are marked as private are not discoverable via search or browse when you are logged out.
1. Verify that profile sections do not show up in search results
1. Run a search that returns more than 1 work. Verify that selecting a facet does not cause your initial search to be lost. (Do this both logged in and logged out)
1. Browse by Works and change the sort option to something other than relevance. Verify that the sort option is retained when you page forward or back. (Do this both logged in and logged out)

### Design and Layout
1. Check for changes in the UC (black) menu bar
1. Re-size browser window to test responsiveness
1. Test different browsers and platforms (Chrome, Firefox, IE, Android, iOS, etc.)
