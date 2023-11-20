```sh
mvn dependency:purge-local-repository
```

```sh
mvn enforcer:help -Ddetail
mvn enforcer:help -Ddetail -Dgoal=enforce
```

```sh
mvn help:describe -Dcmd=install
mvn help:describe -Dcmd=help:describe
mvn help:describe -Dplugin=org.apache.maven.plugins:maven-help-plugin
mvn help:describe -DgroupId=org.apache.maven.plugins -DartifactId=maven-help-plugin

mvn help:evaluate -Dexpression=project.modules

mvn help:help -Ddetail=true
```

```sh
mvn validate -Dmaven.plugin.validation=verbose
```

```sh
mvn versions:display-plugin-updates --non-recursive
```

https://svn.apache.org/viewvc/maven/maven-3/trunk/pom.xml?view=markup
https://svn.apache.org/viewvc/maven/plugins/trunk/pom.xml?view=markup