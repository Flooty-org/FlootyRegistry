# FlootyRegistry

Local Julia package registry for the Flooty packages. Created with
[LocalRegistry.jl](https://github.com/GunnarFarneback/LocalRegistry.jl).

## Status

This registry is hosted at:

```
https://github.com/Flooty-org/FlootyRegistry.git
```

Package entries point at:

```
https://github.com/Flooty-org/<Package>.git
```

## Use on this machine

The registry is installed in `~/.julia/registries/FlootyRegistry`. Check with:

```julia
using Pkg
Pkg.Registry.status()
```

Register an updated package version:

```julia
using LocalRegistry
LocalRegistry.register("$HOME/.julia/dev/FlootyStreams";
                       registry = "FlootyRegistry", push = true,
                       gitconfig = Dict("user.name" => "Flooty",
                                        "user.email" => "flooty@example.com"))
```

`Project.toml` must have a new `version` and the package repo must be clean.

## Use on another device (local checkout)

Add the registry on another device:

```julia
using Pkg
Pkg.Registry.add(Pkg.RegistrySpec(url="https://github.com/Flooty-org/FlootyRegistry.git"))
```

## Registered packages

26 packages, all version `0.1.0`:

Flooty, FlootyAbstract, FlootyAgents, FlootyBase, FlootyCompute,
FlootyContextManager, FlootyCore, FlootyDaemon, FlootyEditor, FlootyFileSystem,
FlootyFileTree, FlootyHub, FlootyLayout, FlootyLlamaCpp, FlootyMCP, FlootyPDF,
FlootyPTYLayer, FlootyPermissions, FlootyPersistence, FlootyREPLBridge,
FlootySessions, FlootyStreams, FlootyTypst, FlootyWebViews, FlootyWebSockets,
FlootyWorkspaces.

`FlootyHubCopy` is intentionally excluded — it has the same UUID as FlootyHub.
