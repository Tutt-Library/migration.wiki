## Installing Islandora and Fedora on CentOS

1.  Created a new `repouser` account. 
1.  Installed OpenJDK7
1.  Installed MySQL following these [direction](http://serverlab.org/view/8/How-to-install-latest-mysql-5.6-on-CentOS7). We then answered followed these 
    [directions](http://www.rackspace.com/knowledge_center/article/installing-mysql-server-on-centos) from Rackspace to setup, making sure to answer 
    prompts for a production instance of MySQL.
1.  Added Fedora database information as per these [directions](https://wiki.duraspace.org/display/ISLANDORA714/Setting+up+a+MySQL+Database+for+Fedora). We grant access `repouser` with a database name of **fedora**
    
