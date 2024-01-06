## Adding Custom Light
Adding custom light to a supported object is handled by adding the two methods to the object: `_lightsOutGetXYRI()` and `_lightsOutGetColor()`, which will be accessed via reflection. As such, support can be added without needing to add LightsOut as a dependency in your pom.

`_lightsOutGetColor` should return an array of Colors, one color for each light you wish to add.

`_lightsOutGetXYRI` should return an array of floats, in multiples of 4: the X position, the Y position, the Radius, and the Intensity.

An example used in a potion to make it brightly glow Gold is as follows: 
```java
    @Override
    public float[] _lightsOutGetXYRI() {
        return new float[] {posX, posY, 100f*Settings.scale, 0.8f};
    }

    @Override
    public Color[] _lightsOutGetColor() {
        return new Color[] {Color.GOLD};
    }
```

An additional example, used to make a power that gets brighter the more stacks you have 
```java
    @Override
    public float[] _lightsOutGetXYRI() {
        return new float[] {owner.hb.cX, owner.hb.cY, (100f+10*amount)* Settings.scale, (0.5f+0.05f*amount)};
    }

    @Override
    public Color[] _lightsOutGetColor() {
        return new Color[] {MainModfile.MEDIUM_RUBY_COLOR};
    }
```

## Adding Character Select Screen Lights
By adding two additional methods to your character class, you can add lights into their character select screen. They are: `_lightsOutGetCharSelectXYRI()` and `_lightsOutGetCharSelectColor()` which function exactly like their non-select screen counterparts.

An example of adding multiple lights to a select screen:
```java
    public float[] _lightsOutGetCharSelectXYRI() {
        return new float[] {
                1783*Settings.scale, 765*Settings.scale, 500f, 1.5f,
                60*Settings.scale, 699*Settings.scale, 300f, 1.2f,
                545*Settings.scale, 633*Settings.scale, 150f, 1.0f,
                700*Settings.scale, 627*Settings.scale, 100f, 1.0f
        };
    }

    public Color[] _lightsOutGetCharSelectColor() {
        return new Color[] {
                Color.WHITE,
                Color.WHITE,
                Color.WHITE,
                Color.WHITE
        };
    }
```

## Object Support
The following objects will automatically support custom light data added to them:
* AbstractGameEffect
* AbstractPlayer
* AbstractMonster
* AbstractOrb
* AbstractRelic
* AbstractPotion
* AbstractCard
* AbstractPower
* AbstractEvent