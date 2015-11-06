
Dans le fichier : \Aiekillu_Rebelles\CosaNostra\Config.cpp

Remplacer :


`class CfgPatches {`

	`class Aiekillu_Rebelle_CN {`
		`units[] = {};`
		`weapons[] = {};`
		`requiredVersion = 0.1;`
		`requiredAddons[] = {};`
			`};`
`};`



Par : 


`class CfgPatches {`
	`class Aiekillu_Rebelle_CN`
	`{`
		`units[] = {};`
		`weapons[] = {}; `
		`requiredVersion = 1.0; `
		`requiredAddons[] = {"A3_Weapons_F", "A3_Characters_F_BLUFOR"}; `
	`};`
`};`



(Regle le bug des equipement suivant manquant ( Bob / Casquette / Casque / Gillet pare balle (Ifrit et orca manquant j'ai pas trouvé l'erreur, mais ce n'est pas le plus important))

Merci pour tout :)