## File & Logic Structure

Our backend project was created in Clean Architecture/N-Layers structure.

`Binder.Core`, `Binder.Application`, `Binder.Infrastructure` are directly Clean layers, `Binder.API` is presenting Clean's Presentation layer.

Additionally, there is abstract folder called `Tests` with `Binder.UnitTests` and `Binder.IntegrationTests` projects for automated tests.

For current dependencies list, please check out solution's NuGet listing.

We are developing endpoints towards REST API pattern.

## Code & values locations

For this project, follow all guidelines from Clean Architecture pattern.

Limit all domain's data (constants and domain info representations) to `Binder.Core` layer.

If there's some user's data (needed during debelopment) use configuration files for them.

If you need to use some sensitive data, use GitHub Secrets service, do NOT add them to repo or code.