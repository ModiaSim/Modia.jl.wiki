Making a Julia package release with registration in the general Julia registry

1. Set in the Project.toml file:
   ```
   [compat] 
   julia = "1.1"
   ```
   and remove REQUIRE file 
  (the new registration process only works for Julia 1.1 and the REQUIRE file is no longer used).

2. Install [TagBot](https://github.com/JuliaRegistries/TagBot), in order that a new release is
   generated automatically on github for the particular package version, once it is registered with item 3.

3. Follow the instructions at [Registrator.jl](https://github.com/JuliaRegistries/Registrator.jl).
   Probably simplest to use the [web interface](https://pkg.julialang.org/registrator/).

