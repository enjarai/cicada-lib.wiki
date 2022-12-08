Welcome to the wiki for CICADA!

## Setup

Adding CICADA to your project is as easy as adding the following to the corresponding blocks in your `build.gradle`:

```groovy
repositories {
    maven { url = "https://maven.enjarai.nl/releases" }
}

dependencies {
    include modImplementation("nl.enjarai:cicada-lib:[VERSION]") {
        exclude group: "net.fabricmc.fabric-api"
    }
}
```

Make sure to set `[VERSION]` to the latest version on [the maven](https://maven.enjarai.nl/#/releases/nl/enjarai/cicada-lib). You'll probably want to use `include` to JiJ this lib, as it isn't available for download outside of github and maven. 

Alternatively, you can choose not to JiJ, and rely on the entrypoint to stay independent. This is fully supported, but your conversations of course wouldn't play until another mod loads CICADA via JiJ in your stead.

CICADA is does (for the most part) not depend on a specific Minecraft version, but you might have trouble using it below 1.13.

## Concepts

To properly use CICADA, you'll want to understand how it assembles conversations.

Every mod can define specific conversation ids it wants to take part in, these should usually be prefixed with the modid of the mod that says the opening line, e.g. `"cicada:greetings"`. Mods will then define a list of lines they want to add to the conversation, every line having an order number and text.

When the game boots, CICADA will collect all the lines from available mods, and merge them into their appropriate conversations. The lines will then be sorted per conversation by the order number, *ascending*.

A conversation can also be given a priority by any mod. Usually the mod that says the opening line should define the priority, but this can be overwritten by other mods incrementing the override number. (This will probably make more sense once you look at json format)

The priority of a conversation is the weight of that conversation in the general pool. Once all conversations are loaded, CICADA will pick a random one based on these weights to play at startup.

Both conversations and lines can be given conditions, see the [conditions](conditions) page for more info.

## Basic usage

The two supported ways of adding to and creating conversations are to either create objects and register them using Java code, or via JSON. I'll be explaining JSON here as its the preferred and most versatile method.

#TODO