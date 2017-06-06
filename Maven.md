
1.  **clean** : supprime le repertoire target/ .
```sh
$ mvn clean
```
<pre>
[INFO] ...
[INFO] --- <b>maven-clean-plugin:2.5:clean</b> (default-clean) @ maven-demo ---
[INFO] Deleting /home/frederic/boulot/maven-demo/target
[INFO] ...
</pre>



2. **compile** : compile les sources du projet.
(utilisation du plugin _compiler_ du goal _compile_ )

```sh
$ mvn compile
```
<pre>
[INFO] ...
[INFO] --- <b>maven-compiler-plugin:3.1:compile</b> (default-compile) @ maven-demo ---
[INFO] Compiling 1 source file to /home/frederic/boulot/maven-demo/target/classes
[INFO] ...
</pre>

3. ** test** : Lance les tests unitaires
```sh
$ mvn test
```
<pre>
[INFO] --- <b>maven-compiler-plugin:3.1:testCompile</b> (default-testCompile) @ maven-demo ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to ..../target/test-classes
[INFO] 
[INFO] --- <b>maven-surefire-plugin:2.12.4:test</b> (default-test) @ maven-demo ---
[INFO] Surefire report directory: ..../target/surefire-reports
</pre>



4. **package** : assemble le code compilé en un livrable (archives Jar, War, Ear...)
```sh
$ mvn package
```
<pre>
<small>[INFO] ...
[INFO] --- <b>maven-jar-plugin:2.4:jar</b> (default-jar) @ maven-demo ---
[INFO] Building jar: .../target/maven-demo-1.0-SNAPSHOT.jar
[INFO] ...
</small>
</pre>

5. **install** : Installe le package en local (dans le m2) sur la machine pour pouvoir être réutilisé comme dépendance.
```sh
$ mvn install
```
<pre>
[INFO] ...
[INFO] --- <b>maven-install-plugin:2.4:install</b> (default-install) @ maven-demo ---
[INFO] Installing /home/frederic/boulot/maven-demo/target/maven-demo-1.0-SNAPSHOT.jar to /home/frederic/.m2/repository/com/norsys/main/maven-demo/1.0-SNAPSHOT/maven-demo-1.0-SNAPSHOT.jar
[INFO] Installing /home/frederic/boulot/maven-demo/pom.xml to /home/frederic/.m2/repository/com/norsys/main/maven-demo/1.0-SNAPSHOT/maven-demo-1.0-SNAPSHOT.pom
[INFO] ...
</pre>




### Test : skip compile & skip tests

```sh
$ mvn package -Dmaven.test.skip=true
 ```
Skip les tests (sans les compiler)

<pre>
[INFO] ...
[INFO] --- maven-compiler-plugin:3.1:testCompile (default-testCompile) @ maven-demo ---
[INFO] Not compiling test sources
[INFO] 
[INFO] --- maven-surefire-plugin:2.12.4:test (default-test) @ maven-demo ---
[INFO] Tests are skipped.
[INFO] ...
</pre>


### Test : compile & skip tests
```sh
$ mvn package -DskipTests
```
Skip les tests (en les compilant)

<pre>
[INFO] ... 
[INFO] --- maven-compiler-plugin:3.1:testCompile (default-testCompile) @ maven-demo ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to /home/fred/boulot/maven-demo/target/test-classes
[INFO] 
[INFO] --- maven-surefire-plugin:2.12.4:test (default-test) @ maven-demo ---
[INFO] Tests are skipped.
[INFO] ...

</pre>