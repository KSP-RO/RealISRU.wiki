Welcome to the RealISRU wiki!
http://forum.kerbalspaceprogram.com/index.php?/topic/109771-real-isru-development-thread/

InSitu Resource Utilization (ISRU)
gathering water, methane, CO2 and other resources from visited location. Thus reducing the amount needed to be carried by the mission.

2015 Study focused primarily on DRA 5.0 Mars mission requirements

https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/20150016009.pdf

Oxygen Extraction from Minerals:

https://ntrs.nasa.gov/archive/nasa/casi.ntrs.nasa.gov/20170001458.pdf

Current parts in VAB 
https://imgur.com/a/dHeAr#N87a18S

Current parts:
NAME	TECH	COST	ENTRY		Derived from part
RealISRU_Hex_Container	fuelSystems	2500	3500		new
RealISRU_Hex_Core_Pass	generalConstruction	1500	2500		new
RealISRU_Hex_Core_Tank	fuelSystems	2500	3500		new
RealISRU_Hex_Tank	fuelSystems	1500	2500		new
RealISRU_Hex_Tank_b	fuelSystems	1500	2500		new
RealISRU_Hex_Elektron	fuelSystems	1500	2500		new
RealISRU_Hex_FuelCell	fuelSystems	1500	2500		new
RealISRU_Hex_HaberBosch	fuelSystems	2500	3500		new
RealISRU_Hex_PSA	fuelSystems	2500	3500		new
RealISRU_Hex_Sabatier	fuelSystems	1500	2500		new
RealISRU_IceDrill	advMetalworks	50	2000		new
RealISRU_SabatierReactor	fuelSystems	1500	2500		new
RealISRU_WaterElectrolyzer	fuelSystems	1500	2500		new
KA_Drill_Radial_04	fuelSystems	1500	2500		new
RealISRU_SolidOxideElectrolyzer	fuelSystems	1500	2500		RealISRU_WaterElectrolyzer
RealISRU_MethanePyrolyzer	fuelSystems	1500	2500		RealISRU_WaterElectrolyzer
RealISRU_WaterGasShift	fuelSystems	1500	2500		RealISRU_SabatierReactor
RealISRU_BoschReaction	fuelSystems	1500	2500		RealISRU_SabatierReactor
RealISRU_AtmosphericIntakeSmall	aerodynamicSystems	10000	25000		CircularIntake
RealISRU_AtmosphericIntake2m	hypersonicFlight	1650	6200		radialEngineBody
RealISRU_HaberBoschProcess	advScienceTech	8000	24000		ISRU
RealISRU_AmmoniaOxidizer	advScienceTech	8000	24000		ISRU
RealISRU_FischerTropschReaction	advScienceTech	8000	24000		ISRU
Mars_Methane_1/4	propulsionSystems	240	2800		liquidEngineMini
Mars_Methane_1	propulsionSystems	240	2800		Mars_Methane_1/4
Mars_CO2_Intake_10	fuelSystems	2500	3500		RealISRU_Hex_PSA
Mars_CO2_Intake_100	fuelSystems	2500	3500		Mars_CO2_Intake_10
Mars_CO2_Intake_1000	fuelSystems	2500	3500		Mars_CO2_Intake_10
SE_RWGS_10	fuelSystems	1500	2500		RealISRU_BoschReaction
SE_RWGS_100	fuelSystems	1500	2500		SE_RWGS_10
SE_RWGS_1000	fuelSystems	1500	2500		SE_RWGS_10
ISRU_RTG_100	experimentalElectrics	23300	58000		rtg
RealISRU_LiquefactionArray	specializedElectrics	4500	13500		FuelCellArray
rtg100	experimentalElectrics	23300	58000		rtg