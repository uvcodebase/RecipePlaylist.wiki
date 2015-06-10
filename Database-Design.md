Ingredients

Recipes
  - List of ingredient
```Javascript
recipe:{
		ingredients:[
			{
				"id":1,//egg
				"quantity":20,
				"measure":"",//how to do singular items vs grams, ounces, cups, etc. "each?"
			},
			{
				"id":2,//flour
				"quantity":4,
				"measure":"cups",
			},
			{
				"id":666,//bird bones
				"quantity":13,
				"measure":"tsp",
			},
		],
		directions:[
			{
				"direction":"Crack {1} (eggs) in a large bowl, shells and all, and whisk while cackaling loudly.",
				"elapsed_time":30,
			},
			{
				"direction":"Slowly stir in {2} (flour), mix until smooth",
				"elapsed_time":10,
			},
			{
				"direction":"Grind bird bones with a mortal and pestile",
				"elapsed_time":10,
			},
			
		],	
	}


	//If an ingredient is not listed, do we let people add their own, like meta tags? does that break the idea of caloric information?
	ingredient_material:{
		id:1,
		name:"Egg",
		//Some kind of per base value caloric information?
	}
```