`
{ 
	"DungeonConfig" : [
		{
			"biomes" : ["Fen", "Lush Swamp", "Quagmire"],
			"levels" : {
				"0" : {
					"theme" : {
						"base" : "SPRUCE",
						"primary" : {
							"walls" : {
								"type" : "JUMBLE", "data" : [
									{"type" : "METABLOCK", "data" : {"id" : 160}},
									{"type" : "METABLOCK", "data" : {"id" : 161}},
									{"type" : "METABLOCK", "data" : {"id" : 1928}}
								]
							},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 1928}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 1929}}
						},
						"secondary" : {
							"walls" : {"type" : "METABLOCK", "data" : {"id" : 1947, "meta" : 2}},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 1933, "meta" : 2}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 1954}}
						}
					}
				},
				"1" : {
					"theme" : {
						"base" : "SPRUCE",
						"primary" : {
							"walls" : {
								"type" : "WEIGHTED", "data" : [
									{"type" : "METABLOCK", "data" : {"id" : 160}, "weight" : 5},
									{"type" : "METABLOCK", "data" : {"id" : 161}, "weight" : 20},
									{"type" : "METABLOCK", "data" : {"id" : 1928}, "weight" : 20}
								]
							},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 1928}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 1929}}
						},
						"secondary" : {
							"walls" : {"type" : "METABLOCK", "data" : {"id" : 1947, "meta" : 2}},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 1933, "meta" : 2}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 1954}}
						}
					}
				}
			}
		},
		{
			"biomes" : ["Frost Forest", "Ice Plains", "Ice Mountains", "Arctic"],
			"levels" : {
				"0" : {
					"theme" : {
						"base" : "SPRUCE",
						"primary" : {
							"walls" : {
								"type" : "JUMBLE", "data" : [
									{"type" : "METABLOCK", "data" : {"id" : 2805, "meta" : 3}},
									{"type" : "METABLOCK", "data" : {"id" : 2805, "meta" : 2}},
									{"type" : "METABLOCK", "data" : {"id" : 2805, "meta" : 1}},
									{"type" : "METABLOCK", "data" : {"id" : 2805, "meta" : 7}},
									{"type" : "METABLOCK", "data" : {"id" : 2805, "meta" : 11}}
								]
							},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 2805, "meta" : 13}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 2774}}
						},
						"secondary" : {
							"walls" : {"type" : "METABLOCK", "data" : {"id" : 2805, "meta" : 5}},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 2772, "meta" : 6}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 2779}}
						}
					}
				}
			}
		},
		{
			"biomes" : ["Lush Desert", "Badlands", "Mesa"],
			"levels" : {
				"0" : {
					"theme" : {
						"base" : "SPRUCE",
						"primary" : {
							"walls" : {
								"type" : "WEIGHTED", "data" : [
									{"type" : "METABLOCK", "data" : {"id" : 162, "meta" : 2}, "weight" : 200},
									{"type" : "METABLOCK", "data" : {"id" : 162, "meta" : 1}, "weight" : 15},
									{"type" : "METABLOCK", "data" : {"id" : 162}, "weight" : 10}
								]
							},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 1935, "meta" : 2}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 1940}}
						},
						"secondary" : {
							"walls" : {"type" : "METABLOCK", "data" : {"id" : 162}},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 1933}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 1952}}
						}
					}
				}
			}
		},
		{
			"biomes" : ["Desert", "Dunes", "Brushland"],
			"levels" : {
				"0" : {
					"theme" : {
						"base" : "SPRUCE",
						"primary" : {
							"walls" : {
								"type" : "WEIGHTED", "data" : [
									{"type" : "JUMBLE", "weight" : 100, "data" : [
										{"type" : "METABLOCK", "data" : {"id" : 2788, "meta" : 3}},
										{"type" : "METABLOCK", "data" : {"id" : 2788, "meta" : 8}},
										{"type" : "METABLOCK", "data" : {"id" : 2788, "meta" : 12}},
										{"type" : "METABLOCK", "data" : {"id" : 2788, "meta" : 13}},
										{"type" : "METABLOCK", "data" : {"id" : 2788, "meta" : 14}}
									]},
									{"type" : "JUMBLE", "weight" : 10, "data" : [
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 0}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 1}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 2}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 3}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 4}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 5}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 6}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 7}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 8}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 9}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 10}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 11}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 12}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 13}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 14}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 15}}
									]}
								]
							},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 2788, "meta" : 4}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 128}}
						},
						"secondary" : {
							"walls" : {
								"type" : "JUMBLE", "data" : [
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 0}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 1}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 2}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 3}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 4}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 5}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 6}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 7}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 8}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 9}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 10}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 11}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 12}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 13}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 14}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 15}}
								]
							},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 2788, "meta" : 6}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 128}}
						}
					}
				},
				"1" : {
					"theme" : {
						"base" : "SPRUCE",
						"primary" : {
							"walls" : {
								"type" : "WEIGHTED", "data" : [
									{"type" : "JUMBLE", "weight" : 100, "data" : [
										{"type" : "METABLOCK", "data" : {"id" : 2788, "meta" : 3}},
										{"type" : "METABLOCK", "data" : {"id" : 2788, "meta" : 8}},
										{"type" : "METABLOCK", "data" : {"id" : 2788, "meta" : 12}},
										{"type" : "METABLOCK", "data" : {"id" : 2788, "meta" : 13}},
										{"type" : "METABLOCK", "data" : {"id" : 2788, "meta" : 14}}
									]},
									{"type" : "JUMBLE", "weight" : 10, "data" : [
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 0}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 1}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 2}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 3}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 4}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 5}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 6}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 7}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 8}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 9}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 10}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 11}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 12}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 13}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 14}},
										{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 15}}
									]}
								]
							},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 2788, "meta" : 4}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 128}}
						},
						"secondary" : {
							"walls" : {
								"type" : "JUMBLE", "data" : [
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 0}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 1}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 2}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 3}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 4}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 5}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 6}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 7}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 8}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 9}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 10}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 11}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 12}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 13}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 14}},
									{"type" : "METABLOCK", "data" : {"id" : 2789, "meta" : 15}}
								]
							},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 2788, "meta" : 6}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 128}}
						}
					}
				}
			}
		},
		{
			"biomes" : ["Maple Wood", "Timber"],
			"levels" : {
				"0" : {
					"theme" : {
						"base" : "SPRUCE",
						"primary" : {
							"walls" : {
								"type" : "JUMBLE", "data" : [
									{"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 6}},
									{"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 5}},
									{"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 4}},
									{"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 3}},
									{"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 2}}
								]
							},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 15}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 2739}}
						},
						"secondary" : {
							"walls" : {"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 13}},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 8}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 2742}}
						}
					}
				},
				"1" : {
					"theme" : {
						"base" : "SPRUCE",
						"primary" : {
							"walls" : {
								"type" : "JUMBLE", "data" : [
									{"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 6}},
									{"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 5}},
									{"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 4}},
									{"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 3}},
									{"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 2}}
								]
							},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 15}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 2739}}
						},
						"secondary" : {
							"walls" : {"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 13}},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 2735, "meta" : 8}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 2742}}
						}
					}
				}
			}
		},
		{
			"biomes" : ["Rainforest", "Lavender Fields", "Grassland", "Hot Springs", "Origin Valley", "Magical Forest", "Overgrown Greens"],
			"levels" : {
				"0" : {
					"theme" : {
						"base" : "SPRUCE",
						"primary" : {
							"walls" : {
								"type" : "JUMBLE", "data" : [
									{"type" : "METABLOCK", "data" : {"id" : 2746, "meta" : 12}},
									{"type" : "METABLOCK", "data" : {"id" : 2746, "meta" : 13}},
									{"type" : "METABLOCK", "data" : {"id" : 2746, "meta" : 14}}
								]
							},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 2747, "meta" : 12}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 2757}}
						},
						"secondary" : {
							"walls" : {"type" : "METABLOCK", "data" : {"id" : 2746, "meta" : 11}},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 2747, "meta" : 11}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 2757}}
						}
					}
				},
				"0" : {
					"theme" : {
						"base" : "SPRUCE",
						"primary" : {
							"walls" : {
								"type" : "JUMBLE", "data" : [
									{"type" : "METABLOCK", "data" : {"id" : 2746, "meta" : 12}},
									{"type" : "METABLOCK", "data" : {"id" : 2746, "meta" : 13}},
									{"type" : "METABLOCK", "data" : {"id" : 2746, "meta" : 14}}
								]
							},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 2747, "meta" : 12}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 2757}}
						},
						"secondary" : {
							"walls" : {"type" : "METABLOCK", "data" : {"id" : 2746, "meta" : 11}},
							"pillar" : {"type" : "METABLOCK", "data" : {"id" : 2747, "meta" : 11}},
							"stair" : {"type" : "METABLOCK", "data" : {"id" : 2757}}
						}
					}
				}
			}
		}
	]
}
`