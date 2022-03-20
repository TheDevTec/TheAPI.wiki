## Registering PlaceholderExpansion
```java
register(PlaceholderExpansion expansion);
```

## Unregistering PlaceholderExpansion
```java
unregister(PlaceholderExpansion expansion);

unregister(String expansionName);
```

## Getting PlaceholderExpansion by name
```java
PlaceholderExpansion getExpansion(String expansionName);
```

## Checking if PlaceholderExpansion by name is registered
```java
boolean isRegistered(String expansionName);
```

## Replaceing placeholders in the text
@playerUuid is nullable
```java
String apply(String text, UUID playerUuid);
```

## Replaceing placeholders in the text
@playerUuid is nullable
```java
String apply(String text, UUID playerUuid);
List<String> apply(List<String> text, UUID playerUuid);
```

# Examples
```java
String text = "%player_name% joined to the game";
text = PlaceholderAPI.apply(text, event.getPlayer().getUniqueId());
event.setJoinMessage(text);
```