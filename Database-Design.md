Ingredients

Recipes
  - List of ingredient
```Javascript
recipe:{
	title:"Grandma's Bird Bread",
        servings: 5
	summary:"My grandmother made the best bird bread that anyone ever had. This is her family heritage recipe",
	categories:["bread","desert"],
	ingredients:[
		{
			"idn":"egg",//egg
			"quantity":20,
			"unit":"singular",
			//how to do singular items vs grams, ounces, cups, etc. "each?"
                        "type" : raw ingredient
		},
		{
			"idn":"flour",//flour
			"quantity":4,
			"unit":"cups",
                        "type" : raw ingredient
		},
		{
			"idn":"bird bones",//bird bones
			"quantity":13,
			"unit":"tsp",
                        "type" : raw ingredient
		},
                {
                        "idn" : "Grandma's cookies",
                        "quantity" : 1,
                        "unit" : 4 servings
                        "type" : recipe
                }
	],
	instructions:[
		{
			"instruction":"Crack {'egg'} in a large bowl, shells and all, and whisk while cackling loudly.",
			"elapsed_time":30,
		},
		{
			"instruction":"Slowly stir in {'flour'}, mix until smooth",
			"elapsed_time":10,
                        "picture" : picture Object
		},
		{
			"instruction":"Grind {'bird bones'} with a mortar and pestle",
			"elapsed_time":10,
		},
		{
			"instruction":"Bake in a wood fired oven at 500 degrees for 50 minutes",
			"elapsed_time":50,
		}
		
	],	
        pictures : [{file: "delicious.jpg", caption: "This is delicious"}]
        source : "Gramma"
}


//If an ingredient is not listed, do we let people add their own, 
    //like meta tags? does that break the idea of caloric information?
ingredient_material:{
	idn:"egg",
	name:"Egg",
	description:"It comes from a chicken. Usually",
	//Some kind of per base value caloric information?
}
```