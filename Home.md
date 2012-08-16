Sushi
=====

Sushi is a collection of general purpose Code like Apache Commons. A good part of it is for scripting tasks like copying file or set sets where others would prefer scripting languages or Ant. Another part is a file system abstraction with ssh, svn and webdav support. In general, I add code here if it does not fit into a more specific library.

Note that Sushi releases are not necessarily backward compatible. In particular, if i find a better - but incompatible - api for a given task, I'll change the api. Because I don't want to keep old apis just for compatiblity and I don't want to have multiple alternative api's if I have a clear preference.


* [Maven Site](http://beezle.sf.net/sushi/site)
* [Tests](https://github.com/mlhartme/sushi/wiki/Tests)

Prerequisites
-------------

* Linux or Mac OS (Windows might do, but it's untested)
* Java 7
* if you want to build Sushi: Maven 3

Usage
-----

Sushi is available from Maven Central. To use it in a Maven project, add this dependency:

    <dependency>
      <groupId>net.sf.beezle.sushi</groupId>
      <artifactId>sushi</artifactId>
      <version>3.0.0</version>
    </dependency>

Optional Dependencies
---------------------

Sushi itself has several transitive dependencies that are marked optional because not everybody needs them. You have to add them to your project if you want to use the respective sushi feature:

For SshNodes:

      <dependency>
        <groupId>com.jcraft</groupId>
        <artifactId>jsch</artifactId>
        <version>0.1.48</version>
      </dependency>

For WebdavNodes:

    <dependency>
      <groupId>org.apache.httpcomponents</groupId>
      <artifactId>httpcore</artifactId>
      <version>4.0.1</version>
    </dependency>

For SvnNodes:

    <dependency>
      <groupId>org.tmatesoft.svnkit</groupId>
      <artifactId>svnkit</artifactId>
      <version>1.7.4-v1</version>
    </dependency>