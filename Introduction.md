# Adding MCUtils to your project

In order to use this API, you need to add it as a dependency or a soft dependency, depending on how you use it.

If your plugin requires MCUtils to run, add it as a dependency to your `plugin.yml`, this will require MCUtils to be enabled before your plugin enables:

`depend: [MCUtils]`

If your plugin can run without MCUtils, add it as a soft dependency to your `plugin.yml`, this will make your plugin load after MCUtils if present:

`softdepend: [MCUtils]`

## Integrating with Maven:

```xml
<repository>
    <id>mcutils</id>
    <url>https://github.com/xDec0de/MCUtils/tree/mvn-repo/es/xdec0de/MCUtils</url>
</repository>
```

```xml
<dependency>
    <groupId>es.xdec0de</groupId>
    <artifactId>MCUtils</artifactId>
    <version>1.0.0</version>
    <scope>provided</scope>
</dependency>
```

After adding MCUtils with maven, you might need to update / reload your project, then you should be able to import `es.xdec0de.mcutils.MCUtils`.