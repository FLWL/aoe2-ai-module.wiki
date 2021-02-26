# Protocol Documentation
<a name="top"></a>

## Table of Contents

- [protos/expert/fact/fact.proto](#protos/expert/fact/fact.proto)
    - [AttackSoldierCount](#protos.expert.fact.AttackSoldierCount)
    - [AttackSoldierCountResult](#protos.expert.fact.AttackSoldierCountResult)
    - [AttackWarboatCount](#protos.expert.fact.AttackWarboatCount)
    - [AttackWarboatCountResult](#protos.expert.fact.AttackWarboatCountResult)
    - [BuildingAvailable](#protos.expert.fact.BuildingAvailable)
    - [BuildingAvailableResult](#protos.expert.fact.BuildingAvailableResult)
    - [BuildingCount](#protos.expert.fact.BuildingCount)
    - [BuildingCountResult](#protos.expert.fact.BuildingCountResult)
    - [BuildingCountTotal](#protos.expert.fact.BuildingCountTotal)
    - [BuildingCountTotalResult](#protos.expert.fact.BuildingCountTotalResult)
    - [BuildingTypeCount](#protos.expert.fact.BuildingTypeCount)
    - [BuildingTypeCountResult](#protos.expert.fact.BuildingTypeCountResult)
    - [BuildingTypeCountTotal](#protos.expert.fact.BuildingTypeCountTotal)
    - [BuildingTypeCountTotalResult](#protos.expert.fact.BuildingTypeCountTotalResult)
    - [CanAffordBuilding](#protos.expert.fact.CanAffordBuilding)
    - [CanAffordBuildingResult](#protos.expert.fact.CanAffordBuildingResult)
    - [CanAffordCompleteWall](#protos.expert.fact.CanAffordCompleteWall)
    - [CanAffordCompleteWallResult](#protos.expert.fact.CanAffordCompleteWallResult)
    - [CanAffordResearch](#protos.expert.fact.CanAffordResearch)
    - [CanAffordResearchResult](#protos.expert.fact.CanAffordResearchResult)
    - [CanAffordUnit](#protos.expert.fact.CanAffordUnit)
    - [CanAffordUnitResult](#protos.expert.fact.CanAffordUnitResult)
    - [CanBuild](#protos.expert.fact.CanBuild)
    - [CanBuildGate](#protos.expert.fact.CanBuildGate)
    - [CanBuildGateResult](#protos.expert.fact.CanBuildGateResult)
    - [CanBuildGateWithEscrow](#protos.expert.fact.CanBuildGateWithEscrow)
    - [CanBuildGateWithEscrowResult](#protos.expert.fact.CanBuildGateWithEscrowResult)
    - [CanBuildResult](#protos.expert.fact.CanBuildResult)
    - [CanBuildWall](#protos.expert.fact.CanBuildWall)
    - [CanBuildWallResult](#protos.expert.fact.CanBuildWallResult)
    - [CanBuildWallWithEscrow](#protos.expert.fact.CanBuildWallWithEscrow)
    - [CanBuildWallWithEscrowResult](#protos.expert.fact.CanBuildWallWithEscrowResult)
    - [CanBuildWithEscrow](#protos.expert.fact.CanBuildWithEscrow)
    - [CanBuildWithEscrowResult](#protos.expert.fact.CanBuildWithEscrowResult)
    - [CanBuyCommodity](#protos.expert.fact.CanBuyCommodity)
    - [CanBuyCommodityResult](#protos.expert.fact.CanBuyCommodityResult)
    - [CanResearch](#protos.expert.fact.CanResearch)
    - [CanResearchResult](#protos.expert.fact.CanResearchResult)
    - [CanResearchWithEscrow](#protos.expert.fact.CanResearchWithEscrow)
    - [CanResearchWithEscrowResult](#protos.expert.fact.CanResearchWithEscrowResult)
    - [CanSellCommodity](#protos.expert.fact.CanSellCommodity)
    - [CanSellCommodityResult](#protos.expert.fact.CanSellCommodityResult)
    - [CanSpy](#protos.expert.fact.CanSpy)
    - [CanSpyResult](#protos.expert.fact.CanSpyResult)
    - [CanSpyWithEscrow](#protos.expert.fact.CanSpyWithEscrow)
    - [CanSpyWithEscrowResult](#protos.expert.fact.CanSpyWithEscrowResult)
    - [CanTrain](#protos.expert.fact.CanTrain)
    - [CanTrainResult](#protos.expert.fact.CanTrainResult)
    - [CanTrainWithEscrow](#protos.expert.fact.CanTrainWithEscrow)
    - [CanTrainWithEscrowResult](#protos.expert.fact.CanTrainWithEscrowResult)
    - [CcPlayersBuildingCount](#protos.expert.fact.CcPlayersBuildingCount)
    - [CcPlayersBuildingCountResult](#protos.expert.fact.CcPlayersBuildingCountResult)
    - [CcPlayersBuildingTypeCount](#protos.expert.fact.CcPlayersBuildingTypeCount)
    - [CcPlayersBuildingTypeCountResult](#protos.expert.fact.CcPlayersBuildingTypeCountResult)
    - [CcPlayersUnitCount](#protos.expert.fact.CcPlayersUnitCount)
    - [CcPlayersUnitCountResult](#protos.expert.fact.CcPlayersUnitCountResult)
    - [CcPlayersUnitTypeCount](#protos.expert.fact.CcPlayersUnitTypeCount)
    - [CcPlayersUnitTypeCountResult](#protos.expert.fact.CcPlayersUnitTypeCountResult)
    - [CheatsEnabled](#protos.expert.fact.CheatsEnabled)
    - [CheatsEnabledResult](#protos.expert.fact.CheatsEnabledResult)
    - [CivSelected](#protos.expert.fact.CivSelected)
    - [CivSelectedResult](#protos.expert.fact.CivSelectedResult)
    - [CivilianPopulation](#protos.expert.fact.CivilianPopulation)
    - [CivilianPopulationResult](#protos.expert.fact.CivilianPopulationResult)
    - [CommodityBuyingPrice](#protos.expert.fact.CommodityBuyingPrice)
    - [CommodityBuyingPriceResult](#protos.expert.fact.CommodityBuyingPriceResult)
    - [CommoditySellingPrice](#protos.expert.fact.CommoditySellingPrice)
    - [CommoditySellingPriceResult](#protos.expert.fact.CommoditySellingPriceResult)
    - [CurrentAge](#protos.expert.fact.CurrentAge)
    - [CurrentAgeResult](#protos.expert.fact.CurrentAgeResult)
    - [CurrentAgeTime](#protos.expert.fact.CurrentAgeTime)
    - [CurrentAgeTimeResult](#protos.expert.fact.CurrentAgeTimeResult)
    - [CurrentScore](#protos.expert.fact.CurrentScore)
    - [CurrentScoreResult](#protos.expert.fact.CurrentScoreResult)
    - [DeathMatchGame](#protos.expert.fact.DeathMatchGame)
    - [DeathMatchGameResult](#protos.expert.fact.DeathMatchGameResult)
    - [DefendSoldierCount](#protos.expert.fact.DefendSoldierCount)
    - [DefendSoldierCountResult](#protos.expert.fact.DefendSoldierCountResult)
    - [DefendWarboatCount](#protos.expert.fact.DefendWarboatCount)
    - [DefendWarboatCountResult](#protos.expert.fact.DefendWarboatCountResult)
    - [Difficulty](#protos.expert.fact.Difficulty)
    - [DifficultyResult](#protos.expert.fact.DifficultyResult)
    - [Doctrine](#protos.expert.fact.Doctrine)
    - [DoctrineResult](#protos.expert.fact.DoctrineResult)
    - [DropsiteMinDistance](#protos.expert.fact.DropsiteMinDistance)
    - [DropsiteMinDistanceResult](#protos.expert.fact.DropsiteMinDistanceResult)
    - [EndingAge](#protos.expert.fact.EndingAge)
    - [EndingAgeResult](#protos.expert.fact.EndingAgeResult)
    - [EnemyBuildingsInTown](#protos.expert.fact.EnemyBuildingsInTown)
    - [EnemyBuildingsInTownResult](#protos.expert.fact.EnemyBuildingsInTownResult)
    - [EnemyCapturedRelics](#protos.expert.fact.EnemyCapturedRelics)
    - [EnemyCapturedRelicsResult](#protos.expert.fact.EnemyCapturedRelicsResult)
    - [EscrowAmount](#protos.expert.fact.EscrowAmount)
    - [EscrowAmountResult](#protos.expert.fact.EscrowAmountResult)
    - [EventDetected](#protos.expert.fact.EventDetected)
    - [EventDetectedResult](#protos.expert.fact.EventDetectedResult)
    - [False](#protos.expert.fact.False)
    - [FalseResult](#protos.expert.fact.FalseResult)
    - [FeCanBuildAtPoint](#protos.expert.fact.FeCanBuildAtPoint)
    - [FeCanBuildAtPointResult](#protos.expert.fact.FeCanBuildAtPointResult)
    - [FeSubGameType](#protos.expert.fact.FeSubGameType)
    - [FeSubGameTypeResult](#protos.expert.fact.FeSubGameTypeResult)
    - [FoodAmount](#protos.expert.fact.FoodAmount)
    - [FoodAmountResult](#protos.expert.fact.FoodAmountResult)
    - [GameTime](#protos.expert.fact.GameTime)
    - [GameTimeResult](#protos.expert.fact.GameTimeResult)
    - [GameType](#protos.expert.fact.GameType)
    - [GameTypeResult](#protos.expert.fact.GameTypeResult)
    - [GateCount](#protos.expert.fact.GateCount)
    - [GateCountResult](#protos.expert.fact.GateCountResult)
    - [Goal](#protos.expert.fact.Goal)
    - [GoalList](#protos.expert.fact.GoalList)
    - [GoalListResult](#protos.expert.fact.GoalListResult)
    - [GoalResult](#protos.expert.fact.GoalResult)
    - [GoldAmount](#protos.expert.fact.GoldAmount)
    - [GoldAmountResult](#protos.expert.fact.GoldAmountResult)
    - [HoldKohRuin](#protos.expert.fact.HoldKohRuin)
    - [HoldKohRuinResult](#protos.expert.fact.HoldKohRuinResult)
    - [HoldRelics](#protos.expert.fact.HoldRelics)
    - [HoldRelicsResult](#protos.expert.fact.HoldRelicsResult)
    - [HousingHeadroom](#protos.expert.fact.HousingHeadroom)
    - [HousingHeadroomResult](#protos.expert.fact.HousingHeadroomResult)
    - [IdleFarmCount](#protos.expert.fact.IdleFarmCount)
    - [IdleFarmCountResult](#protos.expert.fact.IdleFarmCountResult)
    - [MapSize](#protos.expert.fact.MapSize)
    - [MapSizeResult](#protos.expert.fact.MapSizeResult)
    - [MapType](#protos.expert.fact.MapType)
    - [MapTypeResult](#protos.expert.fact.MapTypeResult)
    - [MilitaryPopulation](#protos.expert.fact.MilitaryPopulation)
    - [MilitaryPopulationResult](#protos.expert.fact.MilitaryPopulationResult)
    - [ModMapDimensions](#protos.expert.fact.ModMapDimensions)
    - [ModMapDimensionsResult](#protos.expert.fact.ModMapDimensionsResult)
    - [ModMapTiles](#protos.expert.fact.ModMapTiles)
    - [ModMapTilesResult](#protos.expert.fact.ModMapTilesResult)
    - [PlayerComputer](#protos.expert.fact.PlayerComputer)
    - [PlayerComputerResult](#protos.expert.fact.PlayerComputerResult)
    - [PlayerHuman](#protos.expert.fact.PlayerHuman)
    - [PlayerHumanResult](#protos.expert.fact.PlayerHumanResult)
    - [PlayerInGame](#protos.expert.fact.PlayerInGame)
    - [PlayerInGameResult](#protos.expert.fact.PlayerInGameResult)
    - [PlayerNumber](#protos.expert.fact.PlayerNumber)
    - [PlayerNumberResult](#protos.expert.fact.PlayerNumberResult)
    - [PlayerResigned](#protos.expert.fact.PlayerResigned)
    - [PlayerResignedResult](#protos.expert.fact.PlayerResignedResult)
    - [PlayerValid](#protos.expert.fact.PlayerValid)
    - [PlayerValidResult](#protos.expert.fact.PlayerValidResult)
    - [PlayersAchievements](#protos.expert.fact.PlayersAchievements)
    - [PlayersAchievementsResult](#protos.expert.fact.PlayersAchievementsResult)
    - [PlayersBuildingCount](#protos.expert.fact.PlayersBuildingCount)
    - [PlayersBuildingCountResult](#protos.expert.fact.PlayersBuildingCountResult)
    - [PlayersBuildingTypeCount](#protos.expert.fact.PlayersBuildingTypeCount)
    - [PlayersBuildingTypeCountResult](#protos.expert.fact.PlayersBuildingTypeCountResult)
    - [PlayersCiv](#protos.expert.fact.PlayersCiv)
    - [PlayersCivResult](#protos.expert.fact.PlayersCivResult)
    - [PlayersCivilianPopulation](#protos.expert.fact.PlayersCivilianPopulation)
    - [PlayersCivilianPopulationResult](#protos.expert.fact.PlayersCivilianPopulationResult)
    - [PlayersCurrentAge](#protos.expert.fact.PlayersCurrentAge)
    - [PlayersCurrentAgeResult](#protos.expert.fact.PlayersCurrentAgeResult)
    - [PlayersCurrentAgeTime](#protos.expert.fact.PlayersCurrentAgeTime)
    - [PlayersCurrentAgeTimeResult](#protos.expert.fact.PlayersCurrentAgeTimeResult)
    - [PlayersMilitaryPopulation](#protos.expert.fact.PlayersMilitaryPopulation)
    - [PlayersMilitaryPopulationResult](#protos.expert.fact.PlayersMilitaryPopulationResult)
    - [PlayersPopulation](#protos.expert.fact.PlayersPopulation)
    - [PlayersPopulationResult](#protos.expert.fact.PlayersPopulationResult)
    - [PlayersScore](#protos.expert.fact.PlayersScore)
    - [PlayersScoreResult](#protos.expert.fact.PlayersScoreResult)
    - [PlayersStance](#protos.expert.fact.PlayersStance)
    - [PlayersStanceResult](#protos.expert.fact.PlayersStanceResult)
    - [PlayersTribute](#protos.expert.fact.PlayersTribute)
    - [PlayersTributeMemory](#protos.expert.fact.PlayersTributeMemory)
    - [PlayersTributeMemoryResult](#protos.expert.fact.PlayersTributeMemoryResult)
    - [PlayersTributeResult](#protos.expert.fact.PlayersTributeResult)
    - [PlayersUnitCount](#protos.expert.fact.PlayersUnitCount)
    - [PlayersUnitCountResult](#protos.expert.fact.PlayersUnitCountResult)
    - [PlayersUnitTypeCount](#protos.expert.fact.PlayersUnitTypeCount)
    - [PlayersUnitTypeCountResult](#protos.expert.fact.PlayersUnitTypeCountResult)
    - [Population](#protos.expert.fact.Population)
    - [PopulationCap](#protos.expert.fact.PopulationCap)
    - [PopulationCapResult](#protos.expert.fact.PopulationCapResult)
    - [PopulationHeadroom](#protos.expert.fact.PopulationHeadroom)
    - [PopulationHeadroomResult](#protos.expert.fact.PopulationHeadroomResult)
    - [PopulationResult](#protos.expert.fact.PopulationResult)
    - [RandomNumber](#protos.expert.fact.RandomNumber)
    - [RandomNumberResult](#protos.expert.fact.RandomNumberResult)
    - [RegicideGame](#protos.expert.fact.RegicideGame)
    - [RegicideGameResult](#protos.expert.fact.RegicideGameResult)
    - [ResearchAvailable](#protos.expert.fact.ResearchAvailable)
    - [ResearchAvailableResult](#protos.expert.fact.ResearchAvailableResult)
    - [ResearchCompleted](#protos.expert.fact.ResearchCompleted)
    - [ResearchCompletedResult](#protos.expert.fact.ResearchCompletedResult)
    - [ResourceFound](#protos.expert.fact.ResourceFound)
    - [ResourceFoundResult](#protos.expert.fact.ResourceFoundResult)
    - [SharedGoal](#protos.expert.fact.SharedGoal)
    - [SharedGoalResult](#protos.expert.fact.SharedGoalResult)
    - [SheepAndForageTooFar](#protos.expert.fact.SheepAndForageTooFar)
    - [SheepAndForageTooFarResult](#protos.expert.fact.SheepAndForageTooFarResult)
    - [SoldierCount](#protos.expert.fact.SoldierCount)
    - [SoldierCountResult](#protos.expert.fact.SoldierCountResult)
    - [StanceToward](#protos.expert.fact.StanceToward)
    - [StanceTowardResult](#protos.expert.fact.StanceTowardResult)
    - [StartingAge](#protos.expert.fact.StartingAge)
    - [StartingAgeResult](#protos.expert.fact.StartingAgeResult)
    - [StartingResources](#protos.expert.fact.StartingResources)
    - [StartingResourcesResult](#protos.expert.fact.StartingResourcesResult)
    - [StoneAmount](#protos.expert.fact.StoneAmount)
    - [StoneAmountResult](#protos.expert.fact.StoneAmountResult)
    - [StrategicNumber](#protos.expert.fact.StrategicNumber)
    - [StrategicNumberList](#protos.expert.fact.StrategicNumberList)
    - [StrategicNumberListResult](#protos.expert.fact.StrategicNumberListResult)
    - [StrategicNumberResult](#protos.expert.fact.StrategicNumberResult)
    - [TauntDetected](#protos.expert.fact.TauntDetected)
    - [TauntDetectedResult](#protos.expert.fact.TauntDetectedResult)
    - [Tile](#protos.expert.fact.Tile)
    - [TimerTriggered](#protos.expert.fact.TimerTriggered)
    - [TimerTriggeredResult](#protos.expert.fact.TimerTriggeredResult)
    - [TownUnderAttack](#protos.expert.fact.TownUnderAttack)
    - [TownUnderAttackResult](#protos.expert.fact.TownUnderAttackResult)
    - [TraceFact](#protos.expert.fact.TraceFact)
    - [TraceFactResult](#protos.expert.fact.TraceFactResult)
    - [True](#protos.expert.fact.True)
    - [TrueResult](#protos.expert.fact.TrueResult)
    - [UnitAvailable](#protos.expert.fact.UnitAvailable)
    - [UnitAvailableResult](#protos.expert.fact.UnitAvailableResult)
    - [UnitCount](#protos.expert.fact.UnitCount)
    - [UnitCountResult](#protos.expert.fact.UnitCountResult)
    - [UnitCountTotal](#protos.expert.fact.UnitCountTotal)
    - [UnitCountTotalResult](#protos.expert.fact.UnitCountTotalResult)
    - [UnitTypeCount](#protos.expert.fact.UnitTypeCount)
    - [UnitTypeCountResult](#protos.expert.fact.UnitTypeCountResult)
    - [UnitTypeCountTotal](#protos.expert.fact.UnitTypeCountTotal)
    - [UnitTypeCountTotalResult](#protos.expert.fact.UnitTypeCountTotalResult)
    - [UpAlliedGoal](#protos.expert.fact.UpAlliedGoal)
    - [UpAlliedGoalResult](#protos.expert.fact.UpAlliedGoalResult)
    - [UpAlliedResourceAmount](#protos.expert.fact.UpAlliedResourceAmount)
    - [UpAlliedResourceAmountResult](#protos.expert.fact.UpAlliedResourceAmountResult)
    - [UpAlliedResourcePercent](#protos.expert.fact.UpAlliedResourcePercent)
    - [UpAlliedResourcePercentResult](#protos.expert.fact.UpAlliedResourcePercentResult)
    - [UpAlliedSn](#protos.expert.fact.UpAlliedSn)
    - [UpAlliedSnResult](#protos.expert.fact.UpAlliedSnResult)
    - [UpAttackerClass](#protos.expert.fact.UpAttackerClass)
    - [UpAttackerClassResult](#protos.expert.fact.UpAttackerClassResult)
    - [UpBuildingTypeInTown](#protos.expert.fact.UpBuildingTypeInTown)
    - [UpBuildingTypeInTownResult](#protos.expert.fact.UpBuildingTypeInTownResult)
    - [UpCanBuild](#protos.expert.fact.UpCanBuild)
    - [UpCanBuildLine](#protos.expert.fact.UpCanBuildLine)
    - [UpCanBuildLineResult](#protos.expert.fact.UpCanBuildLineResult)
    - [UpCanBuildResult](#protos.expert.fact.UpCanBuildResult)
    - [UpCanResearch](#protos.expert.fact.UpCanResearch)
    - [UpCanResearchResult](#protos.expert.fact.UpCanResearchResult)
    - [UpCanSearch](#protos.expert.fact.UpCanSearch)
    - [UpCanSearchResult](#protos.expert.fact.UpCanSearchResult)
    - [UpCanTrain](#protos.expert.fact.UpCanTrain)
    - [UpCanTrainResult](#protos.expert.fact.UpCanTrainResult)
    - [UpDefenderCount](#protos.expert.fact.UpDefenderCount)
    - [UpDefenderCountResult](#protos.expert.fact.UpDefenderCountResult)
    - [UpEnemyBuildingsInTown](#protos.expert.fact.UpEnemyBuildingsInTown)
    - [UpEnemyBuildingsInTownResult](#protos.expert.fact.UpEnemyBuildingsInTownResult)
    - [UpEnemyUnitsInTown](#protos.expert.fact.UpEnemyUnitsInTown)
    - [UpEnemyUnitsInTownResult](#protos.expert.fact.UpEnemyUnitsInTownResult)
    - [UpEnemyVillagersInTown](#protos.expert.fact.UpEnemyVillagersInTown)
    - [UpEnemyVillagersInTownResult](#protos.expert.fact.UpEnemyVillagersInTownResult)
    - [UpGaiaTypeCount](#protos.expert.fact.UpGaiaTypeCount)
    - [UpGaiaTypeCountResult](#protos.expert.fact.UpGaiaTypeCountResult)
    - [UpGaiaTypeCountTotal](#protos.expert.fact.UpGaiaTypeCountTotal)
    - [UpGaiaTypeCountTotalResult](#protos.expert.fact.UpGaiaTypeCountTotalResult)
    - [UpGroupSize](#protos.expert.fact.UpGroupSize)
    - [UpGroupSizeResult](#protos.expert.fact.UpGroupSizeResult)
    - [UpIdleUnitCount](#protos.expert.fact.UpIdleUnitCount)
    - [UpIdleUnitCountResult](#protos.expert.fact.UpIdleUnitCountResult)
    - [UpObjectData](#protos.expert.fact.UpObjectData)
    - [UpObjectDataList](#protos.expert.fact.UpObjectDataList)
    - [UpObjectDataListResult](#protos.expert.fact.UpObjectDataListResult)
    - [UpObjectDataResult](#protos.expert.fact.UpObjectDataResult)
    - [UpObjectTargetData](#protos.expert.fact.UpObjectTargetData)
    - [UpObjectTargetDataResult](#protos.expert.fact.UpObjectTargetDataResult)
    - [UpObjectTypeCount](#protos.expert.fact.UpObjectTypeCount)
    - [UpObjectTypeCountResult](#protos.expert.fact.UpObjectTypeCountResult)
    - [UpObjectTypeCountTotal](#protos.expert.fact.UpObjectTypeCountTotal)
    - [UpObjectTypeCountTotalResult](#protos.expert.fact.UpObjectTypeCountTotalResult)
    - [UpPathDistance](#protos.expert.fact.UpPathDistance)
    - [UpPathDistanceResult](#protos.expert.fact.UpPathDistanceResult)
    - [UpPendingObjects](#protos.expert.fact.UpPendingObjects)
    - [UpPendingObjectsResult](#protos.expert.fact.UpPendingObjectsResult)
    - [UpPendingPlacement](#protos.expert.fact.UpPendingPlacement)
    - [UpPendingPlacementResult](#protos.expert.fact.UpPendingPlacementResult)
    - [UpPlayerDistance](#protos.expert.fact.UpPlayerDistance)
    - [UpPlayerDistanceResult](#protos.expert.fact.UpPlayerDistanceResult)
    - [UpPlayersInGame](#protos.expert.fact.UpPlayersInGame)
    - [UpPlayersInGameResult](#protos.expert.fact.UpPlayersInGameResult)
    - [UpPointContains](#protos.expert.fact.UpPointContains)
    - [UpPointContainsResult](#protos.expert.fact.UpPointContainsResult)
    - [UpPointDistance](#protos.expert.fact.UpPointDistance)
    - [UpPointDistanceResult](#protos.expert.fact.UpPointDistanceResult)
    - [UpPointElevation](#protos.expert.fact.UpPointElevation)
    - [UpPointElevationResult](#protos.expert.fact.UpPointElevationResult)
    - [UpPointExplored](#protos.expert.fact.UpPointExplored)
    - [UpPointExploredResult](#protos.expert.fact.UpPointExploredResult)
    - [UpPointTerrain](#protos.expert.fact.UpPointTerrain)
    - [UpPointTerrainResult](#protos.expert.fact.UpPointTerrainResult)
    - [UpPointZone](#protos.expert.fact.UpPointZone)
    - [UpPointZoneResult](#protos.expert.fact.UpPointZoneResult)
    - [UpProjectileDetected](#protos.expert.fact.UpProjectileDetected)
    - [UpProjectileDetectedResult](#protos.expert.fact.UpProjectileDetectedResult)
    - [UpProjectileTarget](#protos.expert.fact.UpProjectileTarget)
    - [UpProjectileTargetResult](#protos.expert.fact.UpProjectileTargetResult)
    - [UpRemainingBoarAmount](#protos.expert.fact.UpRemainingBoarAmount)
    - [UpRemainingBoarAmountResult](#protos.expert.fact.UpRemainingBoarAmountResult)
    - [UpResearchStatus](#protos.expert.fact.UpResearchStatus)
    - [UpResearchStatusResult](#protos.expert.fact.UpResearchStatusResult)
    - [UpResourceAmount](#protos.expert.fact.UpResourceAmount)
    - [UpResourceAmountResult](#protos.expert.fact.UpResourceAmountResult)
    - [UpResourcePercent](#protos.expert.fact.UpResourcePercent)
    - [UpResourcePercentResult](#protos.expert.fact.UpResourcePercentResult)
    - [UpSearchObjectIdList](#protos.expert.fact.UpSearchObjectIdList)
    - [UpSearchObjectIdListResult](#protos.expert.fact.UpSearchObjectIdListResult)
    - [UpTimerStatus](#protos.expert.fact.UpTimerStatus)
    - [UpTimerStatusResult](#protos.expert.fact.UpTimerStatusResult)
    - [UpTrainSiteReady](#protos.expert.fact.UpTrainSiteReady)
    - [UpTrainSiteReadyResult](#protos.expert.fact.UpTrainSiteReadyResult)
    - [UpUnitTypeInTown](#protos.expert.fact.UpUnitTypeInTown)
    - [UpUnitTypeInTownResult](#protos.expert.fact.UpUnitTypeInTownResult)
    - [UpVillagerTypeInTown](#protos.expert.fact.UpVillagerTypeInTown)
    - [UpVillagerTypeInTownResult](#protos.expert.fact.UpVillagerTypeInTownResult)
    - [VictoryCondition](#protos.expert.fact.VictoryCondition)
    - [VictoryConditionResult](#protos.expert.fact.VictoryConditionResult)
    - [WallCompletedPercentage](#protos.expert.fact.WallCompletedPercentage)
    - [WallCompletedPercentageResult](#protos.expert.fact.WallCompletedPercentageResult)
    - [WallInvisiblePercentage](#protos.expert.fact.WallInvisiblePercentage)
    - [WallInvisiblePercentageResult](#protos.expert.fact.WallInvisiblePercentageResult)
    - [WarboatCount](#protos.expert.fact.WarboatCount)
    - [WarboatCountResult](#protos.expert.fact.WarboatCountResult)
    - [WoodAmount](#protos.expert.fact.WoodAmount)
    - [WoodAmountResult](#protos.expert.fact.WoodAmountResult)
  
- [Scalar Value Types](#scalar-value-types)



<a name="protos/expert/fact/fact.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## protos/expert/fact/fact.proto
Fact request and response definitions for use with Expert API subsystem `ExecuteCommandList` call.


<a name="protos.expert.fact.AttackSoldierCount"></a>

### AttackSoldierCount
Retrieve the amount of player&#39;s land military units designated as attackers.






<a name="protos.expert.fact.AttackSoldierCountResult"></a>

### AttackSoldierCountResult
Response for the `AttackSoldierCount` fact.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  | number of player&#39;s land military units designated as attackers |






<a name="protos.expert.fact.AttackWarboatCount"></a>

### AttackWarboatCount
Retrieve the amount of player&#39;s naval military units designated as attackers.






<a name="protos.expert.fact.AttackWarboatCountResult"></a>

### AttackWarboatCountResult
Response for the `AttackWarboatCount` fact.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  | number of player&#39;s naval military units designated as attackers |






<a name="protos.expert.fact.BuildingAvailable"></a>

### BuildingAvailable
Check whether a building of certain type is available. This does not check if the player has the resources to build it.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstBuildingId | [int32](#int32) |  | building type to check |






<a name="protos.expert.fact.BuildingAvailableResult"></a>

### BuildingAvailableResult
Response for the `BuildingAvailable` fact.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  | whether the given building type is available |






<a name="protos.expert.fact.BuildingCount"></a>

### BuildingCount







<a name="protos.expert.fact.BuildingCountResult"></a>

### BuildingCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.BuildingCountTotal"></a>

### BuildingCountTotal







<a name="protos.expert.fact.BuildingCountTotalResult"></a>

### BuildingCountTotalResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.BuildingTypeCount"></a>

### BuildingTypeCount



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.fact.BuildingTypeCountResult"></a>

### BuildingTypeCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.BuildingTypeCountTotal"></a>

### BuildingTypeCountTotal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.fact.BuildingTypeCountTotalResult"></a>

### BuildingTypeCountTotalResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanAffordBuilding"></a>

### CanAffordBuilding



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanAffordBuildingResult"></a>

### CanAffordBuildingResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanAffordCompleteWall"></a>

### CanAffordCompleteWall



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPerimeter | [int32](#int32) |  |  |
| inConstWallId | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanAffordCompleteWallResult"></a>

### CanAffordCompleteWallResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanAffordResearch"></a>

### CanAffordResearch



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTechId | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanAffordResearchResult"></a>

### CanAffordResearchResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanAffordUnit"></a>

### CanAffordUnit



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanAffordUnitResult"></a>

### CanAffordUnitResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanBuild"></a>

### CanBuild



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanBuildGate"></a>

### CanBuildGate



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPerimeter | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanBuildGateResult"></a>

### CanBuildGateResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanBuildGateWithEscrow"></a>

### CanBuildGateWithEscrow



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPerimeter | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanBuildGateWithEscrowResult"></a>

### CanBuildGateWithEscrowResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanBuildResult"></a>

### CanBuildResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanBuildWall"></a>

### CanBuildWall



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPerimeter | [int32](#int32) |  |  |
| inConstWallId | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanBuildWallResult"></a>

### CanBuildWallResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanBuildWallWithEscrow"></a>

### CanBuildWallWithEscrow



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPerimeter | [int32](#int32) |  |  |
| inConstWallId | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanBuildWallWithEscrowResult"></a>

### CanBuildWallWithEscrowResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanBuildWithEscrow"></a>

### CanBuildWithEscrow



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanBuildWithEscrowResult"></a>

### CanBuildWithEscrowResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanBuyCommodity"></a>

### CanBuyCommodity



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstCommodity | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanBuyCommodityResult"></a>

### CanBuyCommodityResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanResearch"></a>

### CanResearch



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTechId | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanResearchResult"></a>

### CanResearchResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanResearchWithEscrow"></a>

### CanResearchWithEscrow



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTechId | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanResearchWithEscrowResult"></a>

### CanResearchWithEscrowResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanSellCommodity"></a>

### CanSellCommodity



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstCommodity | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanSellCommodityResult"></a>

### CanSellCommodityResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanSpy"></a>

### CanSpy







<a name="protos.expert.fact.CanSpyResult"></a>

### CanSpyResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanSpyWithEscrow"></a>

### CanSpyWithEscrow







<a name="protos.expert.fact.CanSpyWithEscrowResult"></a>

### CanSpyWithEscrowResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanTrain"></a>

### CanTrain



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanTrainResult"></a>

### CanTrainResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CanTrainWithEscrow"></a>

### CanTrainWithEscrow



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |






<a name="protos.expert.fact.CanTrainWithEscrowResult"></a>

### CanTrainWithEscrowResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CcPlayersBuildingCount"></a>

### CcPlayersBuildingCount
Currently unimplemented in AoC version.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.CcPlayersBuildingCountResult"></a>

### CcPlayersBuildingCountResult
Currently unimplemented in AoC version.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.CcPlayersBuildingTypeCount"></a>

### CcPlayersBuildingTypeCount
Currently unimplemented in AoC version.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.fact.CcPlayersBuildingTypeCountResult"></a>

### CcPlayersBuildingTypeCountResult
Currently unimplemented in AoC version.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.CcPlayersUnitCount"></a>

### CcPlayersUnitCount
Currently unimplemented in AoC version.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.CcPlayersUnitCountResult"></a>

### CcPlayersUnitCountResult
Currently unimplemented in AoC version.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.CcPlayersUnitTypeCount"></a>

### CcPlayersUnitTypeCount
Currently unimplemented in AoC version.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstUnitId | [int32](#int32) |  |  |






<a name="protos.expert.fact.CcPlayersUnitTypeCountResult"></a>

### CcPlayersUnitTypeCountResult
Currently unimplemented in AoC version.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.CheatsEnabled"></a>

### CheatsEnabled







<a name="protos.expert.fact.CheatsEnabledResult"></a>

### CheatsEnabledResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.CivSelected"></a>

### CivSelected







<a name="protos.expert.fact.CivSelectedResult"></a>

### CivSelectedResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.CivilianPopulation"></a>

### CivilianPopulation







<a name="protos.expert.fact.CivilianPopulationResult"></a>

### CivilianPopulationResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.CommodityBuyingPrice"></a>

### CommodityBuyingPrice



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstCommodity | [int32](#int32) |  |  |






<a name="protos.expert.fact.CommodityBuyingPriceResult"></a>

### CommodityBuyingPriceResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.CommoditySellingPrice"></a>

### CommoditySellingPrice



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstCommodity | [int32](#int32) |  |  |






<a name="protos.expert.fact.CommoditySellingPriceResult"></a>

### CommoditySellingPriceResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.CurrentAge"></a>

### CurrentAge







<a name="protos.expert.fact.CurrentAgeResult"></a>

### CurrentAgeResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.CurrentAgeTime"></a>

### CurrentAgeTime







<a name="protos.expert.fact.CurrentAgeTimeResult"></a>

### CurrentAgeTimeResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.CurrentScore"></a>

### CurrentScore







<a name="protos.expert.fact.CurrentScoreResult"></a>

### CurrentScoreResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.DeathMatchGame"></a>

### DeathMatchGame







<a name="protos.expert.fact.DeathMatchGameResult"></a>

### DeathMatchGameResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.DefendSoldierCount"></a>

### DefendSoldierCount







<a name="protos.expert.fact.DefendSoldierCountResult"></a>

### DefendSoldierCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.DefendWarboatCount"></a>

### DefendWarboatCount







<a name="protos.expert.fact.DefendWarboatCountResult"></a>

### DefendWarboatCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.Difficulty"></a>

### Difficulty







<a name="protos.expert.fact.DifficultyResult"></a>

### DifficultyResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.Doctrine"></a>

### Doctrine



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.fact.DoctrineResult"></a>

### DoctrineResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.DropsiteMinDistance"></a>

### DropsiteMinDistance



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResource | [int32](#int32) |  |  |






<a name="protos.expert.fact.DropsiteMinDistanceResult"></a>

### DropsiteMinDistanceResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.EndingAge"></a>

### EndingAge
Only available in DE.






<a name="protos.expert.fact.EndingAgeResult"></a>

### EndingAgeResult
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.EnemyBuildingsInTown"></a>

### EnemyBuildingsInTown







<a name="protos.expert.fact.EnemyBuildingsInTownResult"></a>

### EnemyBuildingsInTownResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.EnemyCapturedRelics"></a>

### EnemyCapturedRelics







<a name="protos.expert.fact.EnemyCapturedRelicsResult"></a>

### EnemyCapturedRelicsResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.EscrowAmount"></a>

### EscrowAmount



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResource | [int32](#int32) |  |  |






<a name="protos.expert.fact.EscrowAmountResult"></a>

### EscrowAmountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.EventDetected"></a>

### EventDetected



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstEventType | [int32](#int32) |  |  |
| inConstEventId | [int32](#int32) |  |  |






<a name="protos.expert.fact.EventDetectedResult"></a>

### EventDetectedResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.False"></a>

### False







<a name="protos.expert.fact.FalseResult"></a>

### FalseResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.FeCanBuildAtPoint"></a>

### FeCanBuildAtPoint
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param1 | [int32](#int32) |  |  |
| param2 | [int32](#int32) |  |  |
| param3 | [int32](#int32) |  |  |
| param4 | [int32](#int32) |  |  |






<a name="protos.expert.fact.FeCanBuildAtPointResult"></a>

### FeCanBuildAtPointResult
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.FeSubGameType"></a>

### FeSubGameType
Only available in DE.






<a name="protos.expert.fact.FeSubGameTypeResult"></a>

### FeSubGameTypeResult
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.FoodAmount"></a>

### FoodAmount







<a name="protos.expert.fact.FoodAmountResult"></a>

### FoodAmountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.GameTime"></a>

### GameTime







<a name="protos.expert.fact.GameTimeResult"></a>

### GameTimeResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.GameType"></a>

### GameType







<a name="protos.expert.fact.GameTypeResult"></a>

### GameTypeResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.GateCount"></a>

### GateCount



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPerimeter | [int32](#int32) |  |  |






<a name="protos.expert.fact.GateCountResult"></a>

### GateCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.Goal"></a>

### Goal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstGoalId | [int32](#int32) |  |  |






<a name="protos.expert.fact.GoalList"></a>

### GoalList
Custom fact. Retrieve all goals as a list starting from index 0.






<a name="protos.expert.fact.GoalListResult"></a>

### GoalListResult
Response for the `GoalList` fact.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [sint32](#sint32) | repeated | all goals as a list starting from index 0 |






<a name="protos.expert.fact.GoalResult"></a>

### GoalResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [sint32](#sint32) |  |  |






<a name="protos.expert.fact.GoldAmount"></a>

### GoldAmount







<a name="protos.expert.fact.GoldAmountResult"></a>

### GoldAmountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.HoldKohRuin"></a>

### HoldKohRuin







<a name="protos.expert.fact.HoldKohRuinResult"></a>

### HoldKohRuinResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.HoldRelics"></a>

### HoldRelics







<a name="protos.expert.fact.HoldRelicsResult"></a>

### HoldRelicsResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.HousingHeadroom"></a>

### HousingHeadroom







<a name="protos.expert.fact.HousingHeadroomResult"></a>

### HousingHeadroomResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.IdleFarmCount"></a>

### IdleFarmCount







<a name="protos.expert.fact.IdleFarmCountResult"></a>

### IdleFarmCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.MapSize"></a>

### MapSize







<a name="protos.expert.fact.MapSizeResult"></a>

### MapSizeResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.MapType"></a>

### MapType







<a name="protos.expert.fact.MapTypeResult"></a>

### MapTypeResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.MilitaryPopulation"></a>

### MilitaryPopulation







<a name="protos.expert.fact.MilitaryPopulationResult"></a>

### MilitaryPopulationResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.ModMapDimensions"></a>

### ModMapDimensions







<a name="protos.expert.fact.ModMapDimensionsResult"></a>

### ModMapDimensionsResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| width | [int32](#int32) |  |  |
| height | [int32](#int32) |  |  |






<a name="protos.expert.fact.ModMapTiles"></a>

### ModMapTiles







<a name="protos.expert.fact.ModMapTilesResult"></a>

### ModMapTilesResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| mapWidth | [int32](#int32) |  |  |
| mapHeight | [int32](#int32) |  |  |
| tiles | [Tile](#protos.expert.fact.Tile) | repeated |  |






<a name="protos.expert.fact.PlayerComputer"></a>

### PlayerComputer



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayerComputerResult"></a>

### PlayerComputerResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.PlayerHuman"></a>

### PlayerHuman



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayerHumanResult"></a>

### PlayerHumanResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.PlayerInGame"></a>

### PlayerInGame



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayerInGameResult"></a>

### PlayerInGameResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.PlayerNumber"></a>

### PlayerNumber



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayerNumberResult"></a>

### PlayerNumberResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.PlayerResigned"></a>

### PlayerResigned



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayerResignedResult"></a>

### PlayerResignedResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.PlayerValid"></a>

### PlayerValid



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayerValidResult"></a>

### PlayerValidResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.PlayersAchievements"></a>

### PlayersAchievements



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param1 | [int32](#int32) |  |  |
| param2 | [int32](#int32) |  |  |
| param3 | [int32](#int32) |  |  |
| param4 | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersAchievementsResult"></a>

### PlayersAchievementsResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.PlayersBuildingCount"></a>

### PlayersBuildingCount



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersBuildingCountResult"></a>

### PlayersBuildingCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersBuildingTypeCount"></a>

### PlayersBuildingTypeCount



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersBuildingTypeCountResult"></a>

### PlayersBuildingTypeCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersCiv"></a>

### PlayersCiv



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersCivResult"></a>

### PlayersCivResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersCivilianPopulation"></a>

### PlayersCivilianPopulation



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersCivilianPopulationResult"></a>

### PlayersCivilianPopulationResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersCurrentAge"></a>

### PlayersCurrentAge



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersCurrentAgeResult"></a>

### PlayersCurrentAgeResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersCurrentAgeTime"></a>

### PlayersCurrentAgeTime



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersCurrentAgeTimeResult"></a>

### PlayersCurrentAgeTimeResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersMilitaryPopulation"></a>

### PlayersMilitaryPopulation



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersMilitaryPopulationResult"></a>

### PlayersMilitaryPopulationResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersPopulation"></a>

### PlayersPopulation



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersPopulationResult"></a>

### PlayersPopulationResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersScore"></a>

### PlayersScore



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersScoreResult"></a>

### PlayersScoreResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersStance"></a>

### PlayersStance



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstESPlayerStance | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersStanceResult"></a>

### PlayersStanceResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.PlayersTribute"></a>

### PlayersTribute



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstResource | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersTributeMemory"></a>

### PlayersTributeMemory



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstResource | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersTributeMemoryResult"></a>

### PlayersTributeMemoryResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersTributeResult"></a>

### PlayersTributeResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersUnitCount"></a>

### PlayersUnitCount



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersUnitCountResult"></a>

### PlayersUnitCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersUnitTypeCount"></a>

### PlayersUnitTypeCount



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstUnitId | [int32](#int32) |  |  |






<a name="protos.expert.fact.PlayersUnitTypeCountResult"></a>

### PlayersUnitTypeCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.Population"></a>

### Population







<a name="protos.expert.fact.PopulationCap"></a>

### PopulationCap







<a name="protos.expert.fact.PopulationCapResult"></a>

### PopulationCapResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.PopulationHeadroom"></a>

### PopulationHeadroom







<a name="protos.expert.fact.PopulationHeadroomResult"></a>

### PopulationHeadroomResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.PopulationResult"></a>

### PopulationResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.RandomNumber"></a>

### RandomNumber







<a name="protos.expert.fact.RandomNumberResult"></a>

### RandomNumberResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.RegicideGame"></a>

### RegicideGame







<a name="protos.expert.fact.RegicideGameResult"></a>

### RegicideGameResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.ResearchAvailable"></a>

### ResearchAvailable



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTechId | [int32](#int32) |  |  |






<a name="protos.expert.fact.ResearchAvailableResult"></a>

### ResearchAvailableResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.ResearchCompleted"></a>

### ResearchCompleted



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTechId | [int32](#int32) |  |  |






<a name="protos.expert.fact.ResearchCompletedResult"></a>

### ResearchCompletedResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.ResourceFound"></a>

### ResourceFound



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResource | [int32](#int32) |  |  |






<a name="protos.expert.fact.ResourceFoundResult"></a>

### ResourceFoundResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.SharedGoal"></a>

### SharedGoal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstSharedGoalId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.fact.SharedGoalResult"></a>

### SharedGoalResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.SheepAndForageTooFar"></a>

### SheepAndForageTooFar







<a name="protos.expert.fact.SheepAndForageTooFarResult"></a>

### SheepAndForageTooFarResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.SoldierCount"></a>

### SoldierCount







<a name="protos.expert.fact.SoldierCountResult"></a>

### SoldierCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.StanceToward"></a>

### StanceToward



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstESPlayerStance | [int32](#int32) |  |  |






<a name="protos.expert.fact.StanceTowardResult"></a>

### StanceTowardResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.StartingAge"></a>

### StartingAge







<a name="protos.expert.fact.StartingAgeResult"></a>

### StartingAgeResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.StartingResources"></a>

### StartingResources







<a name="protos.expert.fact.StartingResourcesResult"></a>

### StartingResourcesResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.StoneAmount"></a>

### StoneAmount







<a name="protos.expert.fact.StoneAmountResult"></a>

### StoneAmountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.StrategicNumber"></a>

### StrategicNumber



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstSnId | [int32](#int32) |  |  |






<a name="protos.expert.fact.StrategicNumberList"></a>

### StrategicNumberList
Custom fact. Retrieve all strategic numbers as a list.






<a name="protos.expert.fact.StrategicNumberListResult"></a>

### StrategicNumberListResult
Response for the `StrategicNumberList` custom fact.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) | repeated | list of all strategic numbers |






<a name="protos.expert.fact.StrategicNumberResult"></a>

### StrategicNumberResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.TauntDetected"></a>

### TauntDetected



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstTauntId | [int32](#int32) |  |  |






<a name="protos.expert.fact.TauntDetectedResult"></a>

### TauntDetectedResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.Tile"></a>

### Tile



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| x | [int32](#int32) |  |  |
| y | [int32](#int32) |  |  |
| height | [int32](#int32) |  |  |
| terrain | [int32](#int32) |  |  |
| visibility | [int32](#int32) |  |  |






<a name="protos.expert.fact.TimerTriggered"></a>

### TimerTriggered



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTimerId | [int32](#int32) |  |  |






<a name="protos.expert.fact.TimerTriggeredResult"></a>

### TimerTriggeredResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.TownUnderAttack"></a>

### TownUnderAttack







<a name="protos.expert.fact.TownUnderAttackResult"></a>

### TownUnderAttackResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.TraceFact"></a>

### TraceFact



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param | [int32](#int32) |  |  |






<a name="protos.expert.fact.TraceFactResult"></a>

### TraceFactResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.True"></a>

### True







<a name="protos.expert.fact.TrueResult"></a>

### TrueResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.UnitAvailable"></a>

### UnitAvailable



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UnitAvailableResult"></a>

### UnitAvailableResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.UnitCount"></a>

### UnitCount







<a name="protos.expert.fact.UnitCountResult"></a>

### UnitCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UnitCountTotal"></a>

### UnitCountTotal







<a name="protos.expert.fact.UnitCountTotalResult"></a>

### UnitCountTotalResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UnitTypeCount"></a>

### UnitTypeCount



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UnitTypeCountResult"></a>

### UnitTypeCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UnitTypeCountTotal"></a>

### UnitTypeCountTotal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UnitTypeCountTotalResult"></a>

### UnitTypeCountTotalResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpAlliedGoal"></a>

### UpAlliedGoal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerComputerAllyPlayer | [int32](#int32) |  |  |
| inGoalId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpAlliedGoalResult"></a>

### UpAlliedGoalResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpAlliedResourceAmount"></a>

### UpAlliedResourceAmount



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAllyPlayer | [int32](#int32) |  |  |
| inConstResourceAmount | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpAlliedResourceAmountResult"></a>

### UpAlliedResourceAmountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpAlliedResourcePercent"></a>

### UpAlliedResourcePercent



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAllyPlayer | [int32](#int32) |  |  |
| inConstResourceAmount | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpAlliedResourcePercentResult"></a>

### UpAlliedResourcePercentResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpAlliedSn"></a>

### UpAlliedSn



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerComputerAllyPlayer | [int32](#int32) |  |  |
| inSnId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpAlliedSnResult"></a>

### UpAlliedSnResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpAttackerClass"></a>

### UpAttackerClass







<a name="protos.expert.fact.UpAttackerClassResult"></a>

### UpAttackerClassResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpBuildingTypeInTown"></a>

### UpBuildingTypeInTown
Type operator parameter is currently ignored in AoC version.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstBuildingId | [int32](#int32) |  |  |
| inGoalBuildingId | [int32](#int32) |  |  |
| inSnBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpBuildingTypeInTownResult"></a>

### UpBuildingTypeInTownResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpCanBuild"></a>

### UpCanBuild



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalEscrowState | [int32](#int32) |  |  |
| inConstBuildingId | [int32](#int32) |  |  |
| inGoalBuildingId | [int32](#int32) |  |  |
| inSnBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpCanBuildLine"></a>

### UpCanBuildLine



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalEscrowState | [int32](#int32) |  |  |
| inGoalPoint | [int32](#int32) |  |  |
| inConstBuildingId | [int32](#int32) |  |  |
| inGoalBuildingId | [int32](#int32) |  |  |
| inSnBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpCanBuildLineResult"></a>

### UpCanBuildLineResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.UpCanBuildResult"></a>

### UpCanBuildResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.UpCanResearch"></a>

### UpCanResearch



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalEscrowState | [int32](#int32) |  |  |
| inConstTechId | [int32](#int32) |  |  |
| inGoalTechId | [int32](#int32) |  |  |
| inSnTechId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpCanResearchResult"></a>

### UpCanResearchResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.UpCanSearch"></a>

### UpCanSearch



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstSearchSource | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpCanSearchResult"></a>

### UpCanSearchResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.UpCanTrain"></a>

### UpCanTrain



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalEscrowState | [int32](#int32) |  |  |
| inConstUnitId | [int32](#int32) |  |  |
| inGoalUnitId | [int32](#int32) |  |  |
| inSnUnitId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpCanTrainResult"></a>

### UpCanTrainResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.UpDefenderCount"></a>

### UpDefenderCount







<a name="protos.expert.fact.UpDefenderCountResult"></a>

### UpDefenderCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpEnemyBuildingsInTown"></a>

### UpEnemyBuildingsInTown







<a name="protos.expert.fact.UpEnemyBuildingsInTownResult"></a>

### UpEnemyBuildingsInTownResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpEnemyUnitsInTown"></a>

### UpEnemyUnitsInTown







<a name="protos.expert.fact.UpEnemyUnitsInTownResult"></a>

### UpEnemyUnitsInTownResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpEnemyVillagersInTown"></a>

### UpEnemyVillagersInTown







<a name="protos.expert.fact.UpEnemyVillagersInTownResult"></a>

### UpEnemyVillagersInTownResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpGaiaTypeCount"></a>

### UpGaiaTypeCount



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResource | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpGaiaTypeCountResult"></a>

### UpGaiaTypeCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpGaiaTypeCountTotal"></a>

### UpGaiaTypeCountTotal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResource | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpGaiaTypeCountTotalResult"></a>

### UpGaiaTypeCountTotalResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpGroupSize"></a>

### UpGroupSize



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstGroupId | [int32](#int32) |  |  |
| inGoalGroupId | [int32](#int32) |  |  |
| inSnGroupId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpGroupSizeResult"></a>

### UpGroupSizeResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpIdleUnitCount"></a>

### UpIdleUnitCount



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstIdleType | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpIdleUnitCountResult"></a>

### UpIdleUnitCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpObjectData"></a>

### UpObjectData



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstObjectData | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpObjectDataList"></a>

### UpObjectDataList
Custom fact. Retrieve current target object&#39;s all data values as a list.






<a name="protos.expert.fact.UpObjectDataListResult"></a>

### UpObjectDataListResult
Response for the `UpObjectDataList` custom fact.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) | repeated | list of all current target object&#39;s data values |






<a name="protos.expert.fact.UpObjectDataResult"></a>

### UpObjectDataResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpObjectTargetData"></a>

### UpObjectTargetData



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstObjectData | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpObjectTargetDataResult"></a>

### UpObjectTargetDataResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpObjectTypeCount"></a>

### UpObjectTypeCount



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstObjectId | [int32](#int32) |  |  |
| inGoalObjectId | [int32](#int32) |  |  |
| inSnObjectId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpObjectTypeCountResult"></a>

### UpObjectTypeCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpObjectTypeCountTotal"></a>

### UpObjectTypeCountTotal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstObjectId | [int32](#int32) |  |  |
| inGoalObjectId | [int32](#int32) |  |  |
| inSnObjectId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpObjectTypeCountTotalResult"></a>

### UpObjectTypeCountTotalResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPathDistance"></a>

### UpPathDistance



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |
| inConstStrict | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPathDistanceResult"></a>

### UpPathDistanceResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPendingObjects"></a>

### UpPendingObjects



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstObjectId | [int32](#int32) |  |  |
| inGoalObjectId | [int32](#int32) |  |  |
| inSnObjectId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPendingObjectsResult"></a>

### UpPendingObjectsResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPendingPlacement"></a>

### UpPendingPlacement



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstBuildingId | [int32](#int32) |  |  |
| inGoalBuildingId | [int32](#int32) |  |  |
| inSnBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPendingPlacementResult"></a>

### UpPendingPlacementResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.UpPlayerDistance"></a>

### UpPlayerDistance



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPlayerDistanceResult"></a>

### UpPlayerDistanceResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPlayersInGame"></a>

### UpPlayersInGame



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPlayerStance | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPlayersInGameResult"></a>

### UpPlayersInGameResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPointContains"></a>

### UpPointContains



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |
| inConstObjectId | [int32](#int32) |  |  |
| inGoalObjectId | [int32](#int32) |  |  |
| inSnObjectId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPointContainsResult"></a>

### UpPointContainsResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.UpPointDistance"></a>

### UpPointDistance



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint1 | [int32](#int32) |  |  |
| inGoalPoint2 | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPointDistanceResult"></a>

### UpPointDistanceResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPointElevation"></a>

### UpPointElevation



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPointElevationResult"></a>

### UpPointElevationResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPointExplored"></a>

### UpPointExplored



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPointExploredResult"></a>

### UpPointExploredResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPointTerrain"></a>

### UpPointTerrain



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPointTerrainResult"></a>

### UpPointTerrainResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPointZone"></a>

### UpPointZone



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpPointZoneResult"></a>

### UpPointZoneResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpProjectileDetected"></a>

### UpProjectileDetected



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstProjectileType | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpProjectileDetectedResult"></a>

### UpProjectileDetectedResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpProjectileTarget"></a>

### UpProjectileTarget



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstProjectileType | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpProjectileTargetResult"></a>

### UpProjectileTargetResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpRemainingBoarAmount"></a>

### UpRemainingBoarAmount







<a name="protos.expert.fact.UpRemainingBoarAmountResult"></a>

### UpRemainingBoarAmountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpResearchStatus"></a>

### UpResearchStatus



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTechId | [int32](#int32) |  |  |
| inGoalTechId | [int32](#int32) |  |  |
| inSnTechId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpResearchStatusResult"></a>

### UpResearchStatusResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpResourceAmount"></a>

### UpResourceAmount



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResourceAmount | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpResourceAmountResult"></a>

### UpResourceAmountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpResourcePercent"></a>

### UpResourcePercent



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResourceAmount | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpResourcePercentResult"></a>

### UpResourcePercentResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpSearchObjectIdList"></a>

### UpSearchObjectIdList
Custom fact. Retrieve a list of object IDs in the specified search source.
Note that if there is no target object set before calling this function, it
may set one itself.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstSearchSource | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpSearchObjectIdListResult"></a>

### UpSearchObjectIdListResult
Response for the `UpSearchObjectIdList` custom fact.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) | repeated | list of objects&#39; IDs that are in a specified search source |






<a name="protos.expert.fact.UpTimerStatus"></a>

### UpTimerStatus



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTimerId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpTimerStatusResult"></a>

### UpTimerStatusResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpTrainSiteReady"></a>

### UpTrainSiteReady



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |
| inGoalUnitId | [int32](#int32) |  |  |
| inSnUnitId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpTrainSiteReadyResult"></a>

### UpTrainSiteReadyResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.UpUnitTypeInTown"></a>

### UpUnitTypeInTown



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |
| inGoalUnitId | [int32](#int32) |  |  |
| inSnUnitId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpUnitTypeInTownResult"></a>

### UpUnitTypeInTownResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpVillagerTypeInTown"></a>

### UpVillagerTypeInTown



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |
| inGoalUnitId | [int32](#int32) |  |  |
| inSnUnitId | [int32](#int32) |  |  |






<a name="protos.expert.fact.UpVillagerTypeInTownResult"></a>

### UpVillagerTypeInTownResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.VictoryCondition"></a>

### VictoryCondition



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstVictory | [int32](#int32) |  |  |






<a name="protos.expert.fact.VictoryConditionResult"></a>

### VictoryConditionResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [bool](#bool) |  |  |






<a name="protos.expert.fact.WallCompletedPercentage"></a>

### WallCompletedPercentage
Currently unimplemented in AoC version.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPerimeter | [int32](#int32) |  |  |






<a name="protos.expert.fact.WallCompletedPercentageResult"></a>

### WallCompletedPercentageResult
Currently unimplemented in AoC version.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.WallInvisiblePercentage"></a>

### WallInvisiblePercentage
Currently unimplemented in AoC version.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPerimeter | [int32](#int32) |  |  |






<a name="protos.expert.fact.WallInvisiblePercentageResult"></a>

### WallInvisiblePercentageResult
Currently unimplemented in AoC version.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.WarboatCount"></a>

### WarboatCount







<a name="protos.expert.fact.WarboatCountResult"></a>

### WarboatCountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |






<a name="protos.expert.fact.WoodAmount"></a>

### WoodAmount







<a name="protos.expert.fact.WoodAmountResult"></a>

### WoodAmountResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| result | [int32](#int32) |  |  |





 

 

 

 



## Scalar Value Types

| .proto Type | Notes | C++ | Java | Python | Go | C# | PHP | Ruby |
| ----------- | ----- | --- | ---- | ------ | -- | -- | --- | ---- |
| <a name="double" /> double |  | double | double | float | float64 | double | float | Float |
| <a name="float" /> float |  | float | float | float | float32 | float | float | Float |
| <a name="int32" /> int32 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="int64" /> int64 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="uint32" /> uint32 | Uses variable-length encoding. | uint32 | int | int/long | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="uint64" /> uint64 | Uses variable-length encoding. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum or Fixnum (as required) |
| <a name="sint32" /> sint32 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sint64" /> sint64 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="fixed32" /> fixed32 | Always four bytes. More efficient than uint32 if values are often greater than 2^28. | uint32 | int | int | uint32 | uint | integer | Bignum or Fixnum (as required) |
| <a name="fixed64" /> fixed64 | Always eight bytes. More efficient than uint64 if values are often greater than 2^56. | uint64 | long | int/long | uint64 | ulong | integer/string | Bignum |
| <a name="sfixed32" /> sfixed32 | Always four bytes. | int32 | int | int | int32 | int | integer | Bignum or Fixnum (as required) |
| <a name="sfixed64" /> sfixed64 | Always eight bytes. | int64 | long | int/long | int64 | long | integer/string | Bignum |
| <a name="bool" /> bool |  | bool | boolean | boolean | bool | bool | boolean | TrueClass/FalseClass |
| <a name="string" /> string | A string must always contain UTF-8 encoded or 7-bit ASCII text. | string | String | str/unicode | string | string | string | String (UTF-8) |
| <a name="bytes" /> bytes | May contain any arbitrary sequence of bytes. | string | ByteString | str | []byte | ByteString | string | String (ASCII-8BIT) |

