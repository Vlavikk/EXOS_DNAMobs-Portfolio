## Info
### Task
Create a unique mechanic for obtaining resources from mobs. Create the maximum balance of difficulty in obtaining resources. Give players the opportunity to travel in search of the right resources. Keep the possibility of trading between players. Use the resource package to improve the perception of new mechanics
<table style="width:100%; text-align:center;">
  <tr>
    <td><strong>Version</strong><br>1.1</td>
    <td><strong>Development date</strong><br>12.04.25</td>
    <td><strong>Is supported</strong><br>🟢</td>
  </tr>
</table>

## DNAMobs
The plugin fully implements the mechanics of collecting and using dna mods
### Features

 - Unique plant
 - The plugin cuts out spawn mobs in the world
 - Unique dna item

### World is empty
There are no more mobs spawning naturally in the world, except for bosses (Warden, Ender Dragon...)

### New Plant
<p align="start">
 <img width="300" src="https://github.com/user-attachments/assets/c0588ff7-c7f5-4a59-8c24-7a8b7b4bacb1" alt="snake"/>
</p>

1. <b>How to get</b>

- When breaking grass, you can get the seeds of this plant
- The growth time can be adjusted
- It can be fertilized with bone meal
  
2. <b>How to use</b>

After the plant has grown, it will begin to dig up the area around it.
Sometimes such an object can be the dna of a mob that previously inhabited this territory.

Plant digs out:
<p align="start">
 <img width="300" src="https://github.com/user-attachments/assets/c33c55fe-cbfb-454b-ac23-a5426b3f307e" alt="snake"/>
</p>

### DNA Mechanic
DNA:
<p align="start">
 <img width="300" src="https://github.com/user-attachments/assets/d9c08af3-2a58-40f1-9088-34e945869f7c" alt="snake"/>
</p>

Dna can be placed in the spawner mobs, it works like an ordinary summoning egg, but it has some specific properties.

Dna contains:

- Entity(the entity that will be spawned)
- Percentage of content(chance to spawn in one spawner cycle)
<img width="468" height="145" alt="image" src="https://github.com/user-attachments/assets/d2d11975-a06a-4693-997b-1c4c84a40d7f" />

Entity in dna is distributed by rarity(common, rare, epic, legendary), as well as the еntity depends on the biome in which the plant is located. The percentage contained in dna is determined by chance

![spawner](https://github.com/user-attachments/assets/b8f74228-d3b4-4f10-866f-55aacaeb6ed0)

## Admin
### The ability to display plant parameters:
<p align="start">
 <img width="300" src="https://github.com/user-attachments/assets/d02614e5-912e-4d5d-b2b6-1f9a7250c2a2" alt="snake"/>
<img width="300" src="https://github.com/user-attachments/assets/4fc157e0-f6ce-42fc-a0df-8fc55d65c3d1" alt="snake"/>
</p>

### Creating a server benchmark:

https://github.com/user-attachments/assets/4a46a89a-3acc-45bc-9c35-7d665c97bda1

### Creating loot tables:
```java
public enum Peaks implements BiomeHolder{
            COMMON(List.of(),
                    List.of(SpawnerEntity.LLAMA)),
            RARE(List.of(),
                    List.of()),
            EPIC(List.of(Material.EMERALD),
                    List.of(SpawnerEntity.VINDICATOR)),
            LEGENDARY(List.of(),
                    List.of(SpawnerEntity.EVOKER));
            private final List<Material> materials;
            private final List<SpawnerEntity> mobs;

            Peaks(List<Material> materials, List<SpawnerEntity> mobs) {
                this.materials = materials;
                this.mobs = mobs;
            }
            @Override
            public List<Biome> getBiomes() {
                return List.of(Biome.STONY_PEAKS,
                        Biome.WINDSWEPT_HILLS);
            }
            @Override
            public List<Material> getMaterials() {
                return materials;
            }
            @Override
            public List<SpawnerEntity> getMobs() {
                return mobs;
            }
        }
```


