## Downloading file from URL (Require internet connection)
```java
downloadFileFromUrl(String url, String pathFile);

downloadFileFromUrl(String url, File file);

downloadFileFromUrl(URL url, File file);
```

## Loading of jar file
```java
load(File file);
```

## Checking loaded jar
```java
boolean loaded = isLoaded(File file);
```

# Examples
```java
File file = new File("plugins/TheAPI/libraries/mariadb.jar");
if(!file.exists())
  API.library.downloadFileFromUrl("https://github.com/TheDevTec/TheAPI/raw/master/mariadb.jar", file);
if(!API.library.isLoaded(file))
  API.library.load(file);
```