## Constructor of class
```java
PlaceholderExpansion(String expansionName);
```

## Getting name of placeholder expansion
```java
String getName();
```

## Registering placeholder expansion
```java
register();
```

## Unregistering placeholder expansion
```java
unregister();
```

## Checking registration
```java
boolean isRegistered();
```

## Applying placeholder expansion on text
@playerUuid is nullable

@return value is nullable
```java
String apply(String text, UUID playerUuid);
```