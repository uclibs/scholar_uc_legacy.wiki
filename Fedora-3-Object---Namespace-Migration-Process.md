1. Backup Fedora Repository data folders
	1. Location of data:  /fedora/default/data

1. Remove Fedora Policies
	1. fedora.fcfg
		1.  <param name="ENFORCE-MODE" value="enforce-policies"/>
                1.  The "ENFORCE-MODE" parameter can contain one of three values, with the following meanings:
                 1. enforce-policies - enable XACML enforcement to determine whether a request is permitted or denied
      1. permit-all-requests – disable XACML enforcement; PERMIT every request by default
      1. deny-all-requests -  disable XACML enforcement; DENY every request by default

1. Export all of the FOXML files for all of the objects in the Fedora 3 repository
   	./fedora-export.sh localhost:8080 fedoraAdmin fedoraAdmin DMO info:fedora/fedora-system:FOXML-1.1 archive /tmp/fedoradump http	
1. Rename all of the files to the new namespace
	find . -name *old_namespace* | sed -e "p;s/old_namespace/new_namespace/" | xargs -n2 mv

1. Run a Find and Replace Script on all of the FOXML files
	Generate change.sh
		grep -rl old_namespace * > change.sh

	Edit change.sh to include sed
		sed -i.bak 's/old_namespace/new_namespace/g'  ^
	
	Execute change.sh

	Remove .bak files
	
1.  Run a Find and Replace on all of the HEX content in the FOXML files
  	Copy content out of data stream.
	https://www.base64decode.org/
	Replace old_namespace string with new_namespace string
	https://www.base64encode.org/
	Copy back into FOXML file

1.  Delete Checksum DIGEST from FOXML files
	<foxml:contentDigest TYPE="SHA-256" DIGEST="d16a3953a577d8e27c4aa94f6f98d85c3dbfe0a60652498e637708ddbfe2c01a"/>

1.  Ingest all of the FOXML files for all of the new objects in the Fedora 3 repository
	./fedora-ingest.sh f /tmp/fedoradump/sufia_rx913q47f.xml.xmlinfo:fedora/fedora-system:FOXML-1.1 localhost:8080 fedoraAdmin fedoraAdmin http

1.  Delete all of objects with the old namespace
	find . -type f -name "*old_namespace" -exec rm -rf {} \;

1.  Rebuild Fedora
	/fedora/data/server/bin/fedora-rebuild.sh
		Resource Index
		MySQL
	Tomcat must be stopped.
	If you are using jetty for fedora you will have problems with CATALINA_HOME.  There is a entry in hydra-tech about this: https://groups.google.com/forum/#!searchin/hydra-tech/let$20FEDORA_HOME$20point$20to$20the$20Fedora$20installation$20that$20was$20created$20from$20the$20installer/hydra-tech/DSEEu-EEHNQ/lziFZZpBi4QJ

1.  Rake SOLR: Reindex
	rake sold:reindex inside of your application

1.  Re-pply Fedora Policies
	fedora.fcfg
		enforce_policies

1.  Modify Application Code to use new namespace.
	config/initializers/sufia.rb
