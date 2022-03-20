## Constructor of class:
```java
OfflineCache(boolean onlineMode);
```

## Loading from the Config
```java
OfflineCache offlineCache = ...
Config rawData = ...
for(String uuid : rawData.getKeys())
  try {
    cache.setLookup(UUID.fromString(uuid), rawData.getString(uuid));
  }catch(Exception err) {}
```

## Saving to the Config
```java
Config rawData = saveToConfig();
```

## Lookup for player's query by player's name
```java
OfflineCache offlineCache = ...
Query query = offlineCache.lookupQuery(playerName);
String name = query.getName();
UUID uuid = query.getUUID();
```

## Lookup for player's query by player's uuid
```java
OfflineCache offlineCache = ...
Query query = offlineCache.lookupQuery(playerUuid);
String name = query.getName();
UUID uuid = query.getUUID();
```

## Saving UUID & Player name to the OfflineCache (Probably PlayerLoginEvent)
```java
OfflineCache offlineCache = ...
offlineCache.setLookup(playerUuid, playerName);
```