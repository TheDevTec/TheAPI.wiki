## EnchantmentAPI

Class type: **Enum**

Description: Convertor of __mojang__ enchant names to __bukkit__ enchants
# 
#### registerEnchantment(org.bukkit.enchantments.Enchantment)
Method type: static

Return: boolean (success)
```java
boolean resultOfRegistrering = EnchantmentAPI.registerEnchantment(customEnchantment);
```
# 
#### byName(String)
Method type: static

Return: EnchantmentAPI (match)
```java
EnchantmentAPI enchant = EnchantmentAPI.byName("sharpness");
```
# 
#### fromEnchant(org.bukkit.enchantments.Enchantment)
Method type: static

Return: EnchantmentAPI (match)
```java
EnchantmentAPI enchant = EnchantmentAPI.fromEnchant(org.bukkit.enchantments.Enchantment.DAMAGE_ALL);
```
# 
#### getEnchantment()
Return: Enchantment
```java
EnchantmentAPI enchant = EnchantmentAPI.byName("sharpness").getEnchantment();
```
# 
#### getName()
Return: String
```java
String enchantBukkitName = EnchantmentAPI.byName("sharpness").getName();
```