Création du projet : 

```sh
$ mvn archetype:generate \
-DgroupId=com.norsys.main \
-DartifactId=maven-demo \
-DarchetypeArtifactId=maven-archetype-quickstart \
-DinteractiveMode=false
```

pour le compiler : 
```sh
mvn clean install
```

pour le lancer : 

```sh
java -cp target/maven-demo-1.0-SNAPSHOT.jar com.norsys.main.App
```

* clean : supprime le repertoire target/
* compile : compile les sources du projet



