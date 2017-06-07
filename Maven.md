
1.  **clean** : supprime le repertoire target/ .

<pre>
$ mvn clean
...
[INFO] --- <b>maven-clean-plugin:2.5:clean</b> (default-clean) @ maven-demo ---
[INFO] Deleting .../target
[INFO] ...
</pre>

2. **compile** : Compile les sources du projet.
(utilisation du plugin _compiler_ du goal _compile_ )

<pre>
$ mvn compile
...
[INFO] --- <b>maven-compiler-plugin:3.1:compile</b> (default-compile) @ maven-demo ---
[INFO] Compiling 1 source file to .../target/classes
[INFO] ...
</pre>

3. **test** : Lance les tests unitaires
<pre>
$ mvn test
...
[INFO] --- <b>maven-compiler-plugin:3.1:testCompile</b> (default-testCompile) @ maven-demo ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to ..../target/test-classes
[INFO] 
[INFO] --- <b>maven-surefire-plugin:2.12.4:test</b> (default-test) @ maven-demo ---
[INFO] Surefire report directory: ..../target/surefire-reports
</pre>



4. **package** : Package le code compilé dans un format distribuable tel que JAR, WAR ou EAR
<pre>
$ mvn package
...
[INFO] --- <b>maven-jar-plugin:2.4:jar</b> (default-jar) @ maven-demo ---
[INFO] Building jar: .../target/maven-demo-1.0-SNAPSHOT.jar
[INFO] ...
</pre>

5. **install** : Installe le package dans le dépôt local, celui-ci pourra ainsi être utilisé comme dépendance par d'autres projets locaux.
<pre>
$ mvn install
...
[INFO] --- <b>maven-install-plugin:2.4:install</b> (default-install) @ maven-demo ---
[INFO] Installing .../target/maven-demo-1.0-SNAPSHOT.jar to .../.m2/repository/com/norsys/main/maven-demo/1.0-SNAPSHOT/maven-demo-1.0-SNAPSHOT.jar
[INFO] Installing .../maven-demo/pom.xml to .../.m2/repository/com/norsys/main/maven-demo/1.0-SNAPSHOT/maven-demo-1.0-SNAPSHOT.pom
[INFO] ...
</pre>




### Test : skip compile & skip tests

```sh
$ mvn package -Dmaven.test.skip=true
 ```
Skip les tests (sans les compiler)

<pre>
[INFO] ...
[INFO] --- <b>maven-compiler-plugin:3.1:testCompile</b> (default-testCompile) @ maven-demo ---
[INFO] Not compiling test sources
[INFO] 
[INFO] --- <b>maven-surefire-plugin:2.12.4:test</b> (default-test) @ maven-demo ---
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
[INFO] --- <b>maven-compiler-plugin:3.1:testCompile</b> (default-testCompile) @ maven-demo ---
[INFO] Changes detected - recompiling the module!
[INFO] Compiling 1 source file to .../target/test-classes
[INFO] 
[INFO] --- <b>maven-surefire-plugin:2.12.4:test</b> (default-test) @ maven-demo ---
[INFO] Tests are skipped.
[INFO] ...

</pre>