# Overview

### Goal
The UpToDate Project makes it very easy to push new versions of your software to all installed machines.
All you need is a special file called the "configuration", which the framework checks against for possible updates. This
file should be available on the web for download, and load its content into the framework.

### Features
Whenever you wish to release an update, all you need is publish a new version of the configuration and the job will be done by itself. It will pull all dependencies from the locations declared in the configuration and download them into the file location declared in the configuration.

As an extra layer of security, the framework has the ability to sign dependency files and put the signature into the configuration. Upon download, it will check against your public key if the file is correctly signed and reject the download otherwise.

Signing is very simple, when creating a new configuration in code (using the `Configuration` class) you can provide 
your private key; it'll do the rest itself.

<br>

> &star; **Note:** Although signing is completely optional, we strongly recommend to do it, should your server ever be compromised. 

<br>

When your download is complete (or even when you didn't do any updates at all) you can *dynamically* load the files listed in the configuration onto the Java Module System and will be readily be available to the rest of the application. (Please refer to Java 9's [`ModuleLayer`](https://docs.oracle.com/javase/9/docs/api/java/lang/ModuleLayer.html) for more details).

<br>

> &star; **Note:** This process uses standard open API, and doesn't depend on class loading implementations or reflection.

<br>

As a side feature you can run your application in single-instance mode. Think of your favorite text editor; double clicking a file when the editor is already running will just hand over that file to running instance.
Using `SingleInstanceManager` operates exactly the same; if invoked on the first instance it will set up listeners. When you try to start it again these listeners will be notified and its command-line arguments wee be passed over.

### Lifecycle

While grasping how everything comes together might be complex at first, it is its powerful flexibility that really counts. Once you understand the lifecycle, it should be pretty straightforward.

Your application will consist of 2 parts, the *bootstrap application* and the *business application*.
The bootstrap is where you generally do the update/launch logic. The business application is the regular application you want to distribute.

There are 2 ways to start the bootstrap:

* **Standard Mode:**
  Run your own main method and use UpToDate as a regular dependency.

* **Delegate mode:**
  Run UpToDate's main method from `uptodate.UpToDate` and it will forward the process to a registered delegate. Continue use this framework as a regular dependency as in standard mode. This mechanism allows you to easily update your bootstrap by simply adding a newer delegate to the module-path.

Once your bootstrap application is running (in either mode) you will normally do some setups of your choice and then load a configuration from a location of your choice. Once the configuration is loaded there are 3 paths to continue:

* **Update:** Using the configuration, the framework will locate your local files and check if they are synchronized by comparing the checksum of the file with the one declared in the config. In the event the system detects that updates should be performed it will download *only the files that requires an update*. You can also provide a public key and all downloads will be verified against the signature declared in the config.<br><br>You can optionally monitor the download progress by providing an `UpdateHandler`. By default all progress will be reported in the console.

  > &star; **Note:** Showing the download progress in the console uses the backspace character `\b` which not might work as desired in your IDE's console. It should work in any terminal application, though.

* **Launch:** Using your already running bootstrap application, dynamically load your business application onto the running VM using Java 9's [`ModuleLayer`](https://docs.oracle.com/javase/9/docs/api/java/lang/ModuleLayer.html). This is effectively the handover from the bootstrap to your regular application.<br><br>Since there might be many versions of your application in the module-path, and as you might want to start it in any possible way -- which is outside the scope of this framework -- you must provide a `LaunchHandler` which is created in the boot layer, accepts the newly-created `ModuleLayer` and starts your application. There is no default behavior, so failing to provide a handler will fail the launch.

* **Update to Temp Directory:** While some applications may want to always run the newest version and may check for updates *before* the launch, some applications might make it completely user-feedback based. You may first launch your app before any update check, silently check if updates are available and tell the user that updates are available. The user may opt to update it now, but be aware that you cannot ***replace*** your old files as the JVM locks them upon launching onto the new layer. You might of-course create new files, but you will have to control the deletions of the old files yourself.<br><br>The framework gives a nice alternative: Namely, download all new files to a predefined directory, restart the whole application and finalize the update in the bootstrap upon restart by calling `UpToDate::finalizeUpdate`, then launch the newest version.




# Example

### Example Configuration

Here's an example of a perfectly valid configuration with dummy URLs and locations; comments inline:

```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>

<!-- Generated by UpToDate Project. Licensed under Apache Software License 2.0 -->
<!-- Above comment gets added on Configuration::write -->
<!-- Timestamp is just for reference purposes ("Last updated: 2 weeks ago") -->
<configuration timestamp="2018-01-16T17:07:14.598Z">

	<!-- Both base uri and path are optional, but every lib will have to list absolute locations if missing -->
	<base uri="https://google.com/mail/" path="${app.lib}" />

	<!-- Default handlers, will use highest Service::version() of not passed; fails if no launch handler found -->
	<handler update="com.example.${update.handler.class}" launch="com.example.MyLaunchHandler"/>
	
	<!-- Properties can be injected in paths, uri's, handler class name, and other properties using "${prop.name}"; must not be cyclic -->
	<!-- Resolution order: Listed Properties - OS Specific; Listed Properties - Non OS; System Properties; System Environment Variables; Exception thrown -->
	<properties>
		<property key="app.name" value="UpToDate Project"/>
		
		<!-- Automatically resolves to the System property "user.dir" -->
		<property key="app.dir" value="${user.dir}/${app.name}"/>
		
		<!-- For Windows, this will resolve from System Environment variable "%LOCALAPPDATA%" -->
		<property key="app.lib" value="${LOCALAPPDATA}/${app.name}/lib" os="win"/>
		
		<!-- And for the rest of the world, resolve to the prevously listed property "app.dir" -->
		<property key="app.lib" value="${app.dir}/lib"/>
		
		<!-- Why host your dependencies on your own server? -->
		<property key="maven.central" value="https://repo.maven.apache.org/maven2" />
		
		<!-- Load different handler class by os, with fallback to default class for generic operating systems -->
		<property key="update.handler.class" value="WindowsUpdateHandler" os="win" />
		<property key="update.handler.class" value="MacUpdateHandler" os="mac" />
		<property key="update.handler.class" value="LinuxUpdateHandler" os="linux" />
		<property key="update.handler.class" value="DefaultUpdateHandler" />
		
	</properties>
	
	<!-- All dependecies (even non-jars) should be listed here -->
	<!-- Uri and path resolution order: Absolute; Relative to base; Exception thrown -->
	<!-- If no path is given, uri will be used; if no uri is given, path will be used instead. Whole structure, if relative; last part only, if absolute -->
	<!-- Checksum uses Adler32, in hex form; fast but not collision-proof -->
	<!-- Only libraries marked with the modulepath attribute will be loaded onto the module layer on Configuration::launch invocation.
		 There are cases where you don't want to load it so it doesn't get locked; like the DelegateHandler provider which will be loaded (on restart; if just updated) on the boot
		 layer automatically regradless of the modulepath attribute, IT ONLY AFFECTS MODULES IN THE NEW LAYER.
		 
		 Setting modulepath="true" for a non jar file will cause the Java Platform Module System (JPMS) to throw "java.lang.module.FindException: Module format not recognized".
		 
		 In Library.Reference.Builder, if builder::modulepath is never called, it will automatically detect if the file is a jar file and implicitly set it to true.
		 If it is called for a non-jar file, it's ignored.
	-->
	<!-- Comments are just a String the client may use for any purpose, e.g. It might say "restart" to indecate the application should restart if this library was just downloaded -->
	<!-- Signature is generated by passing a PrivateKey in Configuration.Builder::signer; encoded as Base64 -->
	<libraries>
	
		<!-- Path is extracted from uri to exact same directory structure -->
		<!-- Will only be downloaded to Windows machines -->
		<library uri="drive/help/first.jar" checksum="3aad280" size="11253" os="win" modulepath="true" comment="restart" signature="QSBkdW1teSBzaWduYXR1cmUsIHlvdSBzaG91bGQgZ2V0IHRoZSByZWFsIG9uZSBieSBwYXNzaW5nIHlvdXIgcHJpdmF0ZSBrZXkgdG8gQ29uZmlndXJhdGlvbi5CdWlsZGVyOjpzaWduZXIu"/>
		
		<!-- Path is extracted from uri, resolving to "second.jar" -->
		<library uri="https://dropbox.com/128937ed/second.jar" checksum="30ff0a" size="4739" modulepath="true" signature="QSBkdW1teSBzaWduYXR1cmUsIHlvdSBzaG91bGQgZ2V0IHRoZSByZWFsIG9uZSBieSBwYXNzaW5nIHlvdXIgcHJpdmF0ZSBrZXkgdG8gQ29uZmlndXJhdGlvbi5CdWlsZGVyOjpzaWduZXIu"/>
		
		<!-- Uri is extracted from path to exact same directory structure -->
		<!-- Comment hints a potential observer to show some HTML page if this file was currently updated -->
		<library path="/dir/third.jar" checksum="bdcf843" size="4739" modulepath="true" comment="whatsNew=https://example.com/whats-new-third.html" signature="QSBkdW1teSBzaWduYXR1cmUsIHlvdSBzaG91bGQgZ2V0IHRoZSByZWFsIG9uZSBieSBwYXNzaW5nIHlvdXIgcHJpdmF0ZSBrZXkgdG8gQ29uZmlndXJhdGlvbi5CdWlsZGVyOjpzaWduZXIu"/>
		
		<!-- You can use the above listed property to link to maven dependencies -->
		<library uri="${maven.central}/com/google/api/api-common/1.3.0/api-common-1.3.0.jar" checksum="3de33d" size="4739" modulepath="true" signature="QSBkdW1teSBzaWduYXR1cmUsIHlvdSBzaG91bGQgZ2V0IHRoZSByZWFsIG9uZSBieSBwYXNzaW5nIHlvdXIgcHJpdmF0ZSBrZXkgdG8gQ29uZmlndXJhdGlvbi5CdWlsZGVyOjpzaWduZXIu"/>

		<!-- Non jar file must not be added to the module path. Default value is false -->
		<library uri="data.bin" checksum="3d95f" size="476" modulepath="false" signature="QSBkdW1teSBzaWduYXR1cmUsIHlvdSBzaG91bGQgZ2V0IHRoZSByZWFsIG9uZSBieSBwYXNzaW5nIHlvdXIgcHJpdmF0ZSBrZXkgdG8gQ29uZmlndXJhdGlvbi5CdWlsZGVyOjpzaWduZXIu"/>

	</libraries>
	
</configuration>
```

### Example Configuration Usage

Loading a config into code is very easy:

```java
Configuration config = null;
try(InputStreamReader in = new InputStreamReader(myUrl.openStream()) {
    config = Configuration.read(in);
}
```

On the other side, writing a config to a file is just the same:

```java
try(Writer out = Files.newBufferedWriter(Paths.get("config.xml"))) {
    config.write(out);
}
```

Using config methods:

```java
/*
 * Updates all outdated files
 */
config.update();


/*
 * Updates all outdated files and verifies against the given public key
 */
config.update(myCert);

/*
 * Updates all outdated files and saves them in a temporary location.
 * To finalize the update, call UpToDate.finalizeUpdate()
 */
config.updateTemp(tempDir);

/*
 * Launches the business application
 */
config.launch();

/*
 * Launches the business application and pass the list as arguments
 */
config.launch(List.of("a","b","c"));


/*
 * The timestamp when this configuration was created
 */
config.getTimestamp();


/*
 * Get a list of all libraries listed in the config
 */
config.getLibraries();


/*
 * Return the resolved value of the property, after replacing all placeholders
 */
config.getResolvedProperty("prop.name");
```

Creating new Configurations can be using one of the builder methods:

```java                                                                                                         
PrivateKey key = ... // Load a private key                          
                                                                                                            
Configuration.Builder cb = Configuration                                                                    
				.withBase(URI.create("https://example.com/"),               
					  Paths.get("/home/myapp/"))                          
				.signer(key); // used to sign the files

                                // List this property
                                .property("app.name", "MyApplication")

                                // Automatically resolves system property
                                .property("user.location", "${user.home}/myapp/");

                                // Don't list this property but use a placeholder when a matching string has been found
                                .resolveSystemProperty("user.dir")

                                // List this file, uri and path are same as filename
                                .library(Library.Refernce.at(myFile1).build()) 

                                // Path will be same as uri
                                .library(Library.Refernce.at(myFile2).uri(URI.create("file.zip")).build()) 

                                // Uri will be same a path
                                .library(Library.Refernce.at(myFile3).path(Paths.get("app.jar")).build()) 

      

Configuration config = cb.build();
```


# Handlers
In order to make your project as updatable as possible we leveraged Java's [`ServiceLoader`](https://docs.oracle.com/javase/9/docs/api/java/util/ServiceLoader.html) mechanism which has been greatly improved in Java 9. There are 3 services you can provide.

1. **Delegate** &mdash; Let's you replace your `main()` method i.e. the bootstrap.<br>Think about it: You can download or launch your code whenever you want from the bootstrap, but the main method can't update itself. In other words, the config only makes it possible to update the business application not the bootstrap. By providing a delegate, your main method is out-sourced to a different location, which is easily replaceable by listing a new version in the configuration &mdash; the new delegate will be used from next restart until a newer version is once again pushed.

2. **Update Handler** &mdash; Monitors the update life-cycle with callbacks for every state change. Since this is loaded on the bootstrap (i.e. we need an instance of it way before you launch the business application), the best way to update it is by listing your new version in the configuration and it will load the new one **on the next restart**.

3. **Launch Handler** &mdash; Created when we are about to launch the business application. This handler serves as the main method for your newly launched application.


All handlers are part of the `uptodate.service` package. In order to make your handler discoverable, the module containing it should be in the module-path and be declared in the `module-info` as follows:

```java
module hello.world {
    // for delegates
    provides uptodate.service.Delegate with hello.world.providers.MyDelegate;

    // same with other handlers
    provides uptodate.service.UpdateHandler with hello.world.handlers.MyUpdateHandler;
}
```

Delegate mode will only be used when you start the framework with its main method, as follows:

```batchfile
~$> java --module-path . --module uptodate
``` 

Or in shorthand:

```batchfile
~$> java -p . -m uptodate
``` 

<br>

> &star; **Note:** If you wish not to use a delegate, you can just start your application with your own `main()`. See [Lifecycle](https://github.com/uptodate-project/uptodate/wiki/Documentation#lifecycle) about **Standard Mode**.

<br>

All handlers have a method `version()`. When there are more than one of a specific handler in the module-path, the one with the highest version will be loaded.
To override the version, the delegate should be loaded as follows:


```batchfile
~$> java --module-path . --module uptodate --delegate=com.example.MyDelegate
``` 

And for update and launch handlers you should list them in the configuration in the `<handler>` element. If you attempt to override, but the class could not be loaded, it falls back to the default behavior using the version. It will output a warning in the error stream:

```
a.b.MyHandler not found between providers for uptodate.service.LaunchHandler, using a.b.MyOtherHandler instead.
```

All class names should be written in *Canonical Class Name*, i.e. the string return when calling `clazz.getCanonicalName()`.

# Properties

You can list properties in the config similar to how you would in a maven POM file. You can then refer to them using the placeholder `${prop.name}`.

Properties can be injected into all URIs, paths, handler class names, and into other properties' value itself.
In the latter, it is valid unless it creates a cycle (prop1 referring to prop2 that refers to prop1).

If a property is not listed between the rest properties but still used with the placeholder, it will try to load the system property with that name. If it doesn't exist, it will try to load the system environment variable with that name. If this fails too, an Exception will be thrown.

Properties might be OS specific, where a certain property has a certain value depending on the underlying system. OS specific properties will have precedence over properties with the same name but without OS specificity. 
You may not list 2 properties with the same name *and* same OS (or no OS).

# Libraries

All required files are listed as a library. Valid attributes are:

|Attribute|Meaning|
|---|---|
|uri|The remote location of that file.|
|path|Where the file should be downloaded on the client's machine.|
|checksum|The Adler32 checksum of the file. Used to check if an existing file is outdated.|
|size|The file size.
|modulepath|Whether the file should be loaded on the module path. Non jar files must not declare this `true`. Jar files might also not want to be loaded and not get locked. For instance, delegates and handlers which are loaded before the configuration is used or on next restart.|
|comment|An optional string you may use to signal anything to an observer. E.g. it may say "restart" to signal that if this file was downloaded now, it requires a restart.|
|signature|A Base64 string of the signature. Generated when a private key is supplied to the framework.|

# URI and Path

All libraries must be referenced by a valid absolute URI, and an absolute file path must be given where it will be downloaded.
If most of your files have the same base URI/path you may reference it in the `<base>` element. All relative locations will resolve against the base. You might still override the base by giving an absolute URI/path for the library.

If the base is specified, and the library has one of the two (only uri or path) specified, it will infer the other by either using the full path - if it is relative to the base - or just the last part - if it is absolute.

# Using the Configuration

### TODO Still working on this part



