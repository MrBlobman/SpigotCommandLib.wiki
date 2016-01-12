### How to get the project.
**Option 1:** Download the latest release from [Spigot](https://www.spigotmc.org/resources/spigotcommandlib.16528/)
and include it in your project.

**Option 2:** Clone the project and install it into your local maven repository.

1. `git clone https://github.com/MrBlobman/SpigotCommandLib.git`
2. `cd SpigotCommandLib`
3. `./gradlew publishToMavenLocal`  
   This step requires that you have 2 environment variables set:   
   * _JAVA_HOME_: includes the path to a java 8 jdk  
   * _JAVA7_HOME_: includes the path to a java 7 jdk

   The reason for this is that lambda expressions were used and we want to convert the project to
a java 7 compatible version. If you are using the library in a java 8 project and you want to build
it with java 8 you can remove the retrolambda plugin from the build.gradle.
4. Depend on the project in your plugin by adding the library in your build.gradle or pom file and shading
it into your jar.

build.gradle:
```gradle
repositories {
    mavenLocal()
}
configurations {
    shade
    shade.transitive = false
    compile.extendsFrom(shade)
}
dependencies {
    shade group: 'io.github.mrblobman', name: 'SpigotCommandLib', version: '1.2'
}
jar {
    from configurations.shade.collect { it.isDirectory() ? it : zipTree(it) }
}
```