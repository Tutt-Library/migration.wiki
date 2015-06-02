## Installing Islandora and Fedora on CentOS

1.  Created a new `repouser` account. 
1.  Installed OpenJDK7
1.  Installed MySQL following these [direction](http://serverlab.org/view/8/How-to-install-latest-mysql-5.6-on-CentOS7). We then answered followed these 
    [directions](http://www.rackspace.com/knowledge_center/article/installing-mysql-server-on-centos) from Rackspace to setup, making sure to answer 
    prompts for a production instance of MySQL.
1.  Added Fedora database information as per these [directions](https://wiki.duraspace.org/display/ISLANDORA714/Setting+up+a+MySQL+Database+for+Fedora). We grant access `repouser` with a database name of **fedora3**
1.  Log in as `repouser` for the rest of the directions unless  
1.  Download Fedora 3.8 jar from Sourceforge
1.  Here is a copy of our current install.properties file we generated from our prompts:

#Install Options
#Tue Jun 02 11:19:23 MDT 2015
keystore.file=included
ri.enabled=true
messaging.enabled=true
apia.auth.required=false
database.jdbcDriverClass=com.mysql.jdbc.Driver
upstream.auth.enabled=false
tomcat.ssl.port=8443
ssl.available=true
database.jdbcURL=jdbc\:mysql\://localhost/fedora3?useUnicode\=true&amp;characterEncoding\=UTF-8&amp;autoReconnect\=true
messaging.uri=vm\:(broker\:(tcp\://localhost\:61616))
database.password=Chasrocks\!
database.mysql.driver=included
database.username=repouser
fesl.authz.enabled=false
tomcat.shutdown.port=8005
deploy.local.services=true
xacml.enabled=false
database.mysql.jdbcDriverClass=com.mysql.jdbc.Driver
tomcat.http.port=8080
fedora.serverHost=localhost

1.  Open up the firewall for port 8080, see [this](http://wiki.centos.org/HowTos/Network/IPTables)
