### Item Tags
If you have some items that you feel should fit into one of the packs, but it isn't, Pack it up! has a series of item tags you can add to that will allow those items to fit in. The tags are:
* `pack_it_up:block_items` (Blockpack)
* `pack_it_up:ore_items` (Orepack)
* `pack_it_up:plant_items` (Plantpack)
* `pack_it_up:tool_items` (Toolpack)
* `pack_it_up:magic_items` (Magicpack)
* `pack_it_up:food_items` (Lunchpack)

Adding to a tag is easy-peasy! Make a datapack following instructions you can find on the Minecraft wiki, and in the `pack_it_up` namespace folder, add a `tags` subfolder, an `items` subfolder in that, then add a .json file with one of the names above. In that json simply list out the items you'd like to add to the pack like so (namespace would be something like `minecraft` or `pack_it_up`):
```java
{
	"replace": false,
	"values": [
		"namespace1:item_to_add_1",
                "namespace1:item_to_add_2",
		"#namespace1:tag_to_add_1",
		"namespace2:item_from_second_mod"
	]
}
```

Below is an example of the subfolders you'll need inside your data pack, as well as an example plant_items.json file.
![image](https://user-images.githubusercontent.com/72876796/215296581-be65d982-0d73-4b13-aea8-b902921d0a13.png)
