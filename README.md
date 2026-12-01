![Utylith Mods: An open-source shaders mod compatible with OptiFine shader packs](docs/banner.png)

# Utylith Mods

## Links

* **Visit [our website](https://irisshaders.dev) for downloads and pretty screenshots!**
* * **Visit [Modrinth](https://modrinth.com/shaders) to find shader packs!**
* Visit [our Discord server](https://discord.gg/jQJnav2jPu) to chat about the mod and get support! It's also a great place to get development updates right as they're happening.
* Visit [the developer documentation](https://github.com/RyzzXCODING/UtylithMods/tree/main/docs/development) for information on developing, building, and contributing to Utylith Mods!

## FAQ

- Find answers to frequently asked questions on our [FAQ page](docs/faq.md).
- Iris supports almost all shader packs, but a list of unsupported shader packs is available [here](docs/unsupportedshaders.md).
- A list of unfixable limitations in Iris is available [here](docs/usage/limitations.md).

## About Utylith Mods

Utylith Mods is a fork of [Iris Shaders](https://github.com/IrisShaders/iris), an open-source shaders mod for Minecraft that is compatible with existing OptiFine shader packs.

This fork preserves all original Iris features, GUI, shader compatibility, and visual quality, while applying targeted fixes for:

- Texture loading and resource pack reload issues
- Particle rendering (Ender Pearl, Eye of Ender, item/block/entity particles)
- Rendering pipeline and debug pipeline (`debug_filled_box`) stability
- Mixin compatibility across Minecraft versions
- Resource lifecycle and GPU resource management

It also includes safe, feature-preserving CPU/GPU optimizations and provides separate builds for:

- **Minecraft 26.3** — Fabric Loader 0.20.1
- **Minecraft 1.21.11** — Fabric Loader 0.20.1

Iris was originally created to fill a void in the Minecraft customization and graphical enhancement community: the lack of an open-source shaders mod that would let players load their favorite shader packs on modern versions of the game, while retaining performance and compatibility with modpacks. OptiFine, the current dominant mod for loading shader packs, has restrictive licensing that firmly stands in the way of any sort of tinkering, and is fairly notorious for having compatibility issues with the mods that I like. It's also mutually incompatible with Sodium, the best rendering optimization mod in existence by a large margin. ShadersMod was never updated past 1.12, and it lacks support for many of the many modern popular shader packs. So Iris was created to try and solve these issues, and also address many other longstanding issues with shader packs.

Iris was first and foremost developed to meet the needs of a performance-oriented shaders mod with good compatibility and potential for tinkering. Iris when paired with Sodium delivers great performance, finally making it fully possible to actually play with shaders instead of just periodically switching them on to take pretty screenshots, then switching them off once tired of frame drops.

Canvas is another shaders mod that has already gained some traction. Its big downside for me, however, is the fact that it doesn't support the existing popular OptiFine shader packs that I want to use. This is because it uses a new format for shader packs that isn't compatible with the existing format, in order to achieve many of its goals for better mod integration with shaders. And while Canvas now has a few nice shaders like Lumi Lights, I still want to have the option of using existing shader packs that were designed for OptiFine. Shader packs just aren't interchangeable, just like how you cannot hand a copy of *The Last Supper* to someone who wants a copy of the *Mona Lisa*. They're both great pieces of art, but you absolutely cannot just swap one out for the other. That being said, if you're a fan of the shader packs available for Canvas, then great! Canvas and Iris are both perfectly fine ways to enjoy shaders with Minecraft.

## Goals

These are the goals of Iris. Iris hasn't fully achieved all these goals, however we are getting close.

* **Performance.** Iris should fully utilize your graphics card when paired with optimization mods like Sodium.
* **Correctness.** Iris should try to be as issueless as possible in its implementation.
* **Mod compatibility.** Iris should make a best effort to be compatible with modded environments.
* **Backwards compatibility.** All existing ShadersMod / OptiFine shader packs should just work on Iris, without any modifications required.
* **Features for shader pack developers.** Once Iris has full support for existing features of the shader pipeline and is reasonably bug free, I wish to expand the horizons of what's possible to do with Minecraft shader packs through the addition of new features to the shader pipeline. Unlimited color buffers, direct voxel data access, and fancy debug HUDs are some examples of features that I'd like to add in the future.
* **A well-organized codebase.** I'd like for working with Iris code to be a pleasant experience overall.


## What's the current state of development?

Iris has public releases for the latest version of Minecraft that work with the official releases of Sodium. Iris is generally usable on most shader packs, and most shader packs are being designed with Iris support in mind.

However, Iris is still not complete software. Performance can be improved, and more features are being added for shader developers. There are also some minor missing features from OptiFine that make the implementation incomplete.

## How can I help?

* The Iris Discord server is looking for people willing to provide support and moderate the server! Go to #applications on our server if you'd like to apply.
* Code review on open PRs is appreciated! This helps get important issues with PRs resolved before I give them a look.
* Code contributions through PRs are also welcome! If you're working on a large / significant feature it's usually a good idea to talk about your plans beforehand, to make sure that work isn't wasted.

## Credits

* **TheOnlyThing and Vaerian**, for creating the excellent logo
* **Mumfrey**, for creating the Mixin bytecode patching system used by Iris and Sodium internally
* **The Fabric and Quilt projects**, for enabling the existence of mods like Iris that make many patches to the game
* **JellySquid**, for creating Sodium, the best rendering optimization mod for Minecraft that currently exists, and for making it open-source
* **All past, present, and future contributors to Iris**, for helping the project move along
* **Dr. Rubisco**, for maintaining the website
* **The Iris support and moderation team**, for handling user support requests and allowing me to focus on developing Iris
* **daxnitro, karyonix, and sp614x**, for creating and maintaining the current shaders mods

## License & Upstream Attribution

Utylith Mods is a fork of [Iris Shaders](https://github.com/IrisShaders/iris). All original Iris code, copyright notices, license texts, and attributions are preserved in accordance with the [GNU LGPLv3 license](https://github.com/IrisShaders/Iris/blob/master/LICENSE). Utylith Mods does not claim upstream Iris code as its own original work.

glsl-transformer is licensed under the GNU Affero General Public License version 3. This may affect your ability to distribute Utylith Mods.

Though it's not legally required, we'd appreciate it if you could ask before hosting your own public downloads for compiled versions of Utylith Mods. Though if you want to add the mod to a site like MCBBS, that's fine, no need to ask.

### Upstream credits

* **coderbot, IMS212, Justsnoopy30, FoundationGames** — original Iris Shaders authors
* **TheOnlyThing and Vaerian** — for creating the excellent logo
* **Mumfrey** — for creating the Mixin bytecode patching system used by Iris and Sodium internally
* **The Fabric and Quilt projects** — for enabling the existence of mods like Iris that make many patches to the game
* **JellySquid** — for creating Sodium, the best rendering optimization mod for Minecraft that currently exists, and for making it open-source
* **All past, present, and future contributors to Iris** — for helping the project move along
* **Dr. Rubisco** — for maintaining the website
* **The Iris support and moderation team** — for handling user support requests and allowing the developers to focus on developing Iris
* **daxnitro, karyonix, and sp614x** — for creating and maintaining the current shaders mods
