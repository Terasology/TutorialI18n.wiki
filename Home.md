# Welcome to the TutorialI18n wiki!

A game should be available in languages other than English. We want everyone anyone to be able to play the game. The game should not have the language constraint. Using I18n(Internationalization), this can be easily achieved.
Adding new languages to the game or helping out with translating single strings is easy and helpful as it allows players from all over the world to enjoy the game, unhindered by language barriers!

## Internationalization / I18n
Internationalization (I18n) is the process to design software for different languages, without changing the code for each language. 
Let's try and understand with an example. Let's say you have to make a simple pop-up which says "Hello New Player!" when the game starts. You wouldn't want a Spanish player to see this, he/she was would may be prefer seeing "Hola nuevo jugador". The code for the pop-up is something like

```java
@RegisterSystem
public class GreeterSystem extends BaseComponentSystem {

    private static final Logger logger = LoggerFactory.getLogger(GreeterSystem.class);

    @ReceiveEvent
    public void onPlayerSpawn(OnPlayerSpawnedEvent event, EntityRef player) {
        logger.info("Hello, new player.");
    }
}
```

Now for a Spanish player, to have a different game with something like this 

```java
@RegisterSystem
public class GreeterSystem extends BaseComponentSystem {

    private static final Logger logger = LoggerFactory.getLogger(GreeterSystem.class);

    @ReceiveEvent
    public void onPlayerSpawn(OnPlayerSpawnedEvent event, EntityRef player) {
        logger.info("Hola, nuevo jugador.");
    }
}
```
is tedious and highly inefficient, there too many languages in the world.


Instead of using hardcoded strings, the idea is to use a key for the string and lookup the actual content depending on the player’s language. This logic is contained in the `TranslationSystem`.
Here's how the code would look

```java
@RegisterSystem
public class GreeterSystem extends BaseComponentSystem {

    private static final Logger logger = LoggerFactory.getLogger(GreeterSystem.class);

    @In
    private TranslationSystem translationSystem;

    @ReceiveEvent
    public void onPlayerSpawn(OnPlayerSpawnedEvent event, EntityRef player) {
        logger.info(translationSystem.translate("${MyModule:greeter#greet}"));
    }
}
```

The parameter `${MyModule:greeter#greet}` tells the translation system to search for an translation entry in the module `MyModule` (use `engine` for the engine project). The entry is expected to be in a file named `greeter.lang` containing the key `greet`. 

All i18n entries are registered in an asset file, located at `assets/i18n/*.lang`.
For our example, we need a file `MyModule/assets/i18n/greeter.lang`:
```
{
  "greet": "greet"
}
```

This file contains a number of comma-separated entries with the key of the translation string. Values should be similar to the keys in this file.

Languages are than added in additional files with an *_xx.lang prefix, where xx should be an ISO 639-1 two-letter language code.

For our example, we need `MyModule/assets/i18n/greeter_en.lang`:
```
{
  "greet": "Hello, new player."
}
```
and similar to this one, `MyModule/assets/i18n/greeter_es.lang`:
```
{
  "greet": "Hola, nuevo jugador."
}
```
In these files the keys map to the entries in the general file, with the values being the translated strings. It is not required to translate all these files by hand inside the json syntax. Instead, Terasology offers a weblate frontend, which is described in the next section.