`enum {
	 //  = 2,	// Error parsing: Empty enum name
	DESTRUCTENGINE = 2,
	DESTRUCTDEFAULT = 6,
	DESTRUCTWRECK = 7,
	DESTRUCTTREE = 3,
	DESTRUCTTENT = 4,
	STABILIZEDINAXISX = 1,
	STABILIZEDINAXESXYZ = 4,
	STABILIZEDINAXISY = 2,
	STABILIZEDINAXESBOTH = 3,
	DESTRUCTNO = 0,
	STABILIZEDINAXESNONE = 0,
	DESTRUCTMAN = 5,
	DESTRUCTBUILDING = 1,
};

class CfgPatches {
	class example_retexture_config {
		units[] = {};
		weapons[] = {};
		requiredVersion = 0.1;
		requiredAddons[] = {"A3_Characters_F_BLUFOR"};
	};
};

class CfgVehicles {

	class B_Soldier_base_F;

	class sert_operator : B_Soldier_base_F {
		_generalMacro = "B_Soldier_F"; //unsure what this does
		scope = 2;
		displayName = "SERT Operator";
		nakedUniform = "U_BasicBody"; //class for "naked" body
		uniformClass = "SERT_OP"; //the uniform item
		hiddenSelections[] = {"Camo"};
		hiddenSelectionsTextures[] = {"OLRPG_SERT\Data\sert_operator.paa"};

		linkedItems[] = {"example_PlateCarrier1_rgr", "example_HelmetB", "NVGoggles", "ItemMap", "ItemCompass", "ItemWatch", "ItemRadio"};
		respawnLinkedItems[] = {"example_PlateCarrier1_rgr", "example_HelmetB", "NVGoggles", "ItemMap", "ItemCompass", "ItemWatch", "ItemRadio"};
	};
	class sert_specialist  : B_Soldier_base_F {
		_generalMacro = "B_Soldier_F"; //unsure what this does
		scope = 2;
		displayName = "SERT Specialist";
		nakedUniform = "U_BasicBody"; //class for "naked" body
		uniformClass = "SERT_SP"; //the uniform item
		hiddenSelections[] = {"Camo"};
		hiddenSelectionsTextures[] = {"OLRPG_SERT\Data\sert_specialist.paa"};

		linkedItems[] = {"example_PlateCarrier1_rgr", "example_HelmetB", "NVGoggles", "ItemMap", "ItemCompass", "ItemWatch", "ItemRadio"};
		respawnLinkedItems[] = {"example_PlateCarrier1_rgr", "example_HelmetB", "NVGoggles", "ItemMap", "ItemCompass", "ItemWatch", "ItemRadio"};
	};
		class sert_corporal : B_Soldier_base_F {
		_generalMacro = "B_Soldier_F"; //unsure what this does
		scope = 2;
		displayName = "SERT Corporal";
		nakedUniform = "U_BasicBody"; //class for "naked" body
		uniformClass = "SERT_CPL"; //the uniform item
		hiddenSelections[] = {"Camo"};
		hiddenSelectionsTextures[] = {"OLRPG_SERT\Data\sert_corporal.paa"};

		linkedItems[] = {"example_PlateCarrier1_rgr", "example_HelmetB", "NVGoggles", "ItemMap", "ItemCompass", "ItemWatch", "ItemRadio"};
		respawnLinkedItems[] = {"example_PlateCarrier1_rgr", "example_HelmetB", "NVGoggles", "ItemMap", "ItemCompass", "ItemWatch", "ItemRadio"};
	};
		class sert_sergeant : B_Soldier_base_F {
		_generalMacro = "B_Soldier_F"; //unsure what this does
		scope = 2;
		displayName = "SERT Sergeant";
		nakedUniform = "U_BasicBody"; //class for "naked" body
		uniformClass = "SERT_SGT"; //the uniform item
		hiddenSelections[] = {"Camo"};
		hiddenSelectionsTextures[] = {"OLRPG_SERT\Data\sert_sergeant.paa"};

		linkedItems[] = {"example_PlateCarrier1_rgr", "example_HelmetB", "NVGoggles", "ItemMap", "ItemCompass", "ItemWatch", "ItemRadio"};
		respawnLinkedItems[] = {"example_PlateCarrier1_rgr", "example_HelmetB", "NVGoggles", "ItemMap", "ItemCompass", "ItemWatch", "ItemRadio"};
	};
		class sert_lieutenant : B_Soldier_base_F {
		_generalMacro = "B_Soldier_F"; //unsure what this does
		scope = 2;
		displayName = "SERT Lieutenant";
		nakedUniform = "U_BasicBody"; //class for "naked" body
		uniformClass = "SERT_LT"; //the uniform item
		hiddenSelections[] = {"Camo"};
		hiddenSelectionsTextures[] = {"OLRPG_SERT\Data\sert_lieutenant.paa"};

		linkedItems[] = {"example_PlateCarrier1_rgr", "example_HelmetB", "NVGoggles", "ItemMap", "ItemCompass", "ItemWatch", "ItemRadio"};
		respawnLinkedItems[] = {"example_PlateCarrier1_rgr", "example_HelmetB", "NVGoggles", "ItemMap", "ItemCompass", "ItemWatch", "ItemRadio"};
	};
		class sert_captain : B_Soldier_base_F {
		_generalMacro = "B_Soldier_F"; //unsure what this does
		scope = 2;
		displayName = "SERT Captain";
		nakedUniform = "U_BasicBody"; //class for "naked" body
		uniformClass = "SERT_CPT"; //the uniform item
		hiddenSelections[] = {"Camo"};
		hiddenSelectionsTextures[] = {"OLRPG_SERT\Data\sert_captains.paa"};

		linkedItems[] = {"example_PlateCarrier1_rgr", "example_HelmetB", "NVGoggles", "ItemMap", "ItemCompass", "ItemWatch", "ItemRadio"};
		respawnLinkedItems[] = {"example_PlateCarrier1_rgr", "example_HelmetB", "NVGoggles", "ItemMap", "ItemCompass", "ItemWatch", "ItemRadio"};
	};
	
};

class cfgWeapons {
	class Uniform_Base;
	class UniformItem;
	
	class SERT_OP : Uniform_Base {
		scope = 2;
		displayName = "SERT OPERATOR";
		picture = "-";
		model = "\A3\characters_f_beta\INDEP\ia_soldier_01.p3d";
		
		class ItemInfo : UniformItem {
			uniformModel = "-";
			uniformClass = "sert_operator"; //would be same as our made soldier class
			containerClass = "Supply20"; //how much it can carry
			mass = 80; //how much it weights
		};
	};

	class SERT_SP : Uniform_Base {
		scope = 2;
		displayName = "SERT SPECIALIST";
		picture = "-";
		model = "\A3\characters_f_beta\INDEP\ia_soldier_01.p3d";
		
		class ItemInfo : UniformItem {
			uniformModel = "-";
			uniformClass = "sert_specialist"; //would be same as our made soldier class
			containerClass = "Supply20"; //how much it can carry
			mass = 80; //how much it weights
		};
	};
	
	class SERT_CPL : Uniform_Base {
		scope = 2;
		displayName = "SERT CORPORAL";
		picture = "-";
		model = "\A3\characters_f_beta\INDEP\ia_soldier_01.p3d";
		
		class ItemInfo : UniformItem {
			uniformModel = "-";
			uniformClass = "sert_corporal"; //would be same as our made soldier class
			containerClass = "Supply20"; //how much it can carry
			mass = 80; //how much it weights
		};
	};

	class SERT_SGT : Uniform_Base {
		scope = 2;
		displayName = "SERT SERGEANT";
		picture = "-";
		model = "\A3\characters_f_beta\INDEP\ia_soldier_01.p3d";
		
		class ItemInfo : UniformItem {
			uniformModel = "-";
			uniformClass = "sert_sergeant"; //would be same as our made soldier class
			containerClass = "Supply20"; //how much it can carry
			mass = 80; //how much it weights
		};
	};

	class SERT_LT : Uniform_Base {
		scope = 2;
		displayName = "SERT LIEUTENANT";
		picture = "-";
		model = "\A3\characters_f_beta\INDEP\ia_soldier_01.p3d";
		
		class ItemInfo : UniformItem {
			uniformModel = "-";
			uniformClass = "sert_lieutenant"; //would be same as our made soldier class
			containerClass = "Supply20"; //how much it can carry
			mass = 80; //how much it weights
		};
	};

 	class SERT_CPT : Uniform_Base {
		scope = 2;
		displayName = "SERT CAPTAIN";
		picture = "-";
		model = "\A3\characters_f_beta\INDEP\ia_soldier_01.p3d";
		
		class ItemInfo : UniformItem {
			uniformModel = "-";
			uniformClass = "sert_captain"; //would be same as our made soldier class
			containerClass = "Supply20"; //how much it can carry
			mass = 80; //how much it weights
		};
	};


	class ItemCore;
	class HeadgearItem;
	
	class example_HelmetB : ItemCore {
		scope = 2;
		weaponPoolAvailable = 1;
		displayName = "Example helmet";
		picture = "\A3\characters_f\Data\UI\icon_H_HelmetB_CA.paa";
		model = "\A3\Characters_F\BLUFOR\headgear_b_helmet_ballistic";
		hiddenSelections[] = {"camo"};
		hiddenSelectionsTextures[] = {"OLRPG_SERT\Data\sert_helm_black.paa"};
		
		class ItemInfo : HeadgearItem {
			mass = 100;
			uniformModel = "\A3\Characters_F\BLUFOR\headgear_b_helmet_ballistic";
			modelSides[] = {3, 1};
			armor = 3*0.5;
			passThrough = 0.8;
			hiddenSelections[] = {"camo"};
		};
	};

	class Vest_Base;
	class VestItem;
	
	class example_PlateCarrier1_rgr : Vest_Base {
		scope = 2;
		displayName = "SERT VEST";
		picture = "\A3\characters_f\Data\UI\icon_V_plate_carrier_1_CA.paa";
		model = "\A3\Characters_F\BLUFOR\equip_b_vest02";
		hiddenSelections[] = {"camo"};
		hiddenSelectionsTextures[] = {"OLRPG_SERT\Data\sert_vest_white.paa"};
		
		class ItemInfo : VestItem {
			uniformModel = "\A3\Characters_F\BLUFOR\equip_b_vest02";
			containerClass = "Supply100";
			mass = 50;
			armor = 5*0.5;
			passThrough = 0.7;
			hiddenSelections[] = {"camo"};
		};
	};
};`