Création du projet : 

```sh
$ mvn archetype:generate \
-DgroupId=com.norsys.main \
-DartifactId=maven-demo \
-DarchetypeArtifactId=maven-archetype-quickstart \
-DinteractiveMode=false
```

pour le "compiler" : 
```sh
mvn clean install
```
* **clean** : supprime le repertoire target/ .

http://maven-guide-fr.erwan-alliaume.com/maven-guide-fr/site/reference/lifecycle.html#lifecycle-sect-clean

<pre>
[INFO] ...
[INFO] --- <b>maven-clean-plugin:2.5:clean</b> (default-clean) @ maven-demo ---
[INFO] Deleting /home/frederic/boulot/maven-demo/target
[INFO] ...
</pre>

* **compile** : compile les sources du projet.
(utilisation du plugin _compiler_ du goal _compile_ )
```sh
$ mvn compile
...
<pre>
[INFO]
[INFO] --- <b>maven-compiler-plugin:3.1:compile</b> (default-compile) @ maven-demo ---
[INFO] Compiling 1 source file to /home/frederic/boulot/maven-demo/target/classes
</pre>

* **package** : assemble le code compilé en un livrable (archives Jar, War, Ear...)
```sh
$ mvn package
```
<pre>
[INFO]
[INFO] --- <b>maven-jar-plugin:2.4:jar</b> (default-jar) @ maven-demo ---
[INFO] Building jar: /home/frederic/boulot/maven-demo/target/maven-demo-1.0-SNAPSHOT.jar
[INFO]
</pre>

* **install** : Installe le package en local (dans le m2) sur la machine pour pouvoir être réutilisé comme dépendance.
```sh
$ mvn install
...
<pre>
[INFO] --- <b>maven-install-plugin:2.4:install</b> (default-install) @ maven-demo ---
[INFO] Installing /home/frederic/boulot/maven-demo/target/maven-demo-1.0-SNAPSHOT.jar to /home/frederic/.m2/repository/com/norsys/main/maven-demo/1.0-SNAPSHOT/maven-demo-1.0-SNAPSHOT.jar
[INFO] Installing /home/frederic/boulot/maven-demo/pom.xml to /home/frederic/.m2/repository/com/norsys/main/maven-demo/1.0-SNAPSHOT/maven-demo-1.0-SNAPSHOT.pom
</pre>


pour le lancer : 
```sh
java -cp target/maven-demo-1.0-SNAPSHOT.jar com.norsys.main.App
```