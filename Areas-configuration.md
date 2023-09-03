    Areas:
    Battlefield:
**Name of the area.**

    World: overworld
**The world's name the area is located in.**

    HasCopiedEntities: false
    HasCopiedBiomes: false
**Whether or not the area has saved entities and biomes at the time of creation.**

    Minimum:
      X: -53
      Y: 36
      Z: -880
**Represent the coordinates to the minimum corner of the area.**

    Maximum:
      Z: -521
      Y: 195
      X: 522
**Represent the coordinates to the maximum corner of the area.**

    Size:
      X: 35
      Z: 22
      Chunk: 770
**XZ and chunk sizes of the area.**

    Loading:
      Interval:
        Global: false
        Time: 200
**Whether the area should use the global interval (set in config.yml) or use its own interval (time).**

**Note that the _Time_ must be specified in milliseconds.**

    AutoReload:
      Enabled: false
      Time: 200000
**Manages the auto loading of this area, customising whether or not it should automatically reload after its given _Time_.**

    SafeLocation:
      Enabled: true
      World: overworld
**Auto created fields when a safe location is set.**

      X: 282
      Y: 62
      Z: -160
**Coordinates of the safe location.**

      Settings:
        Speed: 5
        Interval: 1000
**Speed defines how many sections of the area should be analysed for the teleportation per interval tick.**
**Interval defines the waiting time before progressing the fetching process.**