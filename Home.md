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

* **clean** : supprime le repertoire target/ .

```sh
[INFO]
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-demo ---
[INFO]
```

* **compile** : compile les sources du projet.
```sh
[INFO]
[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ maven-demo ---
[INFO]
```
* **package** : assemble le code compilé en un livrable (archives Jar, War, Ear...)
```sh
[INFO]
[INFO] --- **maven-jar-plugin:2.4:jar (default-jar) @ maven-demo ---**
[INFO] Building jar: /home/frederic/boulot/maven-demo/target/maven-demo-1.0-SNAPSHOT.jar
[INFO]
```

* **install** : Installe le package en local sur la machine pour pouvoir être réutilisé comme dépendance.


