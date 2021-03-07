SpawnGroup SubtypeId naming scheme: (NPC-[MOD]) [Name], ex `(NPC-GVE) Boss Donnager`

SpawnGroup Defaults example

```xml
		<SpawnGroup>
			<Id>
				<TypeId>SpawnGroupDefinition</TypeId> <!--Do Not Edit-->
				<SubtypeId>(NPC-GVE) Boss Donnager</SubtypeId>
			</Id>
			<Description>

			[Modular Encounters SpawnGroup]
			
			[BossEncounterSpace:true]
			[SpaceRandomEncounter:false]
			[RivalAiSpawn:true]
			[FactionOwner:SPRT]
			
			[Territory:Stalinium Asteroid Territory]
			[MaxDistanceFromTerritoryCenter:10000]
			
			[UseRivalAi:true]
			[RivalAiReplaceRemoteControl:true]
			[DisableDampeners:true]
			[ReplenishSystems:true]
			[UniqueEncounter:true]
			[ShiftBlockColorsHue:true]
			[RandomHueShift:true]
			[GridsAreDestructable:true]
			[GridsAreEditable:false]
			[ForceStaticGrid:false]
			[BlockDamageModifier:100]
			
			[ChangeTurretSettings:true]
			[TurretRange:800]
			[TurretIdleRotation:false]
			[TurretTargetMeteors:false]
			[TurretTargetMissiles:false]
			[TurretTargetCharacters:true]
			[TurretTargetSmallGrids:true]
			[TurretTargetLargeGrids:true]
			[TurretTargetStations:true]
			[TurretTargetNeutrals:true]
			
			[UseRandomNameGenerator:true]
			[RandomGridNamePattern: Donnager GreekLetter RandomNumber-RandomChar]
			[ReplaceAntennaNameWithRandomizedName:NPC Antenna]
			[IgnoreCleanupRules:true]
			[DisableBlocksWithName:Beacon,NPC Beacon,Beacon 1,Beacon 2, Disposable Beacon,Disposable Beacon 2]
			[AllowPartialNames:true]	
			[BossCustomAnnounceEnable:true]
			[BossCustomAnnounceAuthor:GVE+ Listening Post]
			[BossCustomAnnounceMessage:Pirate Activity Alert in Stalinium Nebula]
			[BossCustomGPSLabel:Pirate Activity Alert]
			
			</Description>
			<Icon>Textures\GUI\Icons\Fake.dds</Icon>  <!--Do Not Edit-->
			<IsPirate>true</IsPirate>
			<Frequency>2.0</Frequency>
			<Prefabs>
				<Prefab SubtypeId="GVE-NPC Donnager">
					<Position>
						<X>0.0</X>
						<Y>0.0</Y>
						<Z>0.0</Z>
					</Position>
					<Speed>50</Speed>
					<Behaviour>GVE-RE-Boss-Donnager-Behavior-Start</Behaviour>
				</Prefab>
			</Prefabs>
		</SpawnGroup>
```

Territory example:
```xml
		<SpawnGroup>
		   <Id>
			  <TypeId>SpawnGroupDefinition</TypeId>
			  <SubtypeId>(NPC-GVE) Inner Worlds Territory</SubtypeId>
		   </Id>
		   <Description>

		   [Modular Encounters Territory]
		   
		   [Name:Inner Worlds Territory]
		   [Type:Static]
		   [Radius:4000000]
		   [CoordsX:0]
		   [CoordsY:0]
		   [CoordsZ:0]
		   [AnnounceArriveDepart:true]
		   [CustomArriveMessage:Returning to inner worlds region.]
		   [CustomDepartMessage:Approaching deep space. Beware of unknown dangers.]

		   </Description>
		   <Icon>Textures\GUI\Icons\Fake.dds</Icon>
		   <Frequency>30.0</Frequency>
		   <IsPirate>true</IsPirate>
		   <Prefabs>
			  <Prefab SubtypeId="GVE-NPC Player Announcer">
				 <Position>
					<X>0.0</X>
					<Y>0.0</Y>
					<Z>0.0</Z>
				 </Position>
				 <BeaconText>Super Gremlin</BeaconText>
				 <Speed>0</Speed>
			  </Prefab>
		   </Prefabs>
		</SpawnGroup>
```