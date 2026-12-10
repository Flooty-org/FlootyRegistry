# FlootyRegistry

Local Julia package registry for the Flooty packages. Created with
[LocalRegistry.jl](https://github.com/GunnarFarneback/LocalRegistry.jl).

## Status

This is a **local-only** registry. Its upstream is a bare git repo at:

```
file:///home/arhik/git/FlootyRegistry.git
```

The package entries point at expected organization URLs:

```
https://github.com/Flooty/<Package>.git
```

Those GitHub repositories do not exist yet. Creating the `Flooty` GitHub
organization and repos, then pushing the local package repos, is the next step.

## Use on this machine

The registry is installed in `~/.julia/registries/FlootyRegistry`. Check with:

```julia
using Pkg
Pkg.Registry.status()
```

Register an updated package version:

```julia
using LocalRegistry
LocalRegistry.register("/home/arhik/.julia/dev/FlootyStreams";
                       registry = "FlootyRegistry", push = true,
                       gitconfig = Dict("user.name" => "arhik",
                                        "user.email" => "arhik@local"))
```

`Project.toml` must have a new `version` and the package repo must be clean.

## Use on another device (local checkout)

If you copy the bare repo and package repos to the same paths, add the registry:

```julia
using Pkg
Pkg.Registry.add("file:///home/arhik/git/FlootyRegistry.git")
```

For a different path, change the URL accordingly.

## Move to GitHub

Once the `Flooty` organization and empty repositories exist:

```sh
git -C ~/.julia/registries/FlootyRegistry remote set-url origin \
    https://github.com/Flooty/FlootyRegistry.git
git -C ~/.julia/registries/FlootyRegistry push -u origin master
```

For each package repo:

```sh
git -C ~/.julia/dev/<Package> push -u origin master
```

Then on other devices:

```julia
using Pkg
Pkg.Registry.add("https://github.com/Flooty/FlootyRegistry.git")
```

## Registered packages

17 packages, all version `0.1.0`:

Flooty, FlootyAbstract, FlootyAgents, FlootyBase, FlootyCompute,
FlootyContextManager, FlootyCore, FlootyDaemon, FlootyHub, FlootyLlamaCpp,
FlootyPTYLayer, FlootyPermissions, FlootyREPLBridge, FlootySessions,
FlootyStreams, FlootyWebSockets, FlootyWorkspaces.

`FlootyHubCopy` is intentionally excluded — it has the same UUID as FlootyHub.
