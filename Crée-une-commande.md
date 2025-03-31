# Création d'une Commande Minecraft via l'API

Ce guide explique comment créer une commande Minecraft personnalisée en utilisant l'API fournie par Apa. Nous détaillerons les étapes nécessaires, les prérequis, ainsi que des exemples de code pour vous aider à intégrer cette fonctionnalité dans votre serveur Minecraft.

## Création d'une Commande Personnalisée

### 1. Définir la Commande

```java
import eu.avalonya.api.command.BaseCommand;

class DemoCommand extends BaseCommand<Player> {
    public DemoCommand()
    {
        super("demo");

        addPermissions("avalonya.admin.gamemode");
    }

    @Override
    public void run(Player p, ArgumentCollection args)
    {
        p.sendMessage("Hello World !");
    }

    @Override
    protected String getUsage()
    {
        return "Utilisation : /demo";
    }
}
```

### 2. Enregistrer la Commande
```java
new DemoCommand().register(/** Plugin instance */);
```

### Méthodes de l'API
- `BaseCommand.addArgument()` Pour ajouter un argument