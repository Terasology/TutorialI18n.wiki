# Welcome to the TutorialI18n wiki!

A game should be available in languages other than English. We want everyone anyone to be able to play the game. The game should not have the language constraint. Using I18n(Internationalization), this can be easily achieved.
Adding new languages to the game or helping out with translating single strings is easy and helpful as it allows players from all over the world to enjoy the game, unhindered by language barriers!

## Internationalization / I18n
Internationalization (I18n) is the process to design software for different languages, without changing the code for each language. 
Let's try and understand with an example. Let's say you have to make a simple pop-up which says "Hello New Player!" when the game starts. You wouldn't want a Spanish player to see this, he/she was would may be prefer seeing "Hola nuevo jugador". The code for the pop-up is something like

'''java
@RegisterSystem
public class GreeterSystem extends BaseComponentSystem {

    private static final Logger logger = LoggerFactory.getLogger(GreeterSystem.class);

    @ReceiveEvent
    public void onPlayerSpawn(OnPlayerSpawnedEvent event, EntityRef player) {
        logger.info("Hello, new player.");
    }
}
'''