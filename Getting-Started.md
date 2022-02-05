Before doing anything, be sure IC is been installed on your server, and link it using a dependency manager to your project:

> The VERSION can be found as the [latest release tag](https://github.com/SkyCraft78/ItemCreator/releases/latest).

## Maven

Repository:

```maven
	<repositories>
                ...
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
                ...
	</repositories>
```

Dependency:

```maven
	<dependency>
            ...
	    <groupId>com.github.SkyCraft78</groupId>
	    <artifactId>ItemCreator</artifactId>
	    <version>VERSION</version>
            ...
	</dependency>
```

## Gradle

Repository:

```gradle
repositories {
    ...
    maven { url 'https://jitpack.io' }
    ...
}
```

Dependency:

```gradle
dependencies {
    ...
    implementation 'com.github.SkyCraft78:ItemCreator:VERSION'
    ...
}
```