# The Technocracy design-philosophy

We love technological Minecraft mods.
But from all the different mods, we like some aspects more than others.
Of course, we try to build Technocracy only from those aspects, that we like the most.
Hence, this mod is designed in a specific way, we'll discuss here.
While trying to get the best out of all worlds, we also want to be balanced and have all features well integrated into the mod's ecosystem, which poses even more design challenges.
Furthermore, this mod does reinvent the wheel to some degree.
This has a plentitude of reasons and comes with some benefits and some drawbacks. Those will be discussed here as well.

## Why have conduits? Why not just use EnderIO?
Our conduit system is heavily inspired by the conduits of [EnderIO](https://github.com/SleepyTrousers/EnderIO). This may be attributed to the fact, that the EnderIO-conduits, unlike many other tubes, pipes or ducts, have a very nice handling:
Multiple of them can be placed within the same block, they come with a facade system and are overall great pipes.

However, this was not the original reason to implement such a system.
Originally, we made the decision to implement our own pipe-system, because we wanted our mod to be independent.
Having another tech-mod as a hard dependency kind of defeats the purpose of an out-of-the-box-tech-mod like Technocracy.
And not having pipes while also not having another mod as dependency, will leave unexperienced users wondering how to use our machines, if they try the mod stand-alone.
So we needed our own pipes.

So we went on deciding how the pipes are going to work.
With the awful frame-drop problems of [Mekanism](https://github.com/mekanism/Mekanism) pipes in mind, we wanted the pipe system as efficient as possible.
This meant, the pipe tile-entities shouldn't tick on their own, their rendering should not depend on their content and all their calculations should happen only if strictly necessary.
Thus, no fluid-rendering inside pipes, no inventory or storage of energy and fluids within pipes, and therefore only simulated travel time of items should exist.

This called for EnderIO pipes loudly, but since we already decided not to use EnderIO as dependency, we went to implement our own conduit system.

As of the time of writing, the conduit system is not finished and will probably use a [servo-system](https://ftbwiki.org/Servo_(Thermal_Dynamics)) like [Thermal Dynamics](https://github.com/CoFH/ThermalDynamics) without an actual limitation of pipe-throughput.
This was done, because it significantly eases complexity and implementation effort of the system.
Otherwise, Technocracy would need a [non-planar](https://en.wikipedia.org/wiki/Planar_graph) [multiple-source multiple-sink max-flow algorithm](https://en.wikipedia.org/wiki/Maximum_flow_problem#Multi-source_multi-sink_maximum_flow_problem) for pipe routing.
We may switch to such a system in the future, however this poses a massive implementation challenge.

## Well-integrated systems
Personally, I like [NuclearCraft](https://github.com/turbodiesel4598/NuclearCraft/) a lot. To create a lot of its fuels and coolants, however, it requires very long production chains.
In itself this is not a problem, but many of the chemicals are not usable for any other purpose, so it feels very tedious to set up five machines that basically all do the same thing.
For this mod, the idea is, that every ingredient and production step is important for multiple results.
When you build a production line for hydrochloric acid, because you want to refine ores, you should be able to reuse the line later on, when you need the acid to create chips.

## Realism
This leads to another design principle: We try to introduce new chemicals and items only, if we have multiple uses for them.
This will however, make chemical reactions very unrealistic: Whenever we decide, we want a new item within the mod, we look up its industrial manufacturing process.
Then we will simplify it, sometimes beyond recognition, because we try to reuse existing items and fluids.

Originally we had chemicals like "propylene glycol" or "sodium acrylate" within the mod. Since those have very few and specific uses in reality however, a lot of them have vanished or were renamed to be more unspecific.
Propylene glycole was an intermediate product when crafting cryogenic gel and sodium acrylate was simply renamed to be superabsorbent.
This hides a lot of interesting chemistry and industrial feeling, but we hope that it will make the game more fun in the end.

## Multi-Block Structures and Complex Rule-Sets
Whenever possible, we want machines to be scalable multi-block structures with interesting rule sets.
For simple things like grinding stone to dust or something of that scale, this is infeasible and stupid.
For large scale applications like oil refinement or energy storage, this creates interesting systems that incentivize users to fiddle around and optimize their machines.
This means, that we explicitly don't want systems like in [Immersive Engineering](https://github.com/BluSunrize/ImmersiveEngineering) where a very specific pattern of blocks will create a machine.
Instead, we want users to be able to scale up the machine (therefore scaling up its efficiency or speed) or fiddle around with the build rules, to optimize its capabilities.
For example, with accumulators, you have to find a balance between storage capacity and input/output speed, you can't have both.
With boilers, you have to chose between speed and energy efficiency.
This creates design challenges for the player and enables them to optimize for their specific use case.