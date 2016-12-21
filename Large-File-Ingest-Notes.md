# Woodman Large File Ingest Notes

## Overview
* move files to fedora server
* come up with way to kick off 
* ftp file to fedora production

## Process
* ssh to production fedora	 
    *    sudo su – tomcat (become tomcat user- note spaces before and after tomcata)
    *    cd-  /mnt/hydra/staging
    *    (upload is temp) 
    *    (data is where things permanantely stored)
    *    (logs, tomcat-logs can get pbig)
    *    (staging- used for bagging)
* sftp _useraccount_ liblunap1.private- sftp to luna server
* cd /mnt/isilon/scholar@uc/woodman/SCHOLAR_UPLOADS/
* get filename (no autocomplete)
* exit SFTP
* login as repo manager
* cd /mnt/hydra/staging/tempfile
* Make Dummy file small, but same name
* Command: echo "test" _dummy file name_
* Select dummy file from local
* Attach file to work
* Then to to file show page
* (As tomcat user)Go to console, run Glen’s script with parameters on one line
    * (Script Location: Git (scholar-fedora-ingest)or on server under tmp directory)
* Move to server: 
    * on Git, 
    * go to raw , 
    * copy- wget  
    * paste in raw script
* ./ingest-file.sh (Change script  to executable (.sh))
* (Notes-Glenn’s Script- Parameters are:)
    * sufia PID, (have sufia in front of it)
    * Filename (same as dummy)
    * Mime-type: (for mov files video/quicktime) for (mp4 video/mp4)
    * Fedora user/password
* Enter (deletes file attached and replaces with local file)
* Should see messages “delete datastream”… “creating new content stream”
* (Go to production web server, change to curate…) 
    * Command: sudo  su –curate
    * cd curate_uc
* (Enter export PATH to gem)
* export **PATH=$PATH:srv/apps/.gem/ruby/2.1.0/bin**
* Bundle exec rails c production
* (find file) GenericFIle.find(‘PID’)
* (next steps in rails console to update characterization)
* work=find.Video (sufia: PID)
* Change file owner from repo manager:
    **file.owner=(owner email address)**
* file.to_solr _(inscript now?)_
    * Characterize:
    **Sufia.queue.push(CharcterizeJob.new(‘sufia.PID’))**
     _(background job spawned)_
* on download, will see blank screen as file is moved to fedora to web server
* (on luna server to compare with characterization)
    * shasum –a 256 ‘filename ‘ 
    or  md5




