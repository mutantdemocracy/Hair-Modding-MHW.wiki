This page should give you a general idea of how to properly change a MRL3 in order to color materials for your hair properly.

**Which materials to use**
When modifying hair materials, you may be wondering which materials you want to use for that hair. The two main types of materials used for hair are **Standard**, such as _Ch_Pl_Standard_Mt_12_, and **Hair**, such as _Ch_Pl_Hair_Mt_00_. 

**Hair materials** are generally more shiny, look smoother, and have a value you can edit to change how shiny it is. There are also less hair materials that will naturally support a fur map(FM) and don't seem to naturally support color maps(CMM).
![](https://user-images.githubusercontent.com/61340241/79902157-d4c99c80-83c5-11ea-9b0a-c77fb9682e40.png)
![](https://user-images.githubusercontent.com/61340241/79902146-d1361580-83c5-11ea-9679-3c026aedb7cc.png)

**Standard** materials are usually more matte and tend to naturally support fur maps. They don't have a value to edit for shine. They have more of a grainy and realistic look to them.
![](https://user-images.githubusercontent.com/61340241/79902161-d85d2380-83c5-11ea-8feb-f9b5f3565842.png)

**Coloring hair**
When using a material for your hair in an armor, you'll want to use one that will use your CMM. A CMM set up properly lets you color any area properly colored in that CMM. Conversely, when using a material for player hair you will not be using a CMM, because player hair does not use the same system for color.

Here we see a value of zero in the red box. This tells the game that your material will not be using CMM and can instead be colored when used as a player hair. 
![](https://user-images.githubusercontent.com/61340241/79902126-c8454400-83c5-11ea-9317-bda80b0430c3.png)

This coloring does not work when used in an armor slot. **Standard** materials don't generally have this value set to zero, but it can be set to this to allow it to be colored when used as a player hair.
![](https://user-images.githubusercontent.com/61340241/79902165-db581400-83c5-11ea-8417-49ce0ff81140.png)

Setting it to zero on an armor can also help by negating the use of a CMM on a material that you do not want to be using one. This means you won't have to black out a CMM, but can instead just change the value to zero.

Here we see a value of four inside the red box. This tells the game that you will be using a CMM, if one is properly able to be used by that material and the file path has been set up correctly.
![](https://user-images.githubusercontent.com/61340241/79902130-cc716180-83c5-11ea-9ff9-3bd1c6a9ce8a.png)

You can set this to four in the instance that you have a part or parts of your hair's model that you don't want being effected by coloring.