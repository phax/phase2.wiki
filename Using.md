## Maven usage

Note: `x.y.z` always denotes the version you need. See [[Home]] for the most current version.

Add the following to your `pom.xml` to use this artifact:

```xml
<dependency>
  <groupId>com.helger.phase2</groupId>
  <artifactId>phase2-lib</artifactId>
  <version>x.y.z</version>
</dependency>
```

For the MongoDB partnership factory, add the following to your `pom.xml`:

```xml
<dependency>
  <groupId>com.helger.phase2</groupId>
  <artifactId>phase2-partnership-mongodb</artifactId>
  <version>x.y.z</version>
</dependency>
```

For the receive servlet, add the following to your `pom.xml`:

```xml
<dependency>
  <groupId>com.helger.phase2</groupId>
  <artifactId>phase2-servlet</artifactId>
  <version>x.y.z</version>
</dependency>
```

For the standalone socket server, add the following to your `pom.xml`:

```xml
<dependency>
  <groupId>com.helger.phase2</groupId>
  <artifactId>phase2-server</artifactId>
  <version>x.y.z</version>
</dependency>
```

* Note: prior to v6.0.0 the Maven groupId was `com.helger.as2`.
* Note: prior to v4.6.0 the Maven groupId was `com.helger`.

### Usage as Maven BOM

Alternatively you can import the BOM (Bill of Materials) to manage the versions of all phase2 artefacts in one place. Please note, that this only works inside the `<dependencyManagement>` part of your `pom.xml`:

```xml
  <dependencyManagement>
    <dependencies>
...
      <dependency>
        <groupId>com.helger.phase2</groupId>
        <artifactId>phase2-bom</artifactId>
        <version>x.y.z</version>
        <type>pom</type>
        <scope>import</scope>
      </dependency>
...
    </dependencies>
  </dependencyManagement>
```

Afterwards the phase2 dependencies can be declared without a version:

```xml
<dependency>
  <groupId>com.helger.phase2</groupId>
  <artifactId>phase2-lib</artifactId>
</dependency>
```

* Note: `phase2-bom` is available since v6.3.2. Prior to v6.3.2 the `phase2-parent-pom` artefact had to be used as the BOM.

* Note: prior to v6.0.0 the Maven groupId was `com.helger.as2`.
* Note: prior to v4.6.0 the Maven groupId was `com.helger`.
