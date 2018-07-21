To add a colored room to your mod just annotate it with @ColoredRoom and it will work assuming these conditions.
1: Has default constructor
2: extends AbstractRoom
3: Sets mapSymbol
4: Sets mapImg
5: Sets mapImgOutline

Example:
```
@ColoredRoom
public class TestRoom extends AbstractRoom {
    public TestRoom() {
        mapSymbol = "A";
        mapImg = ImageMaster.MAP_NODE_TREASURE;
        mapImgOutline = ImageMaster.MAP_NODE_TREASURE_OUTLINE;
    }

    @Override
    public void onPlayerEntry() {

    }

    @Override
    public AbstractCard.CardRarity getCardRarity(int i) {
        return null;
    }
}
```