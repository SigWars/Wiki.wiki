


[Home](https://github.com/SigWars/Wiki/wiki)\
[Checklist Economia](https://github.com/SigWars/Wiki/wiki/Checklist-Economia)

## Links Iportantes
- [Economia Explicada](https://github.com/SigWars/DayzXboxConfigTutorial)

## pasta mpmission\nomedamissão\db\
```mermaid
graph LR
F((Types))
F --> C
F --> D
A(pasta \db) --> B[economycore.xml] --> C(Vanilla) --> D(Mods)
E{{Configurações de Mods}}
A --> F
A --> E
E --> D
```
Arquivos:

![enter image description here](https://media.discordapp.net/attachments/1126289985960681544/1281288926782423133/image.png?ex=66db2ccd&is=66d9db4d&hm=30e441a01fadcdbed66c19109cd2910cec8dedb96760c4f340f95044f44b7937&=&format=webp&quality=lossless)

 - **economy.xml**\
 <font color="red">Não precisa de verificação.</font>

 - **events.xml**\
	 <font color="green">Precisa verificar os eventos ativos, desativar os eventos que não serão usados e ativar somente os que serão usados.</font>
	 
	 
	**Obs:** Este arquivo tem ligação direta com arquivo **cfgeventspawns.xml** sendo ele o responsável pelas posições onde estes eventos possivelmente irão spawnar. é importante lembrar que este arquivo tem seus próprios parâmetros, para isso segue o link [Economia Explicada](https://github.com/SigWars/DayzXboxConfigTutorial)

 - **globals.xml**\
**Referencia**: [Bohemia Link](https://community.bistudio.com/wiki/DayZ:Central_Economy_Configuration) 
 <font color="green">Verificar todas os parametros conforme abaixo:</font>\

|Variavel                   |Vanilla+|Fullmod|
|---------------------------|--------|-------|
|AnimalMaxCount             |50      |50     |
|CleanupAvoidance           |100     |100    |
|CleanupLifetimeDeadAnimal  |1200    |1200   |
|CleanupLifetimeDeadInfected|330     |330    |
|CleanupLifetimeDeadPlayer  |3600    |3600   |
|CleanupLifetimeDefault     |45      |45     |
|CleanupLifetimeLimit       |50      |50     |
|CleanupLifetimeRuined      |330     |330    |
|FlagRefreshFrequency       |72000   |72000  |
|FlagRefreshMaxDuration     |432000  |432000 |
|FoodDecay                  |1       |1      |
|IdleModeCountdown          |60      |60     |
|IdleModeStartup            |1       |1      |
|InitialSpawn               |100     |100    |
|LootDamageMax              |0.32    |0.32   |
|LootDamageMin              |0.1     |0.1    |
|LootProxyPlacement         |1       |1      |
|LootSpawnAvoidance         |100     |100    |
|RespawnAttempt             |2       |2      |
|RespawnLimit               |20      |20     |
|RespawnTypes               |12      |12     |
|RestartSpawn               |0       |0      |
|SpawnInitial               |1200    |1200   |
|TimeHopping                |60      |60     |
|TimeLogin                  |15      |15     |
|TimeLogout                 |15      |15     |
|TimePenalty                |20      |20     |
|WorldWetTempUpdate         |1       |1      |
|ZombieMaxCount             |100     |100    |
|ZoneSpawnDist              |300     |300    |

 - **messages.xml**\
 <font color="red">Não precisa de verificação.</font>

 - **types.xml**
 - [ ] <font color="green">Configurar spawn de loots, quantidades, lifetime, min, max e count conforme a economia do servidor, lembrando que o parametro count é importante para continuar respawnando os itens.</font>
 - [ ] <font color="green">Remover todos os itens desnecessários conforme lista abaixo.</font>

	
|Item                    |Item                 |Item                     |
|------------------------|---------------------|-------------------------|
|DarkMotoHelmet_Lime     |MiniDress_PinkChecker|Flashlight               |
|JumpsuitJacket_Red      |Land_Garage_Small    |ConstructionHelmet_Blue  |
|MP5_Compensator         |MP5_RailHndgrd       |CamoNet                  |
|BoonieHat_Orange        |MotoHelmet_Red       |MiniDress_BlueWithDots   |
|Skirt_Blue              |Shirt_RedCheck       |FlatCap_BlackCheck       |
|Breeches_Red            |Tripod               |Medium_Sleeves_Shirt_Blue|
|Chemlight_Red           |Sweater_Gray         |SkateHelmet_Black        |
|Bear_Pink               |MilitaryBeret_Red    |OrienteeringCompass      |
|CanvasPantsMidi_Red     |Shirt_GreenCheck     |Broom                    |
|Shirt_BlueCheckBright   |KitchenTimer         |TrackSuitPants_Red       |
|Hoodie_Green            |Plague_Mask          |ChernarusSportShirt      |
|PetushokHat_Yellow      |BaseballCap_Olive    |AlarmClock_Green         |
|SlacksPants_LightGrey   |Sneakers_White       |DressShoes_Beige         |
|Spotlight               |DirtBikeHelmet_Visor |MiniDress_BlueChecker    |
|ThinFramesGlasses       |XmasLights           |HockeyMask               |
|JumpsuitPants_Red       |Breeches_Pink        |Rag                      |
|PortableGasLamp         |Shirt_WhiteCheck     |Sweater_Red              |
|WaterproofBag_Yellow    |Hook                 |DenimJacket              |
|HockeyHelmet_Red        |WorkingBoots_Yellow  |Shirt_BlueCheck          |
|MedicalScrubsPants_Green|TelnyashkaShirt      |BoonieHat_Flecktran      |
|Thermometer             |Button_Pin_Daisy     |Roadflare                |
|Sheriff_Badge           |    MAPA       

# **Arquivos da Raiz da missão**
![enter image description here](https://media.discordapp.net/attachments/1126289985960681544/1281328553572569148/image.png?ex=66db51b5&is=66da0035&hm=2f935daec70902767e4600f7a22418e71fe03160f5dcb9a68f9af26287ec7cfc&=&format=webp&quality=lossless)

 - **cfgeffectarea.json**\
	**Referencia**: [Bohemia Link](https://community.bistudio.com/wiki/DayZ:Contaminated_Areas_Configuration)\
	Arquivo responsável pelas zonas toxicas do servidor.
	<font color="green">Verificar Raio e localização.</font>

 - **cfgeconomycore.xml**\
	**Referencia**: [Bohemia Link](https://community.bistudio.com/wiki/DayZ:Central_Economy_Configuration)\
	Arquivo responsável pela organização de pastas da missão e outras configurações.\
	<font color="green">Precisa ser configurado para cada servidor, principalmente servidores modados.</font>

 - **cfgeventgroups.xml**\
	**Referencia**: Bohemia não documentou "Tem que adivinhar"\
	Arquivo responsável pelo grupo de objetos que spawnam nos eventos como Train Crash, Comboios, Car crash etc, as posições são baseadas na posição do evento.
	<font color="red">Não precisa de verificação a menos que seja criado um evento customizado.</font>
		
 - **cfggameplay.json**\
	**Referencia**: [Bohemia Link](https://community.bistudio.com/wiki/DayZ:Gameplay_Settings)
	Arquivo responsável pelo grupo de objetos que spawnam nos eventos como Train Crash, Comboios, Car crash etc, as posições são baseadas na posição do evento.
	<font color="green">Conferir cada valor conforme tabela abaixo:</font>


| Categoria               | Subcategoria              | Propriedade                            | Vanilla+                             | FullMod                      |
|-------------------------|---------------------------|----------------------------------------|------------------------------------|------------------------------------|
| GeneralData             |                           | disableBaseDamage                      | true                               | true                               |
|                         |                           | disableContainerDamage                 | true                               | true                               |
|                         |                           | disableRespawnDialog                   | false                              | true                               |
|                         |                           | disableRespawnInUnconsciousness        | true                               | true                               |
| PlayerData              |                           | disablePersonalLight                   | false                              | false                              |
|                         | StaminaData               | sprintStaminaModifierErc               | 0.37                               | 0.0                                |
|                         |                           | sprintStaminaModifierCro               | 0.37                               | 0.0                                |
|                         |                           | staminaWeightLimitThreshold            | 6000.0                             | 6000.0                             |
|                         |                           | staminaMax                             | 100.0                              | 100.0                              |
|                         |                           | staminaKgToStaminaPercentPenalty       | 0.0                                | 0.0                                |
|                         |                           | staminaMinCap                          | 5.0                                | 5.0                                |
|                         |                           | sprintSwimmingStaminaModifier          | 1.0                                | 0.0                                |
|                         |                           | sprintLadderStaminaModifier            | 1.0                                | 0.0                                |
|                         |                           | meleeStaminaModifier                   | 1.0                                | 1.0                                |
|                         |                           | obstacleTraversalStaminaModifier       | 1.0                                | 1.0                                |
|                         |                           | holdBreathStaminaModifier              | 1.0                                | 0.5                                |
|                         | ShockHandlingData         | shockRefillSpeedConscious              | 5.5                                | 5.0                                |
|                         |                           | shockRefillSpeedUnconscious            | 1.5                                | 1.5                                |
|                         |                           | allowRefillSpeedModifier               | true                               | true                               |
|                         | MovementData              | timeToStrafeJog                        | 0.1                                | 0.1                                |
|                         |                           | rotationSpeedJog                       | 0.3                                | 0.3                                |
|                         |                           | timeToSprint                           | 0.45                               | 0.45                               |
|                         |                           | timeToStrafeSprint                     | 0.3                                | 0.3                                |
|                         |                           | rotationSpeedSprint                    | 0.15                               | 0.15                               |
|                         |                           | allowStaminaAffectInertia              | true                               | true                               |
|                         | DrowningData              | staminaDepletionSpeed                  | 10.0                               | 10.0                               |
|                         |                           | healthDepletionSpeed                   | 10.0                               | 10.0                               |
|                         |                           | shockDepletionSpeed                    | 10.0                               | 10.0                               |
| WorldsData              |                           | lightingConfig                         | 0                                  | 0                                  |
|                         |                           | objectSpawnersArr                      | []                                 | []                                 |
|                         |                           | environmentMinTemps                    | [-3.0, -2.0, 0.0, 4.0, 9.0, ...]   | [14.0, 14.0, 14.0, 14.0, ...]      |
|                         |                           | environmentMaxTemps                    | [3.0, 5.0, 7.0, 14.0, 19.0, ...]   | [22.0, 22.0, 22.0, 22.0, ...]      |
|                         |                           | wetnessWeightModifiers                 | [1.0, 1.0, 1.33, 1.66, 2.0]        | [1.0, 1.0, 1.33, 1.66, 2.0]        |
| BaseBuildingData        | HologramData              | disableIsCollidingBBoxCheck            | true                               | true                               |
|                         |                           | disableIsCollidingPlayerCheck          | false                              | false                              |
|                         |                           | disableIsClippingRoofCheck             | false                              | false                              |
|                         |                           | disableIsBaseViableCheck               | false                              | false                              |
|                         |                           | disableIsCollidingGPlotCheck           | false                              | false                              |
|                         |                           | disableIsCollidingAngleCheck           | false                              | false                              |
|                         |                           | disableIsPlacementPermittedCheck       | false                              | false                              |
|                         |                           | disableHeightPlacementCheck            | false                              | false                              |
|                         |                           | disableIsUnderwaterCheck               | false                              | false                              |
|                         |                           | disableIsInTerrainCheck                | false                              | false                              |
|                         |                           | disallowedTypesInUnderground           | ["FenceKit", "TerritoryFlagKit", ...] | ["FenceKit", "TerritoryFlagKit", ...] |
|                         | ConstructionData          | disablePerformRoofCheck                | false                              | false                              |
|                         |                           | disableIsCollidingCheck                | false                              | false                              |
|                         |                           | disableDistanceCheck                   | false                              | false                              |
| UIData                  |                           | use3DMap                               | false                              | false                              |
|                         | HitIndicationData         | hitDirectionOverrideEnabled            | false                              | false                              |
|                         |                           | hitDirectionBehaviour                  | 1                                  | 1                                  |
|                         |                           | hitDirectionStyle                      | 0                                  | 0                                  |
|                         |                           | hitDirectionIndicatorColorStr          | "0xffbb0a1e"                       | "0xffbb0a1e"                       |
|                         |                           | hitDirectionMaxDuration                | 2.0                                | 2.0                                |
|                         |                           | hitDirectionBreakPointRelative         | 0.2                                | 0.2                                |
|                         |                           | hitDirectionScatter                    | 10.0                               | 10.0                               |
|                         |                           | hitIndicationPostProcessEnabled        | true                               | true                               |
| MapData                 |                           | ignoreMapOwnership                     | false                              | false                              |
|                         |                           | ignoreNavItemsOwnership                | false                              | false                              |
|                         |                           | displayPlayerPosition                  | false                              | false                              |
|                         |                           | displayNavInfo                         | true                               | true                               |

 - **cfgspawnabletypes.xml**\
	**Referencia**: Bohemia não documentou "Tem que adivinhar"\
	Arquivo responsável pelos items que vem atachados nos items da type.xml assim que spawnam\
	<font color="green">Conferir e ajustar conforme a economia de cada servidor.</font>

 - **cfgrandompresets.xml**\
	**Referencia**: Bohemia não documentou "Tem que adivinhar"\
	Arquivo responsável por presset's de loots que podem ser usados na cfgspawnabletypes.xml para definir um bloco de itens que será spawnado dentro de algum item Ex: se vc colocar um dos pressets definidos na cfgrandompresets.xml em um item da cfgspawnabletypes.xml como por exemplo em um zumbi, este zumbi tem chance de dropar estes items ao morrer. Pode ser usado em mochilas por exemplo para determinar quais itens vem dentro da mochila quando a mochila spawnar. 
	<font color="green">Conferir e ajustar conforme a economia de cada servidor.</font>

 - **cfgundergroundtriggers.json**\
	**Referencia**: [Bohemia Link](https://community.bistudio.com/wiki/DayZ:Underground_Areas_Configuration)
	Arquivo responsável pelas triggers de áreas onde o ambiente tem que escurecer. 
	<font color="green">Conferir e ajustar conforme a economia de cada servidor.</font>


 - **init.c**\
	**Referencia**: [Bohemia Link](https://community.bistudio.com/wiki/DayZ:Underground_Areas_Configuration)
	Arquivo obrigatório da missão onde é possivel dar override em algumas funções do servidor e do cliente.
	Nos servidores OrigemZ, usamos para modificar roupas e o quanto de comida, bebida o personagem nasce, além de setar a roupa inicial ao respawnar.  após a versão 1.24 você pode fazer isso criando arquivos de presset e adicionando o caminho na cfggameplay.json conforme esta [documentação](https://community.bistudio.com/wiki/DayZ:Spawning_Gear_Configuration)
	
	<font color="green">Sobrescrever a função 'StartingEquipSetup' conforme abaixo garante que o personagem respawne com a camisa do OrigemZ além de setar a agua e a comida em 1200. Esta config é padrão dos servidores vanilla+ </font>
```csharp
override void StartingEquipSetup(PlayerBase player, bool clothesChosen)
{   
    player.ClearInventory();          // LIMPAR INVENTÁRIO INICIAL
    
    // ROUPAS
    string PantstArray[] = {"Jeans_Black", "JumpsuitPants_Green", "JumpsuitPants_Grey"};
    string ShoesArray[] = {"AthleticShoes_Black", "AthleticShoes_Grey", "AthleticShoes_Green", "AthleticShoes_Brown"};       
    player.GetInventory().CreateInInventory("OZ_Tshirt_Black");
    player.GetInventory().CreateInInventory(PantstArray[Math.RandomInt(0, 3)]);
    player.GetInventory().CreateInInventory(ShoesArray[Math.RandomInt(0, 4)]);
    
    // ITEMS
    string ChemlightArray[] = {"Chemlight_White", "Chemlight_Yellow", "Chemlight_Green", "Chemlight_Red"};
    string FoodArray[] = {"TacticalBaconCan_Opened", "BakedBeansCan_Opened", "Pear", "Plum", "Banana", "Orange", "Apple"};       
    string DrinkArray[] = {"SodaCan_Cola", "SodaCan_Pipsi", "SodaCan_Spite", "SodaCan_Kvass", "SodaCan_Fronta"};           
    player.GetInventory().CreateInInventory("SteakKnife");
    player.GetInventory().CreateInInventory("BandageDressing");                
    player.GetInventory().CreateInInventory(FoodArray[Math.RandomInt(0, 7)]);
    player.GetInventory().CreateInInventory(DrinkArray[Math.RandomInt(0, 5)]);
    
    player.GetStatEnergy().Set(1200); // FOME INICIAL
    player.GetStatWater().Set(1200);  // SEDE INICIAL
}
```

## Arquivos do Expansion na missão que precisam ser revisados

**Diretório Raiz:** mpmissions\nomedamissao\expansion\settings\
Esta pasta contem todas as configs específicas do expansion que ficam dentro da missão, porem nem todos os arquivos precisam ser revisados, somente os que vou citar aqui que são de extrema importância, explicando o porque de cada um deles, inclusive para evitar incompatibilidade com outros mods.

 - **Arquivo:** BaseBuildingSettings.json
O arquivo é responsável pelas configurações referentes a construção, e todos os parâmetros precisam ser revisados é de extrema importância para funcionamento junto com sistema de Raid do OrigemZ.

 **Arquivos de configuração dos servidores OrigemZ:**
| Arquivo                  | Vanilla+	 | Fullmod	   | Referencia
|--------------------------|-------------|-------------|-------------|
| BaseBuildingSettings     | [Link](https://github.com/SigWars/Wiki/blob/main/expansion/settings/BaseBuildingSettings_Vanilla.json)     	 | [Link](https://github.com/SigWars/Wiki/blob/main/expansion/settings/BaseBuildingSettings_FullMod.json)		   | [Link](https://github.com/salutesh/DayZ-Expansion-Scripts/wiki/%5BServer-Hosting%5D-BaseBuildingSettings)|
