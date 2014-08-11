
```xml
<param name="fedoraServerPort" value="8080">
  <comment>Defines the port number on which the Fedora server runs;
	default is 8080.</comment>
</param>

<param name="fedoraRedirectPort" value="8443">
  <comment>Defines the redirect port of the Fedora sever; default is 8443.</comment>
</param>

<param name="httpClientMaxConnectionsPerHost" value="5">
  <comment>Maximum number of Fedora http client connections allowed to a given host.</comment>
</param>

<param name="datastreamContentDispositionInlineEnabled" value="true">
  <comment>determines if a content-disposition header specifying &quot;inline&quot; and
	a filename is added to the response for the REST API getDatastreamDissemination
	when no query parameter of download=true is specified.  Browser support for
	recognising a filename in case of &quot;inline&quot; content disposition is patchy,
	so you may wish to disable the content disposition header in this case and only
	have it provided when download=true is specified, in which case the content disposition
	of &quot;attachment&quot; will be used; which is generally supported.</comment>
</param>

<param name="fedoraAppServerContext" value="fedora">
  <comment>Defines the context name for the Fedora server within the
	application server. If set to eg &quot;myfedora&quot; the URL for Fedora will result
	in http[s]://fedoraServerHost[:fedoraServerPort]/myfedora.</comment>
</param>

<param name="fedoraShutdownPort" value="8005">
  <comment>Defines the port number used to shutdown the Fedora sever;
	default is 8005.</comment>
</param>

<param name="httpClientSocketTimeoutSecs" value="120">
  <comment>Number of seconds Fedora http client will wait for data coming across an
	established http connection.</comment>
</param>

<param name="fedoraServerHost" value="localhost">
  <comment>Defines the host name for the Fedora server, as seen from the
	outside world.</comment>
</param>

<param name="httpClientUserAgent" value="Fedora">
  <comment>The value to be set for the User-Agent HTTP request header.</comment>
</param>

<param name="httpClientMaxTotalConnections" value="5">
  <comment>Maximum number of total Fedora http client connections allowed at once.</comment>
</param>

<param name="repositoryName" value="Fedora Repository">
  <comment>Defines a human readable name for the Fedora server; default is
  Fedora Repository.</comment>
</param>

<param name="adminEmailList" value="bob@example.org sally@example.org">
  <comment>Defines one or more email addresses for server administrators;
  list is space delimited.</comment>
</param>

------------------------------------------------------

<module role="org.fcrepo.server.security.Authorization" class="org.fcrepo.server.security.DefaultAuthorization">

  <comment>Builds and manages Fedora's authorization structure.</comment>

  <param name="REPOSITORY-POLICY-GUITOOL-POLICIES-DIRECTORY" value="data/fedora-xacml-policies/repository-policies-generated-by-policyguitool" isFilePath="true">
    <comment>This parameter is for future use.</comment>
  </param>

  <param name="POLICY-SCHEMA-PATH" value="xsd/cs-xacml-schema-policy-01.xsd"/>

  <param name="ENFORCE-MODE" value="permit-all-requests"/>

  <param name="VALIDATE-OBJECT-POLICIES-FROM-DATASTREAM" value="false"/>

  <param name="XACML-COMBINING-ALGORITHM" value="com.sun.xacml.combine.OrderedDenyOverridesPolicyAlg"/>

  <param name="VALIDATE-OBJECT-POLICIES-FROM-FILE" value="false"/>

  <param name="VALIDATE-REPOSITORY-POLICIES" value="true"/>

  <param name="REPOSITORY-POLICIES-DIRECTORY" value="data/fedora-xacml-policies/repository-policies" isFilePath="true"/>

</module>

---------------------------------------------

<module role="org.fcrepo.server.security.BackendSecurity" class="org.fcrepo.server.security.DefaultBackendSecurity">

  <comment>Description: Interface to the backend service security
    configuration. This module initializes backend service security
    information in the server by parsing the beSecurity configuration file.
    This file is located in the distribution in
    $FEDORA_HOME/dist/server/config/beSecurity.xml. The configuration file
    is read once at server startup.</comment>

</module>

--------------------------------------------------

<param name="pidNamespace" value="changeme">
  <comment>This is the namespace id for pids of newly-created objects.
    This should be unique for a repository. It can be from 1 to 17
    characters, and may only contain A-Z, a-z, 0-9, &apos;.&apos;, or &apos;-&apos; (dash).</comment>
</param>

<param name="checksumAlgorithm" value="MD5">
  <comment>Specifies which checksumming algorithm is to be used when
  automatically computing checksums as specified by the above
  parameter. Valid values are: MD5  SHA-1  SHA-256  SHA-384  SHA-512.</comment>
</param>

<param name="autoChecksum" value="false">
  <comment>Controls whether a checksum is automatically computed for
  every datastream as the datastream is added to the repository. This
  will allow the integrity of datastream contents to be periodically
  checked to insure the object is not corrupted.</comment>
</param>

<param name="maxResults" value="100">
  <comment>(required, must be &gt; 0)
        The maximum number of records to
        return as the result of a search. Even if a client requests more
        results at a time, this is the cutoff value.</comment>
</param>

--------------------------------------

<module role="org.fcrepo.oai.OAIProvider" class="org.fcrepo.server.oai.FedoraOAIProviderModule">

  <comment>Description: Exposes the repository for OAI harvesters.</comment>

  <param name="maxRecords" value="100"/>

  <param name="friends" value="http://arXiv.org/oai2 http://memory.loc.gov/cgi-bin/oai2_0"/>

  <param name="adminEmails" value="oai-admin@example.org bob@example.org"/>

  <param name="repositoryDomainName" value="example.org"/>

  <param name="maxHeaders" value="100"/>

  <param name="repositoryName" value="Your Fedora Repository Name Here"/>

</module>

-----------------------------------------

<datastore id="localMySQLPool">
  <comment>MySQL database on localhost with db name of fedora3. Each
             connection pool instance has several configuration parameter that
             can be used to tune the options for the connection pool. It is
             recommended that you not change the default values unless you are
             trying to address a specific performance issue. For additional
             information regarding connection pool options, refer to the Apache
             Commons Pool API documentation at
             http://jakarta.apache.org/commons/pool/apidocs/index.html.</comment>

  <param name="dbUsername" value="fedoraAdmin">
    <comment>The database user name.</comment>
  </param>

  <param name="dbPassword" value="Aj-ddi3tRGwlMDxs">
    <comment>The database password.</comment>
  </param>

  <param name="jdbcURL" value="jdbc:mysql://ucdbqil6.private/fedora3?useUnicode=true&amp;amp;characterEncoding=UTF-8&amp;amp;autoReconnect=true">
    <comment>The JDBC connection URL.</comment>
  </param>

</datastore>
```