# API Usage

**Please note: The API is not fully finished and might have bugs.**

## Introduction

You can add this plugin to any maven project by simply plopping it in a folder and adding it through maven

```xml
<dependency>
    <groupId>LeafMobAPI</groupId>
    <artifactId>MobAPI</artifactId>
    <version>1.0-SNAPSHOT</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/libs/LeafsMobAPI-VERSION.jar</systemPath>
</dependency>
```

## Creating the custom mob class

There are 2 Classes you can extend.\
`CEntity` - For Player entity mobs or mobs that you do not want to use armor stands for.\
`Levelable` - Mobs that you want to display a Level and always display (Not for player entities).

You can simply start by creating a class. For this example I will call the class "JavaClassExample"\

```java
package net.leaf.devs.mobs.entities;

public class JavaClassExample extends CEntity {

}
```

You will then be prompted to import the unimplemented methods.

```java
@Override
public EntityBuilder getEntityBuilder() {
    return null;
}

@Override
public int getId() {
    return 0;
}

@Override
public void run() {

}

@Override
public String getName() {
    return null;
}

@Override
public void onSpawn(NPC npc) {

}
```

In side of the ```getEntityBuilder()``` Method you should make it return ```new EntityBuilder(EntityType.INSERT_ENTITY_TYPE_HERE)```

You can use the below Entity Builder as an example to base yours off of.

```java

@Override
public EntityBuilder getEntityBuilder() {
// * = required
    return new EntityBuilder(EntityType.ZOMBIE)// the entity type
        .setAccuracy(100) // accuracy of the mob *
        .useDefaultAI(true) // uses default mob ai and not player ai
        .setDamage(50) // how much damage the mob deals *
        .setEquipment(new Equipment() // mobs equipment
                // leather boots that are dyed will be applied in the BOOTS slot of the mob
                .setBoots(new ItemBuilder(XMaterial.LEATHER_BOOTS).dyeArmor(51,225,55).addGlow().build())
                // mobs held item which is a shiny blaze rod
               .setHeldItem(new ItemBuilder(XMaterial.BLAZE_ROD).addGlow().build())
         )
         .setHealth(500) // gives the mob 500 health *
         .setSpeed(1) // gives the mob a default speed (1.5 = player sprinting speed) *
         .setAttackRate(2) // hits every 2 ticks *
         .setReach(3) // how far it can hit (if useDefaultAI is enabled then this will have no use)
         ;
    }

```

## onSpawn() Method

This method is ran whenever the mob itself is spawned. You can use this to create custom runnable for attacks. For Example if you were to make the Ice Spray Wand ability and give it to the mob it would look something like this

```java
@Override
public void onSpawn(NPC npc) {
    new FreezeRunnable(npc).runTaskTimer(Main.getPlugin(), 3, 3);
}
```

## run() Method

Unlike the onSpawn() method this method runs before the mob is spawned. You can use this method to teleport all the players near the location of the mob's spawn to a certain area. As an Example it would look something like this.

```java
@Override
public void run() {
    List<Entity> players = (List<Entity>) Bukkit.getWorld("WORLD-NAME-HERE").getNearbyEntities(new Location(Bukkit.getWorld("world-name-here"), 0,76,0), 20, 20 ,20);
    for(Entity e : players) {
        if(e instanceof Player) {
            e.teleport(new Location(Bukkit.getWorld("WORLD-NAME-HERE"), 250, 76,250));
        }
    }
}
```