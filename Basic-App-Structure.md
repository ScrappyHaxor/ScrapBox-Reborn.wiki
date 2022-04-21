# Differences from Monogame # 
A large difference you notice immediately if you come from Monogame is that the core "Game" class looks a bit different and is missing a few methods. But don't panic yet. It makes more sense than you think.

## The main class ## 
Take a look at these example classes:
**App.cs**
```cs
namespace MyGame
{
    public class App : ScrapApp
    {
        public App()
        {

        }

        protected override void Initialize()
        {
            base.Initialize();
        }

        protected override void PostInitialize()
        {
            base.PostInitialize();
        }

        protected override void Exit(object o, EventArgs e)
        {
            base.Exit(o, e);
        }
    }
```

**Program.cs**
```cs
namespace MyGame
{
    public static class Program
    {
        [STAThread]
        static void Main(string[] args) => new App().Run(args);
    }
}
```

`LoadContent`, `Update`, and `Draw` is missing. Which might make you scratch your head, where do you go to load content or draw textures if there are no methods? That's where Scenes come in. ScrapBox-Reborn's `ScrapApp` class aims to make the line between what is the main class of the app and what is a scene or level containing a bunch of layers that are being drawn. This distinction allows the framework to easily hot-swap scenes without any interference and teaches good programming practice. You may also notice that there's a method called PostInitialize. Internally, this method is just run immediately after Monogames standard `Initialize`, it's simply there to make the line between graphics initialization and app initialization clearer.

## Scenes ##

Now back to scenes, how do we create one?

It's relatively straightforward but has a few methods that might seem confusing at first. Take a look at this sample class. 
**MyScene.cs**
```cs
namespace MyGame
{
    public class MyScene : Scene
    {
        public MyScene(ScrapApp app) : base(app)
        {

        }

        public override void Initialize()
        {
            base.Initialize();
        }

        public override void LoadAssets()
        {
            base.LoadAssets();
        }

        public override void Load(params object[] args)
        {
            base.Load(args);
        }

        public override void UnloadAssets()
        {
            base.UnloadAssets();
        }

        public override void Unload()
        {
            base.Unload();
        }

        public override void PreStackTick(double dt)
        {
            base.PreStackTick(dt);
        }

        public override void PostStackTick(double dt)
        {
            base.PostStackTick(dt);
        }

        public override void PreStackRender()
        {
            base.PreStackRender();
        }

        public override void PostStackRender()
        {
            base.PostStackRender();
        }
    }
}
```

Now, there's a lot to unpack here so let us take it one step at a time. You might have noticed that the constructor takes in our app, just roll with it, for now, I will get back to it later.

* `Initialize`: Works the exact same way as Monogame's implementation used to initialize window graphics.
* `LoadAssets`: This is a new method and essentially a replacement for LoadContent. We will get back to this method later but just know that it's the place where you load assets using ScrapBox-Remastered's `AssetManager` which we will get back to later.
* `Load`: This is a new method where you load the actual level. ScrapBox's philosophy is that all variables in a scene should be null or disposed of when a scene is unloaded. This means that you create all objects that are supposed to be in the level on load in this method. 
* `UnloadAssets`: This is a new method where any assets used are unloaded with the `AssetManager`. Note that this method is typically almost always empty as the `AssetManager` unloads assets by itself.
* `Unload`: This is where you actually set all the instance variables to null and unload them. We don't want to promote the use of unnecessary memory between scenes.

### Layer tangent ###

Now before we cover the last four methods I would like to introduce two concepts. A `LayerStack` and a `Layer`, now if you are familiar with any modern photo editing software the word "layer" is probably ringing a bell. The way layers work in this framework is exactly the same as in any photo editing program. You can create layers, or use the default existing ones. By default, ScrapBox-Reborn has 3 pre-made layers: Background, Foreground, and UI. They are exactly what they sound like, a background layer for background drawing, a foreground layer for foreground objects such as the player or enemies, and a UI layer for the interface. Each layer has its own set of systems such as a `SpriteSystem` or a `CollisionSystem`. We will get into this later. 

But for now, just know that each layer runs separately and in a specific order. Background->Foreground->UI. This order can be modified and will be covered later in greater detail. Meaning if you draw something in the background layer and then in the foreground layer and finally the UI layer, the thing you drew in UI will be topmost while what you drew in the foreground will be under and finally what you draw in the background will be last. But layers don't just affect rendering. It also affects what can interact with what, as an example: an object on the background layer will never be able to collide with an object on the foreground layer. This makes sense and gives tons of freedom such as giving background sprites colliders without actually interfering with gameplay if you want some sort of physics background.

So this is basically the relationship between these concepts.
![Layers](https://user-images.githubusercontent.com/18161937/164506340-bd1b1a82-d41a-4979-8432-3d405b3ea05a.png)

Now for the last 4 methods of the **MyScene.cs** class
* `PreStackTick`: Tick is a word I use instead of Update. I just like it more, for no real reason, this method runs before any layers run their own tick methods. Meaning this is an update method that runs before the first layer has been updated
* `PostStackTick`: This is essentially the same as `PreStackTick` except it runs after all the layers tick method (update method) have run.
* `PreStackRender`: Render is a word I use instead of Draw. Sounds a bit more proper. This method runs before any layers run their own render methods. Meaning this is a draw method that runs before the first layer has been drawn.
* `PostStackRender`: This is essentially the same as `PreStackRender` except it runs after all layers render method (draw method) have run.

## Registering a scene ##
Now that we have a scene we can register it and actually start using it via the `SceneManager`. To do so see the example below taken from the `MyApp` class example from earlier

**App.cs**
```cs
private MyScene sceneInstance;

MyApp()
{
        sceneInstance = new MyScene(this); //Here we see the constructor parameter that we discussed earlier.
        SceneManager.RegisterScene("My Scene Nickname", sceneInstance); //We will use the scene nickname later
}

protected override void Initialize()
{
        SceneManager.SwapScene("My Scene Nickname", LaunchArguments); //And viola its just that easy. LaunchArguments is optional.
}
```

## What now? ## 

Now you have successfully created a scene, registered it into the app and swapped to it. What now? Next we will cover actually creating objects to render onto the layers.