### You will learn here how to use this code so you don't hurt yourself

Personally, I have been using this code since version 1.12.2. Of course I use minecraft spigot
In the [examples](https://github.com/Ziomkeee/YamlConfigSpigot/tree/master/src/main/java/pl/qdev/YamlConfigSpigot/examples) directory I described 2 options, the most commonly used. You can see there how to download or save data to a file, and also how to save an ItemStack item and restore it after saving.

***

#### First step
You need to copy the [Config.java](https://github.com/Ziomkeee/YamlConfigSpigot/blob/master/src/main/java/pl/qdev/YamlConfigSpigot/Config.java) file into your project. You can name it whatever you like, remember that you will use this name in your project later. I used the name Config.java and this is how it will be described later in this tutorial.

#### Second step

In the config file you need to change the line from `public static Main plugin = Main.getPlugin(Main.class);`, where you replace **Main** with the name of your main class. _**Keep letters case!**_

#### Third step

In your main class, in onEnable you need to add a line that is responsible for creating yaml files. The file names are set by you and later used in your project.
 - for multiple files: `Config.setupConfigs("name1", "name2", "name3");`
 - for single file: `Config.setupConfigs("name1");`

#### Fourth step

Now you can operate on the files you created. You can also create files in your plugin, they will be generated in the plugin folder along with the content you type into them.

***

##### If there is an error somewhere or you have a problem with something, create an issue.