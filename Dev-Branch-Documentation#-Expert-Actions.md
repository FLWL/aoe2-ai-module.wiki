# Protocol Documentation
<a name="top"></a>

## Table of Contents

- [protos/expert/action/action.proto](#protos/expert/action/action.proto)
    - [AcknowledgeEvent](#protos.expert.action.AcknowledgeEvent)
    - [AcknowledgeEventResult](#protos.expert.action.AcknowledgeEventResult)
    - [AcknowledgeTaunt](#protos.expert.action.AcknowledgeTaunt)
    - [AcknowledgeTauntResult](#protos.expert.action.AcknowledgeTauntResult)
    - [AttackNow](#protos.expert.action.AttackNow)
    - [AttackNowResult](#protos.expert.action.AttackNowResult)
    - [Build](#protos.expert.action.Build)
    - [BuildForward](#protos.expert.action.BuildForward)
    - [BuildForwardResult](#protos.expert.action.BuildForwardResult)
    - [BuildGate](#protos.expert.action.BuildGate)
    - [BuildGateResult](#protos.expert.action.BuildGateResult)
    - [BuildResult](#protos.expert.action.BuildResult)
    - [BuildWall](#protos.expert.action.BuildWall)
    - [BuildWallResult](#protos.expert.action.BuildWallResult)
    - [BuyCommodity](#protos.expert.action.BuyCommodity)
    - [BuyCommodityResult](#protos.expert.action.BuyCommodityResult)
    - [CcAddResource](#protos.expert.action.CcAddResource)
    - [CcAddResourceResult](#protos.expert.action.CcAddResourceResult)
    - [ChatDebug](#protos.expert.action.ChatDebug)
    - [ChatDebugResult](#protos.expert.action.ChatDebugResult)
    - [ChatLocal](#protos.expert.action.ChatLocal)
    - [ChatLocalResult](#protos.expert.action.ChatLocalResult)
    - [ChatLocalToSelf](#protos.expert.action.ChatLocalToSelf)
    - [ChatLocalToSelfResult](#protos.expert.action.ChatLocalToSelfResult)
    - [ChatLocalUsingId](#protos.expert.action.ChatLocalUsingId)
    - [ChatLocalUsingIdResult](#protos.expert.action.ChatLocalUsingIdResult)
    - [ChatLocalUsingRange](#protos.expert.action.ChatLocalUsingRange)
    - [ChatLocalUsingRangeResult](#protos.expert.action.ChatLocalUsingRangeResult)
    - [ChatToAll](#protos.expert.action.ChatToAll)
    - [ChatToAllResult](#protos.expert.action.ChatToAllResult)
    - [ChatToAllUsingId](#protos.expert.action.ChatToAllUsingId)
    - [ChatToAllUsingIdResult](#protos.expert.action.ChatToAllUsingIdResult)
    - [ChatToAllUsingRange](#protos.expert.action.ChatToAllUsingRange)
    - [ChatToAllUsingRangeResult](#protos.expert.action.ChatToAllUsingRangeResult)
    - [ChatToAllies](#protos.expert.action.ChatToAllies)
    - [ChatToAlliesResult](#protos.expert.action.ChatToAlliesResult)
    - [ChatToAlliesUsingId](#protos.expert.action.ChatToAlliesUsingId)
    - [ChatToAlliesUsingIdResult](#protos.expert.action.ChatToAlliesUsingIdResult)
    - [ChatToAlliesUsingRange](#protos.expert.action.ChatToAlliesUsingRange)
    - [ChatToAlliesUsingRangeResult](#protos.expert.action.ChatToAlliesUsingRangeResult)
    - [ChatToEnemies](#protos.expert.action.ChatToEnemies)
    - [ChatToEnemiesResult](#protos.expert.action.ChatToEnemiesResult)
    - [ChatToEnemiesUsingId](#protos.expert.action.ChatToEnemiesUsingId)
    - [ChatToEnemiesUsingIdResult](#protos.expert.action.ChatToEnemiesUsingIdResult)
    - [ChatToEnemiesUsingRange](#protos.expert.action.ChatToEnemiesUsingRange)
    - [ChatToEnemiesUsingRangeResult](#protos.expert.action.ChatToEnemiesUsingRangeResult)
    - [ChatToPlayer](#protos.expert.action.ChatToPlayer)
    - [ChatToPlayerResult](#protos.expert.action.ChatToPlayerResult)
    - [ChatToPlayerUsingId](#protos.expert.action.ChatToPlayerUsingId)
    - [ChatToPlayerUsingIdResult](#protos.expert.action.ChatToPlayerUsingIdResult)
    - [ChatToPlayerUsingRange](#protos.expert.action.ChatToPlayerUsingRange)
    - [ChatToPlayerUsingRangeResult](#protos.expert.action.ChatToPlayerUsingRangeResult)
    - [ChatTrace](#protos.expert.action.ChatTrace)
    - [ChatTraceResult](#protos.expert.action.ChatTraceResult)
    - [ClearTributeMemory](#protos.expert.action.ClearTributeMemory)
    - [ClearTributeMemoryResult](#protos.expert.action.ClearTributeMemoryResult)
    - [DeleteBuilding](#protos.expert.action.DeleteBuilding)
    - [DeleteBuildingResult](#protos.expert.action.DeleteBuildingResult)
    - [DeleteUnit](#protos.expert.action.DeleteUnit)
    - [DeleteUnitResult](#protos.expert.action.DeleteUnitResult)
    - [DisableRule](#protos.expert.action.DisableRule)
    - [DisableRuleResult](#protos.expert.action.DisableRuleResult)
    - [DisableSelf](#protos.expert.action.DisableSelf)
    - [DisableSelfResult](#protos.expert.action.DisableSelfResult)
    - [DisableTimer](#protos.expert.action.DisableTimer)
    - [DisableTimerResult](#protos.expert.action.DisableTimerResult)
    - [DoNothing](#protos.expert.action.DoNothing)
    - [DoNothingResult](#protos.expert.action.DoNothingResult)
    - [EnableRule](#protos.expert.action.EnableRule)
    - [EnableRuleResult](#protos.expert.action.EnableRuleResult)
    - [EnableTimer](#protos.expert.action.EnableTimer)
    - [EnableTimerResult](#protos.expert.action.EnableTimerResult)
    - [EnableWallPlacement](#protos.expert.action.EnableWallPlacement)
    - [EnableWallPlacementResult](#protos.expert.action.EnableWallPlacementResult)
    - [FeBreakPoint](#protos.expert.action.FeBreakPoint)
    - [FeBreakPointResult](#protos.expert.action.FeBreakPointResult)
    - [FeCcEffectAmount](#protos.expert.action.FeCcEffectAmount)
    - [FeCcEffectAmountResult](#protos.expert.action.FeCcEffectAmountResult)
    - [FeCcEffectPercent](#protos.expert.action.FeCcEffectPercent)
    - [FeCcEffectPercentResult](#protos.expert.action.FeCcEffectPercentResult)
    - [FeGetSignal](#protos.expert.action.FeGetSignal)
    - [FeGetSignalResult](#protos.expert.action.FeGetSignalResult)
    - [FeSetSignal](#protos.expert.action.FeSetSignal)
    - [FeSetSignalResult](#protos.expert.action.FeSetSignalResult)
    - [GenerateRandomNumber](#protos.expert.action.GenerateRandomNumber)
    - [GenerateRandomNumberResult](#protos.expert.action.GenerateRandomNumberResult)
    - [Log](#protos.expert.action.Log)
    - [LogResult](#protos.expert.action.LogResult)
    - [LogTrace](#protos.expert.action.LogTrace)
    - [LogTraceResult](#protos.expert.action.LogTraceResult)
    - [ReleaseEscrow](#protos.expert.action.ReleaseEscrow)
    - [ReleaseEscrowResult](#protos.expert.action.ReleaseEscrowResult)
    - [Research](#protos.expert.action.Research)
    - [ResearchResult](#protos.expert.action.ResearchResult)
    - [Resign](#protos.expert.action.Resign)
    - [ResignResult](#protos.expert.action.ResignResult)
    - [SellCommodity](#protos.expert.action.SellCommodity)
    - [SellCommodityResult](#protos.expert.action.SellCommodityResult)
    - [SetAuthorEmail](#protos.expert.action.SetAuthorEmail)
    - [SetAuthorEmailResult](#protos.expert.action.SetAuthorEmailResult)
    - [SetAuthorName](#protos.expert.action.SetAuthorName)
    - [SetAuthorNameResult](#protos.expert.action.SetAuthorNameResult)
    - [SetAuthorVersion](#protos.expert.action.SetAuthorVersion)
    - [SetAuthorVersionResult](#protos.expert.action.SetAuthorVersionResult)
    - [SetDifficultyParameter](#protos.expert.action.SetDifficultyParameter)
    - [SetDifficultyParameterResult](#protos.expert.action.SetDifficultyParameterResult)
    - [SetDoctrine](#protos.expert.action.SetDoctrine)
    - [SetDoctrineResult](#protos.expert.action.SetDoctrineResult)
    - [SetEscrowPercentage](#protos.expert.action.SetEscrowPercentage)
    - [SetEscrowPercentageResult](#protos.expert.action.SetEscrowPercentageResult)
    - [SetGoal](#protos.expert.action.SetGoal)
    - [SetGoalResult](#protos.expert.action.SetGoalResult)
    - [SetSharedGoal](#protos.expert.action.SetSharedGoal)
    - [SetSharedGoalResult](#protos.expert.action.SetSharedGoalResult)
    - [SetSignal](#protos.expert.action.SetSignal)
    - [SetSignalResult](#protos.expert.action.SetSignalResult)
    - [SetStance](#protos.expert.action.SetStance)
    - [SetStanceResult](#protos.expert.action.SetStanceResult)
    - [SetStrategicNumber](#protos.expert.action.SetStrategicNumber)
    - [SetStrategicNumberResult](#protos.expert.action.SetStrategicNumberResult)
    - [SkyboxClearSignal](#protos.expert.action.SkyboxClearSignal)
    - [SkyboxClearSignalResult](#protos.expert.action.SkyboxClearSignalResult)
    - [SkyboxSetNameMode](#protos.expert.action.SkyboxSetNameMode)
    - [SkyboxSetNameModeResult](#protos.expert.action.SkyboxSetNameModeResult)
    - [Spy](#protos.expert.action.Spy)
    - [SpyResult](#protos.expert.action.SpyResult)
    - [Taunt](#protos.expert.action.Taunt)
    - [TauntResult](#protos.expert.action.TauntResult)
    - [TauntUsingRange](#protos.expert.action.TauntUsingRange)
    - [TauntUsingRangeResult](#protos.expert.action.TauntUsingRangeResult)
    - [Train](#protos.expert.action.Train)
    - [TrainResult](#protos.expert.action.TrainResult)
    - [TributeToPlayer](#protos.expert.action.TributeToPlayer)
    - [TributeToPlayerResult](#protos.expert.action.TributeToPlayerResult)
    - [UpAddCostData](#protos.expert.action.UpAddCostData)
    - [UpAddCostDataResult](#protos.expert.action.UpAddCostDataResult)
    - [UpAddObjectById](#protos.expert.action.UpAddObjectById)
    - [UpAddObjectByIdResult](#protos.expert.action.UpAddObjectByIdResult)
    - [UpAddObjectCost](#protos.expert.action.UpAddObjectCost)
    - [UpAddObjectCostResult](#protos.expert.action.UpAddObjectCostResult)
    - [UpAddPoint](#protos.expert.action.UpAddPoint)
    - [UpAddPointResult](#protos.expert.action.UpAddPointResult)
    - [UpAddResearchCost](#protos.expert.action.UpAddResearchCost)
    - [UpAddResearchCostResult](#protos.expert.action.UpAddResearchCostResult)
    - [UpAssignBuilders](#protos.expert.action.UpAssignBuilders)
    - [UpAssignBuildersResult](#protos.expert.action.UpAssignBuildersResult)
    - [UpBoundPoint](#protos.expert.action.UpBoundPoint)
    - [UpBoundPointResult](#protos.expert.action.UpBoundPointResult)
    - [UpBoundPrecisePoint](#protos.expert.action.UpBoundPrecisePoint)
    - [UpBoundPrecisePointResult](#protos.expert.action.UpBoundPrecisePointResult)
    - [UpBuild](#protos.expert.action.UpBuild)
    - [UpBuildLine](#protos.expert.action.UpBuildLine)
    - [UpBuildLineResult](#protos.expert.action.UpBuildLineResult)
    - [UpBuildResult](#protos.expert.action.UpBuildResult)
    - [UpBuyCommodity](#protos.expert.action.UpBuyCommodity)
    - [UpBuyCommodityResult](#protos.expert.action.UpBuyCommodityResult)
    - [UpCcAddResource](#protos.expert.action.UpCcAddResource)
    - [UpCcAddResourceResult](#protos.expert.action.UpCcAddResourceResult)
    - [UpCcSendCheat](#protos.expert.action.UpCcSendCheat)
    - [UpCcSendCheatResult](#protos.expert.action.UpCcSendCheatResult)
    - [UpChangeName](#protos.expert.action.UpChangeName)
    - [UpChangeNameResult](#protos.expert.action.UpChangeNameResult)
    - [UpChatDataToAll](#protos.expert.action.UpChatDataToAll)
    - [UpChatDataToAllResult](#protos.expert.action.UpChatDataToAllResult)
    - [UpChatDataToAllUsingId](#protos.expert.action.UpChatDataToAllUsingId)
    - [UpChatDataToAllUsingIdResult](#protos.expert.action.UpChatDataToAllUsingIdResult)
    - [UpChatDataToPlayer](#protos.expert.action.UpChatDataToPlayer)
    - [UpChatDataToPlayerResult](#protos.expert.action.UpChatDataToPlayerResult)
    - [UpChatDataToPlayerUsingId](#protos.expert.action.UpChatDataToPlayerUsingId)
    - [UpChatDataToPlayerUsingIdResult](#protos.expert.action.UpChatDataToPlayerUsingIdResult)
    - [UpChatDataToSelf](#protos.expert.action.UpChatDataToSelf)
    - [UpChatDataToSelfResult](#protos.expert.action.UpChatDataToSelfResult)
    - [UpCleanSearch](#protos.expert.action.UpCleanSearch)
    - [UpCleanSearchResult](#protos.expert.action.UpCleanSearchResult)
    - [UpCopyPoint](#protos.expert.action.UpCopyPoint)
    - [UpCopyPointResult](#protos.expert.action.UpCopyPointResult)
    - [UpCreateGroup](#protos.expert.action.UpCreateGroup)
    - [UpCreateGroupResult](#protos.expert.action.UpCreateGroupResult)
    - [UpCrossTiles](#protos.expert.action.UpCrossTiles)
    - [UpCrossTilesResult](#protos.expert.action.UpCrossTilesResult)
    - [UpDeleteDistantFarms](#protos.expert.action.UpDeleteDistantFarms)
    - [UpDeleteDistantFarmsResult](#protos.expert.action.UpDeleteDistantFarmsResult)
    - [UpDeleteIdleUnits](#protos.expert.action.UpDeleteIdleUnits)
    - [UpDeleteIdleUnitsResult](#protos.expert.action.UpDeleteIdleUnitsResult)
    - [UpDeleteObjects](#protos.expert.action.UpDeleteObjects)
    - [UpDeleteObjectsResult](#protos.expert.action.UpDeleteObjectsResult)
    - [UpDisbandGroupType](#protos.expert.action.UpDisbandGroupType)
    - [UpDisbandGroupTypeResult](#protos.expert.action.UpDisbandGroupTypeResult)
    - [UpDropResources](#protos.expert.action.UpDropResources)
    - [UpDropResourcesResult](#protos.expert.action.UpDropResourcesResult)
    - [UpFilterDistance](#protos.expert.action.UpFilterDistance)
    - [UpFilterDistanceResult](#protos.expert.action.UpFilterDistanceResult)
    - [UpFilterExclude](#protos.expert.action.UpFilterExclude)
    - [UpFilterExcludeResult](#protos.expert.action.UpFilterExcludeResult)
    - [UpFilterGarrison](#protos.expert.action.UpFilterGarrison)
    - [UpFilterGarrisonResult](#protos.expert.action.UpFilterGarrisonResult)
    - [UpFilterInclude](#protos.expert.action.UpFilterInclude)
    - [UpFilterIncludeResult](#protos.expert.action.UpFilterIncludeResult)
    - [UpFilterRange](#protos.expert.action.UpFilterRange)
    - [UpFilterRangeResult](#protos.expert.action.UpFilterRangeResult)
    - [UpFilterStatus](#protos.expert.action.UpFilterStatus)
    - [UpFilterStatusResult](#protos.expert.action.UpFilterStatusResult)
    - [UpFindFlare](#protos.expert.action.UpFindFlare)
    - [UpFindFlareResult](#protos.expert.action.UpFindFlareResult)
    - [UpFindLocal](#protos.expert.action.UpFindLocal)
    - [UpFindLocalResult](#protos.expert.action.UpFindLocalResult)
    - [UpFindNextPlayer](#protos.expert.action.UpFindNextPlayer)
    - [UpFindNextPlayerResult](#protos.expert.action.UpFindNextPlayerResult)
    - [UpFindPlayer](#protos.expert.action.UpFindPlayer)
    - [UpFindPlayerFlare](#protos.expert.action.UpFindPlayerFlare)
    - [UpFindPlayerFlareResult](#protos.expert.action.UpFindPlayerFlareResult)
    - [UpFindPlayerResult](#protos.expert.action.UpFindPlayerResult)
    - [UpFindRemote](#protos.expert.action.UpFindRemote)
    - [UpFindRemoteResult](#protos.expert.action.UpFindRemoteResult)
    - [UpFindResource](#protos.expert.action.UpFindResource)
    - [UpFindResourceResult](#protos.expert.action.UpFindResourceResult)
    - [UpFindStatusLocal](#protos.expert.action.UpFindStatusLocal)
    - [UpFindStatusLocalResult](#protos.expert.action.UpFindStatusLocalResult)
    - [UpFindStatusRemote](#protos.expert.action.UpFindStatusRemote)
    - [UpFindStatusRemoteResult](#protos.expert.action.UpFindStatusRemoteResult)
    - [UpFullResetSearch](#protos.expert.action.UpFullResetSearch)
    - [UpFullResetSearchResult](#protos.expert.action.UpFullResetSearchResult)
    - [UpGarrison](#protos.expert.action.UpGarrison)
    - [UpGarrisonResult](#protos.expert.action.UpGarrisonResult)
    - [UpGatherInside](#protos.expert.action.UpGatherInside)
    - [UpGatherInsideResult](#protos.expert.action.UpGatherInsideResult)
    - [UpGetAlliedTarget](#protos.expert.action.UpGetAlliedTarget)
    - [UpGetAlliedTargetResult](#protos.expert.action.UpGetAlliedTargetResult)
    - [UpGetAttackerClass](#protos.expert.action.UpGetAttackerClass)
    - [UpGetAttackerClassResult](#protos.expert.action.UpGetAttackerClassResult)
    - [UpGetCostDelta](#protos.expert.action.UpGetCostDelta)
    - [UpGetCostDeltaResult](#protos.expert.action.UpGetCostDeltaResult)
    - [UpGetEvent](#protos.expert.action.UpGetEvent)
    - [UpGetEventResult](#protos.expert.action.UpGetEventResult)
    - [UpGetFact](#protos.expert.action.UpGetFact)
    - [UpGetFactMax](#protos.expert.action.UpGetFactMax)
    - [UpGetFactMaxResult](#protos.expert.action.UpGetFactMaxResult)
    - [UpGetFactMin](#protos.expert.action.UpGetFactMin)
    - [UpGetFactMinResult](#protos.expert.action.UpGetFactMinResult)
    - [UpGetFactResult](#protos.expert.action.UpGetFactResult)
    - [UpGetFactSum](#protos.expert.action.UpGetFactSum)
    - [UpGetFactSumResult](#protos.expert.action.UpGetFactSumResult)
    - [UpGetFocusFact](#protos.expert.action.UpGetFocusFact)
    - [UpGetFocusFactResult](#protos.expert.action.UpGetFocusFactResult)
    - [UpGetGroupSize](#protos.expert.action.UpGetGroupSize)
    - [UpGetGroupSizeResult](#protos.expert.action.UpGetGroupSizeResult)
    - [UpGetGuardState](#protos.expert.action.UpGetGuardState)
    - [UpGetGuardStateResult](#protos.expert.action.UpGetGuardStateResult)
    - [UpGetIndirectGoal](#protos.expert.action.UpGetIndirectGoal)
    - [UpGetIndirectGoalResult](#protos.expert.action.UpGetIndirectGoalResult)
    - [UpGetObjectData](#protos.expert.action.UpGetObjectData)
    - [UpGetObjectDataResult](#protos.expert.action.UpGetObjectDataResult)
    - [UpGetObjectTargetData](#protos.expert.action.UpGetObjectTargetData)
    - [UpGetObjectTargetDataResult](#protos.expert.action.UpGetObjectTargetDataResult)
    - [UpGetObjectTypeData](#protos.expert.action.UpGetObjectTypeData)
    - [UpGetObjectTypeDataResult](#protos.expert.action.UpGetObjectTypeDataResult)
    - [UpGetPathDistance](#protos.expert.action.UpGetPathDistance)
    - [UpGetPathDistanceResult](#protos.expert.action.UpGetPathDistanceResult)
    - [UpGetPlayerColor](#protos.expert.action.UpGetPlayerColor)
    - [UpGetPlayerColorResult](#protos.expert.action.UpGetPlayerColorResult)
    - [UpGetPlayerFact](#protos.expert.action.UpGetPlayerFact)
    - [UpGetPlayerFactResult](#protos.expert.action.UpGetPlayerFactResult)
    - [UpGetPoint](#protos.expert.action.UpGetPoint)
    - [UpGetPointContains](#protos.expert.action.UpGetPointContains)
    - [UpGetPointContainsResult](#protos.expert.action.UpGetPointContainsResult)
    - [UpGetPointDistance](#protos.expert.action.UpGetPointDistance)
    - [UpGetPointDistanceResult](#protos.expert.action.UpGetPointDistanceResult)
    - [UpGetPointElevation](#protos.expert.action.UpGetPointElevation)
    - [UpGetPointElevationResult](#protos.expert.action.UpGetPointElevationResult)
    - [UpGetPointResult](#protos.expert.action.UpGetPointResult)
    - [UpGetPointTerrain](#protos.expert.action.UpGetPointTerrain)
    - [UpGetPointTerrainResult](#protos.expert.action.UpGetPointTerrainResult)
    - [UpGetPointZone](#protos.expert.action.UpGetPointZone)
    - [UpGetPointZoneResult](#protos.expert.action.UpGetPointZoneResult)
    - [UpGetPreciseTime](#protos.expert.action.UpGetPreciseTime)
    - [UpGetPreciseTimeResult](#protos.expert.action.UpGetPreciseTimeResult)
    - [UpGetProjectilePlayer](#protos.expert.action.UpGetProjectilePlayer)
    - [UpGetProjectilePlayerResult](#protos.expert.action.UpGetProjectilePlayerResult)
    - [UpGetRuleId](#protos.expert.action.UpGetRuleId)
    - [UpGetRuleIdResult](#protos.expert.action.UpGetRuleIdResult)
    - [UpGetSearchState](#protos.expert.action.UpGetSearchState)
    - [UpGetSearchStateResult](#protos.expert.action.UpGetSearchStateResult)
    - [UpGetSharedGoal](#protos.expert.action.UpGetSharedGoal)
    - [UpGetSharedGoalResult](#protos.expert.action.UpGetSharedGoalResult)
    - [UpGetSignal](#protos.expert.action.UpGetSignal)
    - [UpGetSignalResult](#protos.expert.action.UpGetSignalResult)
    - [UpGetTargetFact](#protos.expert.action.UpGetTargetFact)
    - [UpGetTargetFactResult](#protos.expert.action.UpGetTargetFactResult)
    - [UpGetThreatData](#protos.expert.action.UpGetThreatData)
    - [UpGetThreatDataResult](#protos.expert.action.UpGetThreatDataResult)
    - [UpGetTimer](#protos.expert.action.UpGetTimer)
    - [UpGetTimerResult](#protos.expert.action.UpGetTimerResult)
    - [UpGetTreatyData](#protos.expert.action.UpGetTreatyData)
    - [UpGetTreatyDataResult](#protos.expert.action.UpGetTreatyDataResult)
    - [UpGetUpgradeId](#protos.expert.action.UpGetUpgradeId)
    - [UpGetUpgradeIdResult](#protos.expert.action.UpGetUpgradeIdResult)
    - [UpGetVictoryData](#protos.expert.action.UpGetVictoryData)
    - [UpGetVictoryDataResult](#protos.expert.action.UpGetVictoryDataResult)
    - [UpGetVictoryLimit](#protos.expert.action.UpGetVictoryLimit)
    - [UpGetVictoryLimitResult](#protos.expert.action.UpGetVictoryLimitResult)
    - [UpGuardUnit](#protos.expert.action.UpGuardUnit)
    - [UpGuardUnitResult](#protos.expert.action.UpGuardUnitResult)
    - [UpJumpDirect](#protos.expert.action.UpJumpDirect)
    - [UpJumpDirectResult](#protos.expert.action.UpJumpDirectResult)
    - [UpJumpDynamic](#protos.expert.action.UpJumpDynamic)
    - [UpJumpDynamicResult](#protos.expert.action.UpJumpDynamicResult)
    - [UpJumpRule](#protos.expert.action.UpJumpRule)
    - [UpJumpRuleResult](#protos.expert.action.UpJumpRuleResult)
    - [UpLerpPercent](#protos.expert.action.UpLerpPercent)
    - [UpLerpPercentResult](#protos.expert.action.UpLerpPercentResult)
    - [UpLerpTiles](#protos.expert.action.UpLerpTiles)
    - [UpLerpTilesResult](#protos.expert.action.UpLerpTilesResult)
    - [UpLogData](#protos.expert.action.UpLogData)
    - [UpLogDataResult](#protos.expert.action.UpLogDataResult)
    - [UpModifyEscrow](#protos.expert.action.UpModifyEscrow)
    - [UpModifyEscrowResult](#protos.expert.action.UpModifyEscrowResult)
    - [UpModifyFlag](#protos.expert.action.UpModifyFlag)
    - [UpModifyFlagResult](#protos.expert.action.UpModifyFlagResult)
    - [UpModifyGoal](#protos.expert.action.UpModifyGoal)
    - [UpModifyGoalResult](#protos.expert.action.UpModifyGoalResult)
    - [UpModifyGroupFlag](#protos.expert.action.UpModifyGroupFlag)
    - [UpModifyGroupFlagResult](#protos.expert.action.UpModifyGroupFlagResult)
    - [UpModifySn](#protos.expert.action.UpModifySn)
    - [UpModifySnResult](#protos.expert.action.UpModifySnResult)
    - [UpOutOfSync](#protos.expert.action.UpOutOfSync)
    - [UpOutOfSyncResult](#protos.expert.action.UpOutOfSyncResult)
    - [UpReleaseEscrow](#protos.expert.action.UpReleaseEscrow)
    - [UpReleaseEscrowResult](#protos.expert.action.UpReleaseEscrowResult)
    - [UpRemoveObjects](#protos.expert.action.UpRemoveObjects)
    - [UpRemoveObjectsResult](#protos.expert.action.UpRemoveObjectsResult)
    - [UpRequestHunters](#protos.expert.action.UpRequestHunters)
    - [UpRequestHuntersResult](#protos.expert.action.UpRequestHuntersResult)
    - [UpResearch](#protos.expert.action.UpResearch)
    - [UpResearchResult](#protos.expert.action.UpResearchResult)
    - [UpResetAttackNow](#protos.expert.action.UpResetAttackNow)
    - [UpResetAttackNowResult](#protos.expert.action.UpResetAttackNowResult)
    - [UpResetBuilding](#protos.expert.action.UpResetBuilding)
    - [UpResetBuildingResult](#protos.expert.action.UpResetBuildingResult)
    - [UpResetCostData](#protos.expert.action.UpResetCostData)
    - [UpResetCostDataResult](#protos.expert.action.UpResetCostDataResult)
    - [UpResetFilters](#protos.expert.action.UpResetFilters)
    - [UpResetFiltersResult](#protos.expert.action.UpResetFiltersResult)
    - [UpResetGroup](#protos.expert.action.UpResetGroup)
    - [UpResetGroupResult](#protos.expert.action.UpResetGroupResult)
    - [UpResetPlacement](#protos.expert.action.UpResetPlacement)
    - [UpResetPlacementResult](#protos.expert.action.UpResetPlacementResult)
    - [UpResetScouts](#protos.expert.action.UpResetScouts)
    - [UpResetScoutsResult](#protos.expert.action.UpResetScoutsResult)
    - [UpResetSearch](#protos.expert.action.UpResetSearch)
    - [UpResetSearchResult](#protos.expert.action.UpResetSearchResult)
    - [UpResetTargetPriorities](#protos.expert.action.UpResetTargetPriorities)
    - [UpResetTargetPrioritiesResult](#protos.expert.action.UpResetTargetPrioritiesResult)
    - [UpResetUnit](#protos.expert.action.UpResetUnit)
    - [UpResetUnitResult](#protos.expert.action.UpResetUnitResult)
    - [UpRetaskGatherers](#protos.expert.action.UpRetaskGatherers)
    - [UpRetaskGatherersResult](#protos.expert.action.UpRetaskGatherersResult)
    - [UpRetreatNow](#protos.expert.action.UpRetreatNow)
    - [UpRetreatNowResult](#protos.expert.action.UpRetreatNowResult)
    - [UpRetreatTo](#protos.expert.action.UpRetreatTo)
    - [UpRetreatToResult](#protos.expert.action.UpRetreatToResult)
    - [UpSellCommodity](#protos.expert.action.UpSellCommodity)
    - [UpSellCommodityResult](#protos.expert.action.UpSellCommodityResult)
    - [UpSendFlare](#protos.expert.action.UpSendFlare)
    - [UpSendFlareResult](#protos.expert.action.UpSendFlareResult)
    - [UpSendScout](#protos.expert.action.UpSendScout)
    - [UpSendScoutResult](#protos.expert.action.UpSendScoutResult)
    - [UpSetAttackStance](#protos.expert.action.UpSetAttackStance)
    - [UpSetAttackStanceResult](#protos.expert.action.UpSetAttackStanceResult)
    - [UpSetDefensePriority](#protos.expert.action.UpSetDefensePriority)
    - [UpSetDefensePriorityResult](#protos.expert.action.UpSetDefensePriorityResult)
    - [UpSetEvent](#protos.expert.action.UpSetEvent)
    - [UpSetEventResult](#protos.expert.action.UpSetEventResult)
    - [UpSetGroup](#protos.expert.action.UpSetGroup)
    - [UpSetGroupResult](#protos.expert.action.UpSetGroupResult)
    - [UpSetIndirectGoal](#protos.expert.action.UpSetIndirectGoal)
    - [UpSetIndirectGoalResult](#protos.expert.action.UpSetIndirectGoalResult)
    - [UpSetOffensePriority](#protos.expert.action.UpSetOffensePriority)
    - [UpSetOffensePriorityResult](#protos.expert.action.UpSetOffensePriorityResult)
    - [UpSetPlacementData](#protos.expert.action.UpSetPlacementData)
    - [UpSetPlacementDataResult](#protos.expert.action.UpSetPlacementDataResult)
    - [UpSetPreciseTargetPoint](#protos.expert.action.UpSetPreciseTargetPoint)
    - [UpSetPreciseTargetPointResult](#protos.expert.action.UpSetPreciseTargetPointResult)
    - [UpSetSharedGoal](#protos.expert.action.UpSetSharedGoal)
    - [UpSetSharedGoalResult](#protos.expert.action.UpSetSharedGoalResult)
    - [UpSetSignal](#protos.expert.action.UpSetSignal)
    - [UpSetSignalResult](#protos.expert.action.UpSetSignalResult)
    - [UpSetTargetById](#protos.expert.action.UpSetTargetById)
    - [UpSetTargetByIdResult](#protos.expert.action.UpSetTargetByIdResult)
    - [UpSetTargetObject](#protos.expert.action.UpSetTargetObject)
    - [UpSetTargetObjectResult](#protos.expert.action.UpSetTargetObjectResult)
    - [UpSetTargetPoint](#protos.expert.action.UpSetTargetPoint)
    - [UpSetTargetPointResult](#protos.expert.action.UpSetTargetPointResult)
    - [UpSetTimer](#protos.expert.action.UpSetTimer)
    - [UpSetTimerResult](#protos.expert.action.UpSetTimerResult)
    - [UpSetupCostData](#protos.expert.action.UpSetupCostData)
    - [UpSetupCostDataResult](#protos.expert.action.UpSetupCostDataResult)
    - [UpStoreMapName](#protos.expert.action.UpStoreMapName)
    - [UpStoreMapNameResult](#protos.expert.action.UpStoreMapNameResult)
    - [UpStoreObjectName](#protos.expert.action.UpStoreObjectName)
    - [UpStoreObjectNameResult](#protos.expert.action.UpStoreObjectNameResult)
    - [UpStorePlayerChat](#protos.expert.action.UpStorePlayerChat)
    - [UpStorePlayerChatResult](#protos.expert.action.UpStorePlayerChatResult)
    - [UpStorePlayerName](#protos.expert.action.UpStorePlayerName)
    - [UpStorePlayerNameResult](#protos.expert.action.UpStorePlayerNameResult)
    - [UpStoreTechName](#protos.expert.action.UpStoreTechName)
    - [UpStoreTechNameResult](#protos.expert.action.UpStoreTechNameResult)
    - [UpStoreText](#protos.expert.action.UpStoreText)
    - [UpStoreTextResult](#protos.expert.action.UpStoreTextResult)
    - [UpStoreTypeName](#protos.expert.action.UpStoreTypeName)
    - [UpStoreTypeNameResult](#protos.expert.action.UpStoreTypeNameResult)
    - [UpTargetObjects](#protos.expert.action.UpTargetObjects)
    - [UpTargetObjectsResult](#protos.expert.action.UpTargetObjectsResult)
    - [UpTargetPoint](#protos.expert.action.UpTargetPoint)
    - [UpTargetPointResult](#protos.expert.action.UpTargetPointResult)
    - [UpTestharnessReport](#protos.expert.action.UpTestharnessReport)
    - [UpTestharnessReportResult](#protos.expert.action.UpTestharnessReportResult)
    - [UpTestharnessTest](#protos.expert.action.UpTestharnessTest)
    - [UpTestharnessTestResult](#protos.expert.action.UpTestharnessTestResult)
    - [UpTrain](#protos.expert.action.UpTrain)
    - [UpTrainResult](#protos.expert.action.UpTrainResult)
    - [UpTributeToPlayer](#protos.expert.action.UpTributeToPlayer)
    - [UpTributeToPlayerResult](#protos.expert.action.UpTributeToPlayerResult)
    - [UpUngarrison](#protos.expert.action.UpUngarrison)
    - [UpUngarrisonResult](#protos.expert.action.UpUngarrisonResult)
    - [UpUpdateTargets](#protos.expert.action.UpUpdateTargets)
    - [UpUpdateTargetsResult](#protos.expert.action.UpUpdateTargetsResult)
  
- [Scalar Value Types](#scalar-value-types)



<a name="protos/expert/action/action.proto"></a>
<p align="right"><a href="#top">Top</a></p>

## protos/expert/action/action.proto
Action message and reply definitions for use with Expert API subsystem `ExecuteCommandList` call.


<a name="protos.expert.action.AcknowledgeEvent"></a>

### AcknowledgeEvent
Reset a flag associated with an event such as a trigger so it could be used again.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstEventType | [int32](#int32) |  | type of event, such as a trigger |
| inConstEventId | [int32](#int32) |  | id of the event whose flag to reset |






<a name="protos.expert.action.AcknowledgeEventResult"></a>

### AcknowledgeEventResult
Reply for the `AcknowledgeEvent` action. No information is returned.






<a name="protos.expert.action.AcknowledgeTaunt"></a>

### AcknowledgeTaunt



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstTauntId | [int32](#int32) |  |  |






<a name="protos.expert.action.AcknowledgeTauntResult"></a>

### AcknowledgeTauntResult







<a name="protos.expert.action.AttackNow"></a>

### AttackNow







<a name="protos.expert.action.AttackNowResult"></a>

### AttackNowResult







<a name="protos.expert.action.Build"></a>

### Build



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.action.BuildForward"></a>

### BuildForward



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.action.BuildForwardResult"></a>

### BuildForwardResult







<a name="protos.expert.action.BuildGate"></a>

### BuildGate



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPerimeter | [int32](#int32) |  |  |






<a name="protos.expert.action.BuildGateResult"></a>

### BuildGateResult







<a name="protos.expert.action.BuildResult"></a>

### BuildResult







<a name="protos.expert.action.BuildWall"></a>

### BuildWall



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPerimeter | [int32](#int32) |  |  |
| inConstWallId | [int32](#int32) |  |  |






<a name="protos.expert.action.BuildWallResult"></a>

### BuildWallResult







<a name="protos.expert.action.BuyCommodity"></a>

### BuyCommodity



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstCommodity | [int32](#int32) |  |  |






<a name="protos.expert.action.BuyCommodityResult"></a>

### BuyCommodityResult







<a name="protos.expert.action.CcAddResource"></a>

### CcAddResource



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResource | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.CcAddResourceResult"></a>

### CcAddResourceResult







<a name="protos.expert.action.ChatDebug"></a>

### ChatDebug
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inTextString | [string](#string) |  |  |






<a name="protos.expert.action.ChatDebugResult"></a>

### ChatDebugResult
Only available in DE.






<a name="protos.expert.action.ChatLocal"></a>

### ChatLocal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inTextString | [string](#string) |  |  |






<a name="protos.expert.action.ChatLocalResult"></a>

### ChatLocalResult







<a name="protos.expert.action.ChatLocalToSelf"></a>

### ChatLocalToSelf



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inTextString | [string](#string) |  |  |






<a name="protos.expert.action.ChatLocalToSelfResult"></a>

### ChatLocalToSelfResult







<a name="protos.expert.action.ChatLocalUsingId"></a>

### ChatLocalUsingId



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstLanguageId | [int32](#int32) |  |  |






<a name="protos.expert.action.ChatLocalUsingIdResult"></a>

### ChatLocalUsingIdResult







<a name="protos.expert.action.ChatLocalUsingRange"></a>

### ChatLocalUsingRange



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstLanguageId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.ChatLocalUsingRangeResult"></a>

### ChatLocalUsingRangeResult







<a name="protos.expert.action.ChatToAll"></a>

### ChatToAll



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inTextString | [string](#string) |  |  |






<a name="protos.expert.action.ChatToAllResult"></a>

### ChatToAllResult







<a name="protos.expert.action.ChatToAllUsingId"></a>

### ChatToAllUsingId



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstLanguageId | [int32](#int32) |  |  |






<a name="protos.expert.action.ChatToAllUsingIdResult"></a>

### ChatToAllUsingIdResult







<a name="protos.expert.action.ChatToAllUsingRange"></a>

### ChatToAllUsingRange



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstLanguageId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.ChatToAllUsingRangeResult"></a>

### ChatToAllUsingRangeResult







<a name="protos.expert.action.ChatToAllies"></a>

### ChatToAllies



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inTextString | [string](#string) |  |  |






<a name="protos.expert.action.ChatToAlliesResult"></a>

### ChatToAlliesResult







<a name="protos.expert.action.ChatToAlliesUsingId"></a>

### ChatToAlliesUsingId



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstLanguageId | [int32](#int32) |  |  |






<a name="protos.expert.action.ChatToAlliesUsingIdResult"></a>

### ChatToAlliesUsingIdResult







<a name="protos.expert.action.ChatToAlliesUsingRange"></a>

### ChatToAlliesUsingRange



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstLanguageId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.ChatToAlliesUsingRangeResult"></a>

### ChatToAlliesUsingRangeResult







<a name="protos.expert.action.ChatToEnemies"></a>

### ChatToEnemies



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inTextString | [string](#string) |  |  |






<a name="protos.expert.action.ChatToEnemiesResult"></a>

### ChatToEnemiesResult







<a name="protos.expert.action.ChatToEnemiesUsingId"></a>

### ChatToEnemiesUsingId



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstLanguageId | [int32](#int32) |  |  |






<a name="protos.expert.action.ChatToEnemiesUsingIdResult"></a>

### ChatToEnemiesUsingIdResult







<a name="protos.expert.action.ChatToEnemiesUsingRange"></a>

### ChatToEnemiesUsingRange



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstLanguageId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.ChatToEnemiesUsingRangeResult"></a>

### ChatToEnemiesUsingRangeResult







<a name="protos.expert.action.ChatToPlayer"></a>

### ChatToPlayer



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inTextString | [string](#string) |  |  |






<a name="protos.expert.action.ChatToPlayerResult"></a>

### ChatToPlayerResult







<a name="protos.expert.action.ChatToPlayerUsingId"></a>

### ChatToPlayerUsingId



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstLanguageId | [int32](#int32) |  |  |






<a name="protos.expert.action.ChatToPlayerUsingIdResult"></a>

### ChatToPlayerUsingIdResult







<a name="protos.expert.action.ChatToPlayerUsingRange"></a>

### ChatToPlayerUsingRange



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstLanguageId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.ChatToPlayerUsingRangeResult"></a>

### ChatToPlayerUsingRangeResult







<a name="protos.expert.action.ChatTrace"></a>

### ChatTrace



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.ChatTraceResult"></a>

### ChatTraceResult







<a name="protos.expert.action.ClearTributeMemory"></a>

### ClearTributeMemory



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstResource | [int32](#int32) |  |  |






<a name="protos.expert.action.ClearTributeMemoryResult"></a>

### ClearTributeMemoryResult







<a name="protos.expert.action.DeleteBuilding"></a>

### DeleteBuilding



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.action.DeleteBuildingResult"></a>

### DeleteBuildingResult







<a name="protos.expert.action.DeleteUnit"></a>

### DeleteUnit



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |






<a name="protos.expert.action.DeleteUnitResult"></a>

### DeleteUnitResult







<a name="protos.expert.action.DisableRule"></a>

### DisableRule



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstRuleGroupId | [int32](#int32) |  |  |






<a name="protos.expert.action.DisableRuleResult"></a>

### DisableRuleResult







<a name="protos.expert.action.DisableSelf"></a>

### DisableSelf







<a name="protos.expert.action.DisableSelfResult"></a>

### DisableSelfResult







<a name="protos.expert.action.DisableTimer"></a>

### DisableTimer



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTimerId | [int32](#int32) |  |  |






<a name="protos.expert.action.DisableTimerResult"></a>

### DisableTimerResult







<a name="protos.expert.action.DoNothing"></a>

### DoNothing







<a name="protos.expert.action.DoNothingResult"></a>

### DoNothingResult







<a name="protos.expert.action.EnableRule"></a>

### EnableRule



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstRuleGroupId | [int32](#int32) |  |  |






<a name="protos.expert.action.EnableRuleResult"></a>

### EnableRuleResult







<a name="protos.expert.action.EnableTimer"></a>

### EnableTimer



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTimerId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.EnableTimerResult"></a>

### EnableTimerResult







<a name="protos.expert.action.EnableWallPlacement"></a>

### EnableWallPlacement



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPerimeter | [int32](#int32) |  |  |






<a name="protos.expert.action.EnableWallPlacementResult"></a>

### EnableWallPlacementResult







<a name="protos.expert.action.FeBreakPoint"></a>

### FeBreakPoint
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param1 | [int32](#int32) |  |  |
| param2 | [int32](#int32) |  |  |
| param3 | [int32](#int32) |  |  |
| param4 | [int32](#int32) |  |  |






<a name="protos.expert.action.FeBreakPointResult"></a>

### FeBreakPointResult
Only available in DE.






<a name="protos.expert.action.FeCcEffectAmount"></a>

### FeCcEffectAmount
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param1 | [int32](#int32) |  |  |
| param2 | [int32](#int32) |  |  |
| param3 | [int32](#int32) |  |  |
| param4 | [int32](#int32) |  |  |






<a name="protos.expert.action.FeCcEffectAmountResult"></a>

### FeCcEffectAmountResult
Only available in DE.






<a name="protos.expert.action.FeCcEffectPercent"></a>

### FeCcEffectPercent
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param1 | [int32](#int32) |  |  |
| param2 | [int32](#int32) |  |  |
| param3 | [int32](#int32) |  |  |
| param4 | [int32](#int32) |  |  |






<a name="protos.expert.action.FeCcEffectPercentResult"></a>

### FeCcEffectPercentResult
Only available in DE.






<a name="protos.expert.action.FeGetSignal"></a>

### FeGetSignal
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param1 | [int32](#int32) |  |  |
| param2 | [int32](#int32) |  |  |
| param3 | [int32](#int32) |  |  |






<a name="protos.expert.action.FeGetSignalResult"></a>

### FeGetSignalResult
Only available in DE.






<a name="protos.expert.action.FeSetSignal"></a>

### FeSetSignal
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param1 | [int32](#int32) |  |  |
| param2 | [int32](#int32) |  |  |
| param3 | [int32](#int32) |  |  |
| param4 | [int32](#int32) |  |  |






<a name="protos.expert.action.FeSetSignalResult"></a>

### FeSetSignalResult
Only available in DE.






<a name="protos.expert.action.GenerateRandomNumber"></a>

### GenerateRandomNumber



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.GenerateRandomNumberResult"></a>

### GenerateRandomNumberResult







<a name="protos.expert.action.Log"></a>

### Log



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inTextString | [string](#string) |  |  |






<a name="protos.expert.action.LogResult"></a>

### LogResult







<a name="protos.expert.action.LogTrace"></a>

### LogTrace



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.LogTraceResult"></a>

### LogTraceResult







<a name="protos.expert.action.ReleaseEscrow"></a>

### ReleaseEscrow



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResource | [int32](#int32) |  |  |






<a name="protos.expert.action.ReleaseEscrowResult"></a>

### ReleaseEscrowResult







<a name="protos.expert.action.Research"></a>

### Research



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTechId | [int32](#int32) |  |  |






<a name="protos.expert.action.ResearchResult"></a>

### ResearchResult







<a name="protos.expert.action.Resign"></a>

### Resign







<a name="protos.expert.action.ResignResult"></a>

### ResignResult







<a name="protos.expert.action.SellCommodity"></a>

### SellCommodity



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstCommodity | [int32](#int32) |  |  |






<a name="protos.expert.action.SellCommodityResult"></a>

### SellCommodityResult







<a name="protos.expert.action.SetAuthorEmail"></a>

### SetAuthorEmail



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inTextString | [string](#string) |  |  |






<a name="protos.expert.action.SetAuthorEmailResult"></a>

### SetAuthorEmailResult







<a name="protos.expert.action.SetAuthorName"></a>

### SetAuthorName



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inTextString | [string](#string) |  |  |






<a name="protos.expert.action.SetAuthorNameResult"></a>

### SetAuthorNameResult







<a name="protos.expert.action.SetAuthorVersion"></a>

### SetAuthorVersion



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inTextString | [string](#string) |  |  |






<a name="protos.expert.action.SetAuthorVersionResult"></a>

### SetAuthorVersionResult







<a name="protos.expert.action.SetDifficultyParameter"></a>

### SetDifficultyParameter



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstDiffParameterId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.SetDifficultyParameterResult"></a>

### SetDifficultyParameterResult







<a name="protos.expert.action.SetDoctrine"></a>

### SetDoctrine



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.SetDoctrineResult"></a>

### SetDoctrineResult







<a name="protos.expert.action.SetEscrowPercentage"></a>

### SetEscrowPercentage



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResource | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.SetEscrowPercentageResult"></a>

### SetEscrowPercentageResult







<a name="protos.expert.action.SetGoal"></a>

### SetGoal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstGoalId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.SetGoalResult"></a>

### SetGoalResult







<a name="protos.expert.action.SetSharedGoal"></a>

### SetSharedGoal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstGoalId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.SetSharedGoalResult"></a>

### SetSharedGoalResult







<a name="protos.expert.action.SetSignal"></a>

### SetSignal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstSignalId | [int32](#int32) |  |  |






<a name="protos.expert.action.SetSignalResult"></a>

### SetSignalResult







<a name="protos.expert.action.SetStance"></a>

### SetStance



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstESPlayerStance | [int32](#int32) |  |  |






<a name="protos.expert.action.SetStanceResult"></a>

### SetStanceResult







<a name="protos.expert.action.SetStrategicNumber"></a>

### SetStrategicNumber



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstSnId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.SetStrategicNumberResult"></a>

### SetStrategicNumberResult







<a name="protos.expert.action.SkyboxClearSignal"></a>

### SkyboxClearSignal
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param | [int32](#int32) |  |  |






<a name="protos.expert.action.SkyboxClearSignalResult"></a>

### SkyboxClearSignalResult
Only available in DE.






<a name="protos.expert.action.SkyboxSetNameMode"></a>

### SkyboxSetNameMode
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param | [int32](#int32) |  |  |






<a name="protos.expert.action.SkyboxSetNameModeResult"></a>

### SkyboxSetNameModeResult
Only available in DE.






<a name="protos.expert.action.Spy"></a>

### Spy







<a name="protos.expert.action.SpyResult"></a>

### SpyResult







<a name="protos.expert.action.Taunt"></a>

### Taunt



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTauntId | [int32](#int32) |  |  |






<a name="protos.expert.action.TauntResult"></a>

### TauntResult







<a name="protos.expert.action.TauntUsingRange"></a>

### TauntUsingRange



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTauntId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.TauntUsingRangeResult"></a>

### TauntUsingRangeResult







<a name="protos.expert.action.Train"></a>

### Train



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |






<a name="protos.expert.action.TrainResult"></a>

### TrainResult



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| success | [bool](#bool) |  |  |






<a name="protos.expert.action.TributeToPlayer"></a>

### TributeToPlayer



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstResource | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |






<a name="protos.expert.action.TributeToPlayerResult"></a>

### TributeToPlayerResult







<a name="protos.expert.action.UpAddCostData"></a>

### UpAddCostData



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpAddCostDataResult"></a>

### UpAddCostDataResult







<a name="protos.expert.action.UpAddObjectById"></a>

### UpAddObjectById



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstSearchSource | [int32](#int32) |  |  |
| inConstId | [int32](#int32) |  |  |
| inGoalId | [int32](#int32) |  |  |
| inSnId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpAddObjectByIdResult"></a>

### UpAddObjectByIdResult







<a name="protos.expert.action.UpAddObjectCost"></a>

### UpAddObjectCost



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstObjectId | [int32](#int32) |  |  |
| inGoalObjectId | [int32](#int32) |  |  |
| inSnObjectId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpAddObjectCostResult"></a>

### UpAddObjectCostResult







<a name="protos.expert.action.UpAddPoint"></a>

### UpAddPoint



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint1 | [int32](#int32) |  |  |
| inGoalPoint2 | [int32](#int32) |  |  |
| inConstCount | [int32](#int32) |  |  |
| inGoalCount | [int32](#int32) |  |  |
| inSnCount | [int32](#int32) |  |  |






<a name="protos.expert.action.UpAddPointResult"></a>

### UpAddPointResult







<a name="protos.expert.action.UpAddResearchCost"></a>

### UpAddResearchCost



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTechId | [int32](#int32) |  |  |
| inGoalTechId | [int32](#int32) |  |  |
| inSnTechId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpAddResearchCostResult"></a>

### UpAddResearchCostResult







<a name="protos.expert.action.UpAssignBuilders"></a>

### UpAssignBuilders



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstBuildingId | [int32](#int32) |  |  |
| inGoalBuildingId | [int32](#int32) |  |  |
| inSnBuildingId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpAssignBuildersResult"></a>

### UpAssignBuildersResult







<a name="protos.expert.action.UpBoundPoint"></a>

### UpBoundPoint



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| outGoalPoint | [int32](#int32) |  |  |
| inGoalPoint | [int32](#int32) |  |  |






<a name="protos.expert.action.UpBoundPointResult"></a>

### UpBoundPointResult







<a name="protos.expert.action.UpBoundPrecisePoint"></a>

### UpBoundPrecisePoint



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |
| inConstPrecise | [int32](#int32) |  |  |
| inConstBorder | [int32](#int32) |  |  |
| inGoalBorder | [int32](#int32) |  |  |
| inSnBorder | [int32](#int32) |  |  |






<a name="protos.expert.action.UpBoundPrecisePointResult"></a>

### UpBoundPrecisePointResult







<a name="protos.expert.action.UpBuild"></a>

### UpBuild



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPlacementType | [int32](#int32) |  |  |
| inGoalEscrowState | [int32](#int32) |  |  |
| inConstBuildingId | [int32](#int32) |  |  |
| inGoalBuildingId | [int32](#int32) |  |  |
| inSnBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpBuildLine"></a>

### UpBuildLine



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint1 | [int32](#int32) |  |  |
| inGoalPoint2 | [int32](#int32) |  |  |
| inConstBuildingId | [int32](#int32) |  |  |
| inGoalBuildingId | [int32](#int32) |  |  |
| inSnBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpBuildLineResult"></a>

### UpBuildLineResult







<a name="protos.expert.action.UpBuildResult"></a>

### UpBuildResult







<a name="protos.expert.action.UpBuyCommodity"></a>

### UpBuyCommodity



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResourceAmount | [int32](#int32) |  |  |
| inGoalResourceAmount | [int32](#int32) |  |  |
| inSnResourceAmount | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpBuyCommodityResult"></a>

### UpBuyCommodityResult







<a name="protos.expert.action.UpCcAddResource"></a>

### UpCcAddResource



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResourceAmount | [int32](#int32) |  |  |
| inGoalResourceAmount | [int32](#int32) |  |  |
| inSnResourceAmount | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpCcAddResourceResult"></a>

### UpCcAddResourceResult







<a name="protos.expert.action.UpCcSendCheat"></a>

### UpCcSendCheat



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inTextCode | [string](#string) |  |  |






<a name="protos.expert.action.UpCcSendCheatResult"></a>

### UpCcSendCheatResult







<a name="protos.expert.action.UpChangeName"></a>

### UpChangeName



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inTextNewName | [string](#string) |  |  |






<a name="protos.expert.action.UpChangeNameResult"></a>

### UpChangeNameResult







<a name="protos.expert.action.UpChatDataToAll"></a>

### UpChatDataToAll



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inTextFormattedString | [string](#string) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpChatDataToAllResult"></a>

### UpChatDataToAllResult







<a name="protos.expert.action.UpChatDataToAllUsingId"></a>

### UpChatDataToAllUsingId
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param1 | [int32](#int32) |  |  |
| param2 | [int32](#int32) |  |  |
| param3 | [int32](#int32) |  |  |






<a name="protos.expert.action.UpChatDataToAllUsingIdResult"></a>

### UpChatDataToAllUsingIdResult
Only available in DE.






<a name="protos.expert.action.UpChatDataToPlayer"></a>

### UpChatDataToPlayer



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inTextFormattedString | [string](#string) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpChatDataToPlayerResult"></a>

### UpChatDataToPlayerResult







<a name="protos.expert.action.UpChatDataToPlayerUsingId"></a>

### UpChatDataToPlayerUsingId
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param1 | [int32](#int32) |  |  |
| param2 | [int32](#int32) |  |  |
| param3 | [int32](#int32) |  |  |
| param4 | [int32](#int32) |  |  |






<a name="protos.expert.action.UpChatDataToPlayerUsingIdResult"></a>

### UpChatDataToPlayerUsingIdResult
Only available in DE.






<a name="protos.expert.action.UpChatDataToSelf"></a>

### UpChatDataToSelf



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inTextFormattedString | [string](#string) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpChatDataToSelfResult"></a>

### UpChatDataToSelfResult







<a name="protos.expert.action.UpCleanSearch"></a>

### UpCleanSearch



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstSearchSource | [int32](#int32) |  |  |
| inConstObjectData | [int32](#int32) |  |  |
| inConstSearchOrder | [int32](#int32) |  |  |






<a name="protos.expert.action.UpCleanSearchResult"></a>

### UpCleanSearchResult







<a name="protos.expert.action.UpCopyPoint"></a>

### UpCopyPoint



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| outGoalPoint | [int32](#int32) |  |  |
| inGoalPoint | [int32](#int32) |  |  |






<a name="protos.expert.action.UpCopyPointResult"></a>

### UpCopyPointResult







<a name="protos.expert.action.UpCreateGroup"></a>

### UpCreateGroup



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalIndex | [int32](#int32) |  |  |
| inGoalCount | [int32](#int32) |  |  |
| inConstGroupId | [int32](#int32) |  |  |
| inGoalGroupId | [int32](#int32) |  |  |
| inSnGroupId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpCreateGroupResult"></a>

### UpCreateGroupResult







<a name="protos.expert.action.UpCrossTiles"></a>

### UpCrossTiles



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ioGoalPoint | [int32](#int32) |  |  |
| inGoalPoint | [int32](#int32) |  |  |
| inConstTiles | [int32](#int32) |  |  |
| inGoalTiles | [int32](#int32) |  |  |
| inSnTiles | [int32](#int32) |  |  |






<a name="protos.expert.action.UpCrossTilesResult"></a>

### UpCrossTilesResult







<a name="protos.expert.action.UpDeleteDistantFarms"></a>

### UpDeleteDistantFarms



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpDeleteDistantFarmsResult"></a>

### UpDeleteDistantFarmsResult







<a name="protos.expert.action.UpDeleteIdleUnits"></a>

### UpDeleteIdleUnits



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstIdleType | [int32](#int32) |  |  |






<a name="protos.expert.action.UpDeleteIdleUnitsResult"></a>

### UpDeleteIdleUnitsResult







<a name="protos.expert.action.UpDeleteObjects"></a>

### UpDeleteObjects



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |
| inGoalUnitId | [int32](#int32) |  |  |
| inSnUnitId | [int32](#int32) |  |  |
| inConstHitPoints | [int32](#int32) |  |  |
| inGoalHitPoints | [int32](#int32) |  |  |
| inSnHitPoints | [int32](#int32) |  |  |






<a name="protos.expert.action.UpDeleteObjectsResult"></a>

### UpDeleteObjectsResult







<a name="protos.expert.action.UpDisbandGroupType"></a>

### UpDisbandGroupType



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstGroupType | [int32](#int32) |  |  |






<a name="protos.expert.action.UpDisbandGroupTypeResult"></a>

### UpDisbandGroupTypeResult







<a name="protos.expert.action.UpDropResources"></a>

### UpDropResources



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResource | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpDropResourcesResult"></a>

### UpDropResourcesResult







<a name="protos.expert.action.UpFilterDistance"></a>

### UpFilterDistance



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstMinDistance | [int32](#int32) |  |  |
| inGoalMinDistance | [int32](#int32) |  |  |
| inSnMinDistance | [int32](#int32) |  |  |
| inConstMaxDistance | [int32](#int32) |  |  |
| inGoalMaxDistance | [int32](#int32) |  |  |
| inSnMaxDistance | [int32](#int32) |  |  |






<a name="protos.expert.action.UpFilterDistanceResult"></a>

### UpFilterDistanceResult







<a name="protos.expert.action.UpFilterExclude"></a>

### UpFilterExclude



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstCmdId | [int32](#int32) |  |  |
| inConstActionId | [int32](#int32) |  |  |
| inConstOrderId | [int32](#int32) |  |  |
| inConstClassId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpFilterExcludeResult"></a>

### UpFilterExcludeResult







<a name="protos.expert.action.UpFilterGarrison"></a>

### UpFilterGarrison



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstMinGarrison | [int32](#int32) |  |  |
| inGoalMinGarrison | [int32](#int32) |  |  |
| inSnMinGarrison | [int32](#int32) |  |  |
| inConstMaxGarrison | [int32](#int32) |  |  |
| inGoalMaxGarrison | [int32](#int32) |  |  |
| inSnMaxGarrison | [int32](#int32) |  |  |






<a name="protos.expert.action.UpFilterGarrisonResult"></a>

### UpFilterGarrisonResult







<a name="protos.expert.action.UpFilterInclude"></a>

### UpFilterInclude



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstCmdId | [int32](#int32) |  |  |
| inConstActionId | [int32](#int32) |  |  |
| inConstOrderId | [int32](#int32) |  |  |
| inConstOnMainland | [int32](#int32) |  |  |






<a name="protos.expert.action.UpFilterIncludeResult"></a>

### UpFilterIncludeResult







<a name="protos.expert.action.UpFilterRange"></a>

### UpFilterRange



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstMinGarrison | [int32](#int32) |  |  |
| inConstMaxGarrison | [int32](#int32) |  |  |
| inConstMinDistance | [int32](#int32) |  |  |
| inConstMaxDistance | [int32](#int32) |  |  |






<a name="protos.expert.action.UpFilterRangeResult"></a>

### UpFilterRangeResult







<a name="protos.expert.action.UpFilterStatus"></a>

### UpFilterStatus



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstObjectStatus | [int32](#int32) |  |  |
| inGoalObjectStatus | [int32](#int32) |  |  |
| inSnObjectStatus | [int32](#int32) |  |  |
| inConstObjectList | [int32](#int32) |  |  |
| inGoalObjectList | [int32](#int32) |  |  |
| inSnObjectList | [int32](#int32) |  |  |






<a name="protos.expert.action.UpFilterStatusResult"></a>

### UpFilterStatusResult







<a name="protos.expert.action.UpFindFlare"></a>

### UpFindFlare



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| outGoalPoint | [int32](#int32) |  |  |






<a name="protos.expert.action.UpFindFlareResult"></a>

### UpFindFlareResult







<a name="protos.expert.action.UpFindLocal"></a>

### UpFindLocal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |
| inGoalUnitId | [int32](#int32) |  |  |
| inSnUnitId | [int32](#int32) |  |  |
| inConstCount | [int32](#int32) |  |  |
| inGoalCount | [int32](#int32) |  |  |
| inSnCount | [int32](#int32) |  |  |






<a name="protos.expert.action.UpFindLocalResult"></a>

### UpFindLocalResult







<a name="protos.expert.action.UpFindNextPlayer"></a>

### UpFindNextPlayer



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPlayerStance | [int32](#int32) |  |  |
| inConstFindPlayerMethod | [int32](#int32) |  |  |
| ioGoalPlayerId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpFindNextPlayerResult"></a>

### UpFindNextPlayerResult







<a name="protos.expert.action.UpFindPlayer"></a>

### UpFindPlayer



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPlayerStance | [int32](#int32) |  |  |
| inConstFindPlayerMethod | [int32](#int32) |  |  |
| outGoalPlayerId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpFindPlayerFlare"></a>

### UpFindPlayerFlare



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| outGoalPoint | [int32](#int32) |  |  |






<a name="protos.expert.action.UpFindPlayerFlareResult"></a>

### UpFindPlayerFlareResult







<a name="protos.expert.action.UpFindPlayerResult"></a>

### UpFindPlayerResult







<a name="protos.expert.action.UpFindRemote"></a>

### UpFindRemote



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |
| inGoalUnitId | [int32](#int32) |  |  |
| inSnUnitId | [int32](#int32) |  |  |
| inConstCount | [int32](#int32) |  |  |
| inGoalCount | [int32](#int32) |  |  |
| inSnCount | [int32](#int32) |  |  |






<a name="protos.expert.action.UpFindRemoteResult"></a>

### UpFindRemoteResult







<a name="protos.expert.action.UpFindResource"></a>

### UpFindResource



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResource | [int32](#int32) |  |  |
| inGoalResource | [int32](#int32) |  |  |
| inSnResource | [int32](#int32) |  |  |
| inConstCount | [int32](#int32) |  |  |
| inGoalCount | [int32](#int32) |  |  |
| inSnCount | [int32](#int32) |  |  |






<a name="protos.expert.action.UpFindResourceResult"></a>

### UpFindResourceResult







<a name="protos.expert.action.UpFindStatusLocal"></a>

### UpFindStatusLocal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |
| inGoalUnitId | [int32](#int32) |  |  |
| inSnUnitId | [int32](#int32) |  |  |
| inConstCount | [int32](#int32) |  |  |
| inGoalCount | [int32](#int32) |  |  |
| inSnCount | [int32](#int32) |  |  |






<a name="protos.expert.action.UpFindStatusLocalResult"></a>

### UpFindStatusLocalResult







<a name="protos.expert.action.UpFindStatusRemote"></a>

### UpFindStatusRemote



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |
| inGoalUnitId | [int32](#int32) |  |  |
| inSnUnitId | [int32](#int32) |  |  |
| inConstCount | [int32](#int32) |  |  |
| inGoalCount | [int32](#int32) |  |  |
| inSnCount | [int32](#int32) |  |  |






<a name="protos.expert.action.UpFindStatusRemoteResult"></a>

### UpFindStatusRemoteResult







<a name="protos.expert.action.UpFullResetSearch"></a>

### UpFullResetSearch







<a name="protos.expert.action.UpFullResetSearchResult"></a>

### UpFullResetSearchResult







<a name="protos.expert.action.UpGarrison"></a>

### UpGarrison



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstObjectId | [int32](#int32) |  |  |
| inConstUnitId | [int32](#int32) |  |  |
| inGoalUnitId | [int32](#int32) |  |  |
| inSnUnitId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGarrisonResult"></a>

### UpGarrisonResult







<a name="protos.expert.action.UpGatherInside"></a>

### UpGatherInside



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstBuildingId | [int32](#int32) |  |  |
| inGoalBuildingId | [int32](#int32) |  |  |
| inSnBuildingId | [int32](#int32) |  |  |
| inConstState | [int32](#int32) |  |  |
| inGoalState | [int32](#int32) |  |  |
| inSnState | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGatherInsideResult"></a>

### UpGatherInsideResult







<a name="protos.expert.action.UpGetAlliedTarget"></a>

### UpGetAlliedTarget
Only available in AoC.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param1 | [int32](#int32) |  |  |
| param2 | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetAlliedTargetResult"></a>

### UpGetAlliedTargetResult
Only available in AoC.






<a name="protos.expert.action.UpGetAttackerClass"></a>

### UpGetAttackerClass



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| outGoalSourceClass | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetAttackerClassResult"></a>

### UpGetAttackerClassResult







<a name="protos.expert.action.UpGetCostDelta"></a>

### UpGetCostDelta



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| outGoalId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetCostDeltaResult"></a>

### UpGetCostDeltaResult







<a name="protos.expert.action.UpGetEvent"></a>

### UpGetEvent



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstEventId | [int32](#int32) |  |  |
| inGoalEventId | [int32](#int32) |  |  |
| inSnEventId | [int32](#int32) |  |  |
| outGoalValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetEventResult"></a>

### UpGetEventResult







<a name="protos.expert.action.UpGetFact"></a>

### UpGetFact



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstFactId | [int32](#int32) |  |  |
| inConstParam | [int32](#int32) |  |  |
| outGoalData | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetFactMax"></a>

### UpGetFactMax



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstFactId | [int32](#int32) |  |  |
| inConstParam | [int32](#int32) |  |  |
| outGoalData | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetFactMaxResult"></a>

### UpGetFactMaxResult







<a name="protos.expert.action.UpGetFactMin"></a>

### UpGetFactMin



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstFactId | [int32](#int32) |  |  |
| inConstParam | [int32](#int32) |  |  |
| outGoalData | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetFactMinResult"></a>

### UpGetFactMinResult







<a name="protos.expert.action.UpGetFactResult"></a>

### UpGetFactResult







<a name="protos.expert.action.UpGetFactSum"></a>

### UpGetFactSum



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstFactId | [int32](#int32) |  |  |
| inConstParam | [int32](#int32) |  |  |
| outGoalData | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetFactSumResult"></a>

### UpGetFactSumResult







<a name="protos.expert.action.UpGetFocusFact"></a>

### UpGetFocusFact



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstFactId | [int32](#int32) |  |  |
| inConstParam | [int32](#int32) |  |  |
| outGoalData | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetFocusFactResult"></a>

### UpGetFocusFactResult







<a name="protos.expert.action.UpGetGroupSize"></a>

### UpGetGroupSize



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstGroupId | [int32](#int32) |  |  |
| inGoalGroupId | [int32](#int32) |  |  |
| inSnGroupId | [int32](#int32) |  |  |
| outGoalSize | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetGroupSizeResult"></a>

### UpGetGroupSizeResult







<a name="protos.expert.action.UpGetGuardState"></a>

### UpGetGuardState
Only available in AoC.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| outGoalState | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetGuardStateResult"></a>

### UpGetGuardStateResult
Only available in AoC.






<a name="protos.expert.action.UpGetIndirectGoal"></a>

### UpGetIndirectGoal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstGoalId | [int32](#int32) |  |  |
| inGoalGoalId | [int32](#int32) |  |  |
| inSnGoalId | [int32](#int32) |  |  |
| outGoalValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetIndirectGoalResult"></a>

### UpGetIndirectGoalResult







<a name="protos.expert.action.UpGetObjectData"></a>

### UpGetObjectData



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstObjectData | [int32](#int32) |  |  |
| outGoalData | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetObjectDataResult"></a>

### UpGetObjectDataResult







<a name="protos.expert.action.UpGetObjectTargetData"></a>

### UpGetObjectTargetData



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstObjectData | [int32](#int32) |  |  |
| outGoalData | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetObjectTargetDataResult"></a>

### UpGetObjectTargetDataResult







<a name="protos.expert.action.UpGetObjectTypeData"></a>

### UpGetObjectTypeData



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTypeId | [int32](#int32) |  |  |
| inGoalTypeId | [int32](#int32) |  |  |
| inSnTypeId | [int32](#int32) |  |  |
| inConstObjectData | [int32](#int32) |  |  |
| outGoalData | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetObjectTypeDataResult"></a>

### UpGetObjectTypeDataResult







<a name="protos.expert.action.UpGetPathDistance"></a>

### UpGetPathDistance



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |
| inConstStrict | [int32](#int32) |  |  |
| outGoalData | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetPathDistanceResult"></a>

### UpGetPathDistanceResult







<a name="protos.expert.action.UpGetPlayerColor"></a>

### UpGetPlayerColor



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| outGoalColorId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetPlayerColorResult"></a>

### UpGetPlayerColorResult







<a name="protos.expert.action.UpGetPlayerFact"></a>

### UpGetPlayerFact



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstFactId | [int32](#int32) |  |  |
| inConstParam | [int32](#int32) |  |  |
| outGoalData | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetPlayerFactResult"></a>

### UpGetPlayerFactResult







<a name="protos.expert.action.UpGetPoint"></a>

### UpGetPoint



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPositionType | [int32](#int32) |  |  |
| outGoalPoint | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetPointContains"></a>

### UpGetPointContains



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |
| outGoalGoalId | [int32](#int32) |  |  |
| inConstObjectId | [int32](#int32) |  |  |
| inGoalObjectId | [int32](#int32) |  |  |
| inSnObjectId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetPointContainsResult"></a>

### UpGetPointContainsResult







<a name="protos.expert.action.UpGetPointDistance"></a>

### UpGetPointDistance



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint1 | [int32](#int32) |  |  |
| inGoalPoint2 | [int32](#int32) |  |  |
| outGoalDistance | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetPointDistanceResult"></a>

### UpGetPointDistanceResult







<a name="protos.expert.action.UpGetPointElevation"></a>

### UpGetPointElevation



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |
| outGoalData | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetPointElevationResult"></a>

### UpGetPointElevationResult







<a name="protos.expert.action.UpGetPointResult"></a>

### UpGetPointResult







<a name="protos.expert.action.UpGetPointTerrain"></a>

### UpGetPointTerrain



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |
| outGoalTerrain | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetPointTerrainResult"></a>

### UpGetPointTerrainResult







<a name="protos.expert.action.UpGetPointZone"></a>

### UpGetPointZone



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |
| outGoalData | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetPointZoneResult"></a>

### UpGetPointZoneResult







<a name="protos.expert.action.UpGetPreciseTime"></a>

### UpGetPreciseTime



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalStart | [int32](#int32) |  |  |
| outGoalTime | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetPreciseTimeResult"></a>

### UpGetPreciseTimeResult







<a name="protos.expert.action.UpGetProjectilePlayer"></a>

### UpGetProjectilePlayer



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstProjectileType | [int32](#int32) |  |  |
| outGoalPlayerId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetProjectilePlayerResult"></a>

### UpGetProjectilePlayerResult







<a name="protos.expert.action.UpGetRuleId"></a>

### UpGetRuleId



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| outGoalRuleId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetRuleIdResult"></a>

### UpGetRuleIdResult







<a name="protos.expert.action.UpGetSearchState"></a>

### UpGetSearchState



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| outGoalState | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetSearchStateResult"></a>

### UpGetSearchStateResult







<a name="protos.expert.action.UpGetSharedGoal"></a>

### UpGetSharedGoal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstSharedGoalId | [int32](#int32) |  |  |
| inGoalSharedGoalId | [int32](#int32) |  |  |
| inSnSharedGoalId | [int32](#int32) |  |  |
| outGoalValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetSharedGoalResult"></a>

### UpGetSharedGoalResult







<a name="protos.expert.action.UpGetSignal"></a>

### UpGetSignal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstSignalId | [int32](#int32) |  |  |
| inGoalSignalId | [int32](#int32) |  |  |
| inSnSignalId | [int32](#int32) |  |  |
| outGoalValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetSignalResult"></a>

### UpGetSignalResult







<a name="protos.expert.action.UpGetTargetFact"></a>

### UpGetTargetFact



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstFactId | [int32](#int32) |  |  |
| inConstParam | [int32](#int32) |  |  |
| outGoalData | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetTargetFactResult"></a>

### UpGetTargetFactResult







<a name="protos.expert.action.UpGetThreatData"></a>

### UpGetThreatData



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| outGoalElapsedTime | [int32](#int32) |  |  |
| outGoalPlayerId | [int32](#int32) |  |  |
| outGoalSourceClass | [int32](#int32) |  |  |
| outGoalTargetClass | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetThreatDataResult"></a>

### UpGetThreatDataResult







<a name="protos.expert.action.UpGetTimer"></a>

### UpGetTimer



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTimerId | [int32](#int32) |  |  |
| inGoalTimerId | [int32](#int32) |  |  |
| inSnTimerId | [int32](#int32) |  |  |
| outGoalValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetTimerResult"></a>

### UpGetTimerResult







<a name="protos.expert.action.UpGetTreatyData"></a>

### UpGetTreatyData
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetTreatyDataResult"></a>

### UpGetTreatyDataResult
Only available in DE.






<a name="protos.expert.action.UpGetUpgradeId"></a>

### UpGetUpgradeId
Only available in AoC.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstCount | [int32](#int32) |  |  |
| inGoalTypeId | [int32](#int32) |  |  |
| outGoalUpgradeId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetUpgradeIdResult"></a>

### UpGetUpgradeIdResult
Only available in AoC.






<a name="protos.expert.action.UpGetVictoryData"></a>

### UpGetVictoryData



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| outGoalPlayerId | [int32](#int32) |  |  |
| outGoalType | [int32](#int32) |  |  |
| outGoalTime | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetVictoryDataResult"></a>

### UpGetVictoryDataResult







<a name="protos.expert.action.UpGetVictoryLimit"></a>

### UpGetVictoryLimit



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| outGoalLimit | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGetVictoryLimitResult"></a>

### UpGetVictoryLimitResult







<a name="protos.expert.action.UpGuardUnit"></a>

### UpGuardUnit



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstObjectId | [int32](#int32) |  |  |
| inConstUnitId | [int32](#int32) |  |  |
| inGoalUnitId | [int32](#int32) |  |  |
| inSnUnitId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpGuardUnitResult"></a>

### UpGuardUnitResult







<a name="protos.expert.action.UpJumpDirect"></a>

### UpJumpDirect



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstRuleId | [int32](#int32) |  |  |
| inGoalRuleId | [int32](#int32) |  |  |
| inSnRuleId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpJumpDirectResult"></a>

### UpJumpDirectResult







<a name="protos.expert.action.UpJumpDynamic"></a>

### UpJumpDynamic



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstRuleDelta | [int32](#int32) |  |  |
| inGoalRuleDelta | [int32](#int32) |  |  |
| inSnRuleDelta | [int32](#int32) |  |  |






<a name="protos.expert.action.UpJumpDynamicResult"></a>

### UpJumpDynamicResult







<a name="protos.expert.action.UpJumpRule"></a>

### UpJumpRule



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstRuleDelta | [int32](#int32) |  |  |






<a name="protos.expert.action.UpJumpRuleResult"></a>

### UpJumpRuleResult







<a name="protos.expert.action.UpLerpPercent"></a>

### UpLerpPercent



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ioGoalPoint | [int32](#int32) |  |  |
| inGoalPoint | [int32](#int32) |  |  |
| inConstPercent | [int32](#int32) |  |  |
| inGoalPercent | [int32](#int32) |  |  |
| inSnPercent | [int32](#int32) |  |  |






<a name="protos.expert.action.UpLerpPercentResult"></a>

### UpLerpPercentResult







<a name="protos.expert.action.UpLerpTiles"></a>

### UpLerpTiles



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ioGoalPoint | [int32](#int32) |  |  |
| inGoalPoint | [int32](#int32) |  |  |
| inConstTiles | [int32](#int32) |  |  |
| inGoalTiles | [int32](#int32) |  |  |
| inSnTiles | [int32](#int32) |  |  |






<a name="protos.expert.action.UpLerpTilesResult"></a>

### UpLerpTilesResult







<a name="protos.expert.action.UpLogData"></a>

### UpLogData



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPlain | [int32](#int32) |  |  |
| inTextFormattedString | [string](#string) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpLogDataResult"></a>

### UpLogDataResult







<a name="protos.expert.action.UpModifyEscrow"></a>

### UpModifyEscrow



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResource | [int32](#int32) |  |  |
| mathOp | [int32](#int32) |  |  |
| inOpValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpModifyEscrowResult"></a>

### UpModifyEscrowResult







<a name="protos.expert.action.UpModifyFlag"></a>

### UpModifyFlag



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ioGoalId | [int32](#int32) |  |  |
| mathOp | [int32](#int32) |  |  |
| inOpFlag | [int32](#int32) |  |  |






<a name="protos.expert.action.UpModifyFlagResult"></a>

### UpModifyFlagResult







<a name="protos.expert.action.UpModifyGoal"></a>

### UpModifyGoal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ioGoalId | [int32](#int32) |  |  |
| mathOp | [int32](#int32) |  |  |
| inOpValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpModifyGoalResult"></a>

### UpModifyGoalResult







<a name="protos.expert.action.UpModifyGroupFlag"></a>

### UpModifyGroupFlag



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstOn | [int32](#int32) |  |  |
| inConstGroupId | [int32](#int32) |  |  |
| inGoalGroupId | [int32](#int32) |  |  |
| inSnGroupId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpModifyGroupFlagResult"></a>

### UpModifyGroupFlagResult







<a name="protos.expert.action.UpModifySn"></a>

### UpModifySn



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| ioSnId | [int32](#int32) |  |  |
| mathOp | [int32](#int32) |  |  |
| inOpValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpModifySnResult"></a>

### UpModifySnResult







<a name="protos.expert.action.UpOutOfSync"></a>

### UpOutOfSync
Only available in AoC.






<a name="protos.expert.action.UpOutOfSyncResult"></a>

### UpOutOfSyncResult
Only available in AoC.






<a name="protos.expert.action.UpReleaseEscrow"></a>

### UpReleaseEscrow







<a name="protos.expert.action.UpReleaseEscrowResult"></a>

### UpReleaseEscrowResult







<a name="protos.expert.action.UpRemoveObjects"></a>

### UpRemoveObjects



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstSearchSource | [int32](#int32) |  |  |
| inConstObjectData | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpRemoveObjectsResult"></a>

### UpRemoveObjectsResult







<a name="protos.expert.action.UpRequestHunters"></a>

### UpRequestHunters



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpRequestHuntersResult"></a>

### UpRequestHuntersResult







<a name="protos.expert.action.UpResearch"></a>

### UpResearch



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalEscrowState | [int32](#int32) |  |  |
| inConstTechId | [int32](#int32) |  |  |
| inGoalTechId | [int32](#int32) |  |  |
| inSnTechId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpResearchResult"></a>

### UpResearchResult







<a name="protos.expert.action.UpResetAttackNow"></a>

### UpResetAttackNow







<a name="protos.expert.action.UpResetAttackNowResult"></a>

### UpResetAttackNowResult







<a name="protos.expert.action.UpResetBuilding"></a>

### UpResetBuilding



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPreserveResearch | [int32](#int32) |  |  |
| inConstBuildingId | [int32](#int32) |  |  |
| inGoalBuildingId | [int32](#int32) |  |  |
| inSnBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpResetBuildingResult"></a>

### UpResetBuildingResult







<a name="protos.expert.action.UpResetCostData"></a>

### UpResetCostData



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| outGoalId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpResetCostDataResult"></a>

### UpResetCostDataResult







<a name="protos.expert.action.UpResetFilters"></a>

### UpResetFilters







<a name="protos.expert.action.UpResetFiltersResult"></a>

### UpResetFiltersResult







<a name="protos.expert.action.UpResetGroup"></a>

### UpResetGroup



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstGroupId | [int32](#int32) |  |  |
| inGoalGroupId | [int32](#int32) |  |  |
| inSnGroupId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpResetGroupResult"></a>

### UpResetGroupResult







<a name="protos.expert.action.UpResetPlacement"></a>

### UpResetPlacement



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstBuildingId | [int32](#int32) |  |  |
| inGoalBuildingId | [int32](#int32) |  |  |
| inSnBuildingId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpResetPlacementResult"></a>

### UpResetPlacementResult







<a name="protos.expert.action.UpResetScouts"></a>

### UpResetScouts







<a name="protos.expert.action.UpResetScoutsResult"></a>

### UpResetScoutsResult







<a name="protos.expert.action.UpResetSearch"></a>

### UpResetSearch



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstLocalIndex | [int32](#int32) |  |  |
| inConstLocalList | [int32](#int32) |  |  |
| inConstRemoteIndex | [int32](#int32) |  |  |
| inConstRemoteList | [int32](#int32) |  |  |






<a name="protos.expert.action.UpResetSearchResult"></a>

### UpResetSearchResult







<a name="protos.expert.action.UpResetTargetPriorities"></a>

### UpResetTargetPriorities



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstPriorityType | [int32](#int32) |  |  |
| inConstMode | [int32](#int32) |  |  |






<a name="protos.expert.action.UpResetTargetPrioritiesResult"></a>

### UpResetTargetPrioritiesResult







<a name="protos.expert.action.UpResetUnit"></a>

### UpResetUnit



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |
| inGoalUnitId | [int32](#int32) |  |  |
| inSnUnitId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpResetUnitResult"></a>

### UpResetUnitResult







<a name="protos.expert.action.UpRetaskGatherers"></a>

### UpRetaskGatherers



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResource | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpRetaskGatherersResult"></a>

### UpRetaskGatherersResult







<a name="protos.expert.action.UpRetreatNow"></a>

### UpRetreatNow







<a name="protos.expert.action.UpRetreatNowResult"></a>

### UpRetreatNowResult







<a name="protos.expert.action.UpRetreatTo"></a>

### UpRetreatTo



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstObjectId | [int32](#int32) |  |  |
| inConstUnitId | [int32](#int32) |  |  |
| inGoalUnitId | [int32](#int32) |  |  |
| inSnUnitId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpRetreatToResult"></a>

### UpRetreatToResult







<a name="protos.expert.action.UpSellCommodity"></a>

### UpSellCommodity



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResourceAmount | [int32](#int32) |  |  |
| inGoalResourceAmount | [int32](#int32) |  |  |
| inSnResourceAmount | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSellCommodityResult"></a>

### UpSellCommodityResult







<a name="protos.expert.action.UpSendFlare"></a>

### UpSendFlare



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSendFlareResult"></a>

### UpSendFlareResult







<a name="protos.expert.action.UpSendScout"></a>

### UpSendScout



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstGroupType | [int32](#int32) |  |  |
| inConstScoutMethod | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSendScoutResult"></a>

### UpSendScoutResult







<a name="protos.expert.action.UpSetAttackStance"></a>

### UpSetAttackStance



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstUnitId | [int32](#int32) |  |  |
| inConstAttackStance | [int32](#int32) |  |  |
| inGoalAttackStance | [int32](#int32) |  |  |
| inSnAttackStance | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSetAttackStanceResult"></a>

### UpSetAttackStanceResult







<a name="protos.expert.action.UpSetDefensePriority"></a>

### UpSetDefensePriority



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstBuildingId | [int32](#int32) |  |  |
| inGoalBuildingId | [int32](#int32) |  |  |
| inSnBuildingId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSetDefensePriorityResult"></a>

### UpSetDefensePriorityResult







<a name="protos.expert.action.UpSetEvent"></a>

### UpSetEvent



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstEventId | [int32](#int32) |  |  |
| inGoalEventId | [int32](#int32) |  |  |
| inSnEventId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSetEventResult"></a>

### UpSetEventResult







<a name="protos.expert.action.UpSetGroup"></a>

### UpSetGroup



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstSearchSource | [int32](#int32) |  |  |
| inConstGroupId | [int32](#int32) |  |  |
| inGoalGroupId | [int32](#int32) |  |  |
| inSnGroupId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSetGroupResult"></a>

### UpSetGroupResult







<a name="protos.expert.action.UpSetIndirectGoal"></a>

### UpSetIndirectGoal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstGoalId | [int32](#int32) |  |  |
| inGoalGoalId | [int32](#int32) |  |  |
| inSnGoalId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSetIndirectGoalResult"></a>

### UpSetIndirectGoalResult







<a name="protos.expert.action.UpSetOffensePriority"></a>

### UpSetOffensePriority



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstObjectId | [int32](#int32) |  |  |
| inGoalObjectId | [int32](#int32) |  |  |
| inSnObjectId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSetOffensePriorityResult"></a>

### UpSetOffensePriorityResult







<a name="protos.expert.action.UpSetPlacementData"></a>

### UpSetPlacementData



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAllyPlayer | [int32](#int32) |  |  |
| inConstObjectId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSetPlacementDataResult"></a>

### UpSetPlacementDataResult







<a name="protos.expert.action.UpSetPreciseTargetPoint"></a>

### UpSetPreciseTargetPoint



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSetPreciseTargetPointResult"></a>

### UpSetPreciseTargetPointResult







<a name="protos.expert.action.UpSetSharedGoal"></a>

### UpSetSharedGoal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstSharedGoalId | [int32](#int32) |  |  |
| inGoalSharedGoalId | [int32](#int32) |  |  |
| inSnSharedGoalId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSetSharedGoalResult"></a>

### UpSetSharedGoalResult







<a name="protos.expert.action.UpSetSignal"></a>

### UpSetSignal



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstSignalId | [int32](#int32) |  |  |
| inGoalSignalId | [int32](#int32) |  |  |
| inSnSignalId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSetSignalResult"></a>

### UpSetSignalResult







<a name="protos.expert.action.UpSetTargetById"></a>

### UpSetTargetById



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstId | [int32](#int32) |  |  |
| inGoalId | [int32](#int32) |  |  |
| inSnId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSetTargetByIdResult"></a>

### UpSetTargetByIdResult







<a name="protos.expert.action.UpSetTargetObject"></a>

### UpSetTargetObject



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstSearchSource | [int32](#int32) |  |  |
| inConstIndex | [int32](#int32) |  |  |
| inGoalIndex | [int32](#int32) |  |  |
| inSnIndex | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSetTargetObjectResult"></a>

### UpSetTargetObjectResult







<a name="protos.expert.action.UpSetTargetPoint"></a>

### UpSetTargetPoint



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSetTargetPointResult"></a>

### UpSetTargetPointResult







<a name="protos.expert.action.UpSetTimer"></a>

### UpSetTimer



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTimerId | [int32](#int32) |  |  |
| inGoalTimerId | [int32](#int32) |  |  |
| inSnTimerId | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSetTimerResult"></a>

### UpSetTimerResult







<a name="protos.expert.action.UpSetupCostData"></a>

### UpSetupCostData



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstResetCost | [int32](#int32) |  |  |
| ioGoalId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpSetupCostDataResult"></a>

### UpSetupCostDataResult







<a name="protos.expert.action.UpStoreMapName"></a>

### UpStoreMapName



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstExtension | [int32](#int32) |  |  |






<a name="protos.expert.action.UpStoreMapNameResult"></a>

### UpStoreMapNameResult







<a name="protos.expert.action.UpStoreObjectName"></a>

### UpStoreObjectName







<a name="protos.expert.action.UpStoreObjectNameResult"></a>

### UpStoreObjectNameResult







<a name="protos.expert.action.UpStorePlayerChat"></a>

### UpStorePlayerChat



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.action.UpStorePlayerChatResult"></a>

### UpStorePlayerChatResult







<a name="protos.expert.action.UpStorePlayerName"></a>

### UpStorePlayerName



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |






<a name="protos.expert.action.UpStorePlayerNameResult"></a>

### UpStorePlayerNameResult







<a name="protos.expert.action.UpStoreTechName"></a>

### UpStoreTechName



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTechId | [int32](#int32) |  |  |
| inGoalTechId | [int32](#int32) |  |  |
| inSnTechId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpStoreTechNameResult"></a>

### UpStoreTechNameResult







<a name="protos.expert.action.UpStoreText"></a>

### UpStoreText



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstLanguageId | [int32](#int32) |  |  |
| inGoalLanguageId | [int32](#int32) |  |  |
| inSnLanguageId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpStoreTextResult"></a>

### UpStoreTextResult







<a name="protos.expert.action.UpStoreTypeName"></a>

### UpStoreTypeName



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTypeId | [int32](#int32) |  |  |
| inGoalTypeId | [int32](#int32) |  |  |
| inSnTypeId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpStoreTypeNameResult"></a>

### UpStoreTypeNameResult







<a name="protos.expert.action.UpTargetObjects"></a>

### UpTargetObjects



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstTarget | [int32](#int32) |  |  |
| inConstTargetAction | [int32](#int32) |  |  |
| inConstFormation | [int32](#int32) |  |  |
| inConstAttackStance | [int32](#int32) |  |  |






<a name="protos.expert.action.UpTargetObjectsResult"></a>

### UpTargetObjectsResult







<a name="protos.expert.action.UpTargetPoint"></a>

### UpTargetPoint



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalPoint | [int32](#int32) |  |  |
| inConstTargetAction | [int32](#int32) |  |  |
| inConstFormation | [int32](#int32) |  |  |
| inConstAttackStance | [int32](#int32) |  |  |






<a name="protos.expert.action.UpTargetPointResult"></a>

### UpTargetPointResult







<a name="protos.expert.action.UpTestharnessReport"></a>

### UpTestharnessReport
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param1 | [int32](#int32) |  |  |
| param2 | [int32](#int32) |  |  |
| param3 | [int32](#int32) |  |  |






<a name="protos.expert.action.UpTestharnessReportResult"></a>

### UpTestharnessReportResult
Only available in DE.






<a name="protos.expert.action.UpTestharnessTest"></a>

### UpTestharnessTest
Only available in DE.


| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| param1 | [int32](#int32) |  |  |
| param2 | [int32](#int32) |  |  |
| param3 | [int32](#int32) |  |  |
| param4 | [int32](#int32) |  |  |






<a name="protos.expert.action.UpTestharnessTestResult"></a>

### UpTestharnessTestResult
Only available in DE.






<a name="protos.expert.action.UpTrain"></a>

### UpTrain



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inGoalEscrowState | [int32](#int32) |  |  |
| inConstUnitId | [int32](#int32) |  |  |
| inGoalUnitId | [int32](#int32) |  |  |
| inSnUnitId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpTrainResult"></a>

### UpTrainResult







<a name="protos.expert.action.UpTributeToPlayer"></a>

### UpTributeToPlayer



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inPlayerAnyPlayer | [int32](#int32) |  |  |
| inConstResourceAmount | [int32](#int32) |  |  |
| inConstValue | [int32](#int32) |  |  |
| inGoalValue | [int32](#int32) |  |  |
| inSnValue | [int32](#int32) |  |  |






<a name="protos.expert.action.UpTributeToPlayerResult"></a>

### UpTributeToPlayerResult







<a name="protos.expert.action.UpUngarrison"></a>

### UpUngarrison



| Field | Type | Label | Description |
| ----- | ---- | ----- | ----------- |
| inConstObjectId | [int32](#int32) |  |  |
| inGoalObjectId | [int32](#int32) |  |  |
| inSnObjectId | [int32](#int32) |  |  |






<a name="protos.expert.action.UpUngarrisonResult"></a>

### UpUngarrisonResult







<a name="protos.expert.action.UpUpdateTargets"></a>

### UpUpdateTargets







<a name="protos.expert.action.UpUpdateTargetsResult"></a>

### UpUpdateTargetsResult






 

 

 

 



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

