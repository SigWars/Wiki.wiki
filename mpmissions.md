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

 - **economy.xml**
 <font color="red">Não precisa de verificação.</font>

 - **events.xml**
	 <font color="green">Precisa verificar os eventos ativos, desativar os eventos que não serão usados e ativar somente os que serão usados.</font>
	 
	 
	**Obs:** Este arquivo tem ligação direta com arquivo **cfgeventspawns.xml** sendo ele o responsável pelas posições onde estes eventos possivelmente irão spawnar. é importante lembrar que este arquivo tem seus próprios parâmetros, para isso segue o link [Economia Explicada](https://github.com/SigWars/DayzXboxConfigTutorial)

 - **globals.xml**
 <font color="green">Verificar todas os parametros conforme abaixo:</font>
Referencia: [Bohemia Link](https://community.bistudio.com/wiki/DayZ:Central_Economy_Configuration)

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

 - **messages.xml**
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

![enter image description here](https://media.discordapp.net/attachments/1126289985960681544/1281328553572569148/image.png?ex=66db51b5&is=66da0035&hm=2f935daec70902767e4600f7a22418e71fe03160f5dcb9a68f9af26287ec7cfc&=&format=webp&quality=lossless)

 - **cfgeffectarea.json**
	**Referencia**: [Bohemia](https://community.bistudio.com/wiki/DayZ:Contaminated_Areas_Configuration)
	Arquivo responsável pelas zonas toxicas do servidor.
	<font color="green">Verificar Raio e localização.</font>

 - **cfgeventgroups.xml**
	**Referencia**: Bohemia não documentou "Tem que adivinhar"
	Arquivo responsável pelo grupo de objetos que spawnam nos eventos como Train Crash, Comboios, Car crash etc, as posições são baseadas na posição do evento.
	<font color="red">Não precisa de verificação a menos que seja criado um evento customizado.</font>
		


	