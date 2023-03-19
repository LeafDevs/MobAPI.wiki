# Creating a Custom Mob with YML

## Introduction

![image](https://user-images.githubusercontent.com/85034090/226176291-7aa1abf3-5dcc-4699-abc0-d963a38cfee7.png)

For creating a mob like above head into the `mobs.yml` file in the plugin's data folder.\
You will need to specify the mob's id starting from 0.\
The mob will need stats such as:\
![image](https://user-images.githubusercontent.com/85034090/226176428-9845a625-b04a-44d7-98e0-6c0fc400b87d.png)\
![image](https://user-images.githubusercontent.com/85034090/226176469-390e5bfe-ed18-4a4a-8bbb-7230ff780f0d.png)\
![image](https://user-images.githubusercontent.com/85034090/226176476-d31a1516-9675-4adc-ab03-9abe950801a2.png)\
![image](https://user-images.githubusercontent.com/85034090/226176480-071010de-89c9-47fc-9e69-e7b3a9f02dae.png)\
![image](https://user-images.githubusercontent.com/85034090/226176499-00727b3f-c926-420f-a014-3ba996694aac.png)\
![image](https://user-images.githubusercontent.com/85034090/226176636-698a5bec-9d07-4ed7-871d-cf9d3d67ff66.png)

## Stats

* = required

### Speed 

The speed stat is pretty self-explanatory the default value for speed is 1 to simulate a player sprinting the speed would be 1.5

### Damage

* The damage stat is how much damage the mob does per hit with just a hand. The damage can be increased by the mob holding a weapon with sharpness or having the Strength potion effect.

### Reach 

This is the amount of reach the mob has. if set to 0 it will not be able to attack.

### Attack Rate 

This number is tick based setting it to 0 it will constantly attack having it at 20 means it will attack every 1 second

### Accuracy 

This number is a percentage value. 100 meaning it will hit 100% of the time and 0% meaning it will not be able to attack.

### Health

* The amount of health the mob has.


## Equipment

In order for the mob to have some sort of defense you will need to give it some equipment, though equipment is not required it makes the mob look stylish.\

Equipment values:\
`helmet`\
`chestplate`\
`leggings`\
`boots`\
`sword`\

You can add the tag `glow` to give the armor/held item a fancy glow and any leather gear can have the `dye` tag using rgb to give it color.

## Mob Type

Using the `type` tag you can specify what type of mob you want to have your custom mob.\

[The mobs listed on this list can be used](https://helpch.at/docs/1.8/index.html?org/bukkit/entity/EntityType.html)\


**Please note that PLAYER entities CAN be made but they are buggy, so I disabled the making of them**


# Creating mobs through Java
 
[API Usage](soon.com)







