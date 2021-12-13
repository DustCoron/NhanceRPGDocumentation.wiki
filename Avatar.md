# Avatar overview #

# NH Avatar Script #

# Setup avatar from scratch #

## Usage ##

//avatar component picture

In avatar component you can:

* Select items in slots
* Compile avatar with selected items by pressing button "Compile"
* Clear avatar from selected items by pressing button "Clean"

## API ## 

These methods allow you to change parts of the avatar at runtime.

*  public NHAvatar SetSkin(NHSkin skin)
*  public NHAvatar SetHeadSkin(NHHeadSkin skin)
*  public NHAvatar SetEyes(NHEyes eyes)
*  public NHAvatar SetChest(NHChest chesh)
*  public NHAvatar SetCape(NHCape cape)
*  public NHAvatar SetBelt(NHBelt belt)
*  public NHAvatar SetBoots(NHBoots boots)
*  public NHAvatar SetQuiver(NHQuiver quiver)
*  public NHAvatar SetLeftHand(NHWeapon weapon)
*  public NHAvatar SetRightHand(NHWeapon weapon)

Builds an avatar from the selected items.

*  public NHAvatar Compile()

Cleans the avatar from the selected items to a naked state.

*  public NHAvatar Clean()

## Example ##

```
public class SomeCustomBehaviour : MonoBehaviour
{
       private NHAvatar avatar;
       [SerializeField] private NHSkin Skin1;
       [SerializeField] private NHHeadSkin HeadSkin1;
       [SerializeField] private NHEyes Eyes1;
       [SerializeField] private NHChest Chest1;
       [SerializeField] private NHCape Cape1;
       [SerializeField] private NHBelt Belt1;
       [SerializeField] private NHBoots Boots1;

       void Awake()
        {
            avatar = GetComponent<NHAvatar>();
        }

        void Start()
        {
                avatar
                    .SetSkin(Skin1)
                    .SetHeadSkin(HeadSkin1)
                    .SetEyes(Eyes1)
                    .SetChest(Chest1)
                    .SetCape(Cape1)
                    .SetBelt(Belt1)
                    .SetBoots(Boots1)
                    .Clean()
                    .Compile();

        }
}
```

You can also check demo script in /Assets/StylizedHuman/Scripts/NHAvatarDemo.cs. Note, that to select a thing you are interested in the inspector, you need it to be present on the scene.