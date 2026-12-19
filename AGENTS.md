# Working on WoofWare.Incremental

The library and tests live in `WoofWare.Incremental` and `WoofWare.Incremental.Test`. Use `WoofWare.Incremental.MemoryProfile` to investigate allocation changes.

Run these checks from the repository root.

```sh
nix develop -c dotnet build
nix develop -c dotnet test
```
