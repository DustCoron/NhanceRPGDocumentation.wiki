# Setup #
In order to add your own things to the avatar, you need to make a prefab that will contain your thing. The models in the prefab must be bound to the bones of our character for the animations to work.

//prefab picture

Add a component depending on the type of item. For example Chest.

//example of NHChest in prefab picture

If you just need an assembled model. It is enough to select a new thing in the avatar and press _compile_ button.

//picture with compiled avatar

## NHItem ## 
To implement different types of items that can be put on an avatar, we have different classes. They all inherit from the NHItem class. 
If you need to add a thing that is not of a type in the system. You can inherit from this class. And add it wherever required.

## NHSkin ##
This class is intended for customizing character "skin" prefabs.  It's usually customizable through material.

## NHHeadSkin ##
This class is intended for customizing character "Head skin" prefabs. It's usually customizable through material.

## NHEyes ##
This class is intended for customizing character "eyes" prefabs. It's usually customizable through material.

## Another items ## 

There are other items in our system as well. Presented by default. Such as:
* NHBelt
* NHBoots
* NHChest
* NHCape
...


# Weapon #
Weapons have one difference from other items. It can occupy two slots at the same time (left and right hands). For this, the _IsTakeTwoHands_ parameter is implemented in this type.