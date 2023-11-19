```sh
mvn help:describe -Dcmd=install
mvn help:describe -Dcmd=help:describe
mvn help:describe -Dplugin=org.apache.maven.plugins:maven-help-plugin
mvn help:describe -DgroupId=org.apache.maven.plugins -DartifactId=maven-help-plugin

mvn help:evaluate -Dexpression=project.modules

mvn help:help -Ddetail=true
```

```
mvn versions:display-plugin-updates --non-recursive
```