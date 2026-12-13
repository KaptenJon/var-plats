# Versionsunderlag

Kontrollerat 2026-11-03 mot faktiska paketindex och release-metadata; SDK och
container-avbilder uppdaterade till stabil .NET 11 2026-11-19; NuGet-paketen
uppdaterade till GA/senaste stabila 2026-12-13. Uppdatera som en
sammanhållen kompatibilitetsändring.

| Komponent | Låst version |
|---|---|
| .NET SDK | 11.0.101 |
| Container-avbilder (bygg / körning) | dotnet/sdk:11.0.101 / dotnet/aspnet:11.0.1, låsta OCI-digests i Dockerfile |
| ASP.NET Core- / EF Core-paket (NuGet) | 11.0.1 |
| Npgsql EF Core + NetTopologySuite | 11.0.0 |
| Aspire hosting (`Aspire.Hosting.*`, utan AppHost SDK) | 17.0.1 |
| Radzen.Blazor | 13.7.0 |
| OpenTelemetry | 1.21.0 (senaste stabila; 1.22 finns bara som RC) |
| SkiaSharp + NativeAssets.Linux.NoDependencies | 4.159.0 (flyttas tillsammans) |
| Magick.NET-Q8-AnyCPU | 15.1.2 |
| Leaflet | 1.9.4 |
| PostgreSQL bas | 19-bookworm, låst OCI-digest i Dockerfile |
| PostGIS vid lokalt verifieringsbygge | 3.7, från PostgreSQL:s Debian-paketförråd |

Npgsql 11.0.0 kräver EF Core `[11.0.0, 12.0.0)`; EF, Identity och Npgsql
uppdateras ändå tillsammans. Radzen har net10-assets som används
av net11; solutionens build/test kontrollerar kompatibilitet. Aspire använder
senaste verifierade stabila paket, inte en antagen ".NET 11 Aspire". AppHost är ett
vanligt `Microsoft.NET.Sdk`-projekt (det föråldrade `Aspire.AppHost.Sdk` används inte)
och lägger till webbprojektet med `AddDotnetProject(namn, sökväg)` från
`Aspire.Hosting.Dotnet`, inte via `ProjectReference`/`AddProject<T>`.

NuGet-versioner finns i `Directory.Packages.props` och hela beroendeträdet i
`packages.lock.json` per projekt. `global.json` tillåter inte tyst SDK-rollforward.
Leaflet är låst i npm-manifest/lockfil och distributionen är incheckad lokalt
inklusive BSD-licensen. Node krävs bara vid uppdatering, inte i runtime.

Containerbaser är digest-låsta. Taggen är läsbar dokumentation, digest är identitet.
PostGIS installeras från PostgreSQL-basens signerade Debian-paketförråd vid bygge,
med paket för samma PostgreSQL-majorversion. PostgreSQL 19:s `PGDATA` ligger som
standard i `/var/lib/postgresql/19/docker`; Compose monterar därför datavolymen
på `/var/lib/postgresql`. En uppgradering från en äldre majorversion (17 eller 18) kräver separat datamigrering
och verifierad backup; se [driftguiden](operations.md#första-lokala-driftprovet).
APT-transitiva paket är **inte byte-reproducerbart låsta**; publicerade release-images
ska därför användas via digest för identisk drift. Uppdatera och bygg om regelbundet
för säkerhetsfixar, med ny version och granskad diff.

## Källor

- [.NET 11 release-metadata](https://builds.dotnet.microsoft.com/dotnet/release-metadata/11.0/releases.json)
- [Npgsql EF 11.0.0 nuspec](https://api.nuget.org/v3-flatcontainer/npgsql.entityframeworkcore.postgresql/11.0.0/npgsql.entityframeworkcore.postgresql.nuspec)
- [NuGet](https://www.nuget.org/) – paketindex och nuspec för respektive paket ovan
- [Aspire](https://aspire.dev/) och [Radzen](https://blazor.radzen.com/)
- [.NET på ARM-enheter](https://learn.microsoft.com/dotnet/iot/deployment)
- [.NET 11 hårdvarukrav](https://learn.microsoft.com/dotnet/core/compatibility/jit/11/minimum-hardware-requirements)
- [OSM tile-policy](https://operations.osmfoundation.org/policies/tiles/)
- [Leaflet 1.9.4](https://www.npmjs.com/package/leaflet/v/1.9.4)

Microsofts metadata listar Linux ARM64 för SDK/runtime. Det bevisar inte att en
okänd Pi-modell, 32-bitars OS eller alla containerberoenden fungerar.
Linux ARM64:s JIT/AOT-minimum är fortsatt **armv8.0-a**, medan ReadyToRun-målet
har utökats med LSE. Äldre Linux-CPU:er utan LSE kan därför behöva mer JIT-arbete,
inte automatiskt vara inkompatibla. Windows ARM64:s skärpta krav ska inte
förväxlas med Linux. Se driftkraven; gör ett riktigt Pi-prov före produktion.
