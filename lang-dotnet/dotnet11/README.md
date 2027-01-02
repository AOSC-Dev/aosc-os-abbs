Microsoft suggested split .NET SDK into multiple packages with different version:

```
<pkg> (ver): <content>
   <deps>

sdk (sdk): 3,4,18,21
  runtime,aspnetcore-runtime,
  targeting-pack,aspnetcore-targeting-pack,netstandard-targeting-pack,
  apphost-pack,templates
sdk-aot (sdk): 19,20
  sdk
aspnetcore-runtime (aspnet): 6
  runtime
runtime-dep (runtime): null
  <distro specify>
runtime (runtime): 5
  hostfxr,runtime-dep
hostfxr (runtime): 2
  host
host (runtime): 1,8,9,10,16,22,23
apphost-pack (runtime): 13
targeting-pack (runtime): 12
aspnetcore-targeting-pack (aspnet): 11
netstandard-targeting-pack (netstd): 15 no longer provided in sdk >= 10
templates (sdk): 17

{dotnet_root}            (0)
  dotnet                 (1)
  dnx                    (22)
  LICENSE.txt            (8)
  ThirdPartyNotices.txt  (8)
  host/fxr/<fxr>         (2)
  sdk/<sdk>              (3)
  sdk-manifests/<sdk feature band version>       (4)
  library-packs                                  (21)
  metadata/workloads/<sdk feature band version>  (4)
  template-packs                                 (4)
  packs
    Microsoft.AspNetCore.App.Ref/<aspnetcore ref>            (11)
    Microsoft.NETCore.App.Ref/<netcore ref>                  (12)
    Microsoft.NETCore.App.Host.<rid>/<apphost>               (13)
    Microsoft.WindowsDesktop.App.Ref/<desktop ref>           (14)
    NETStandard.Library.Ref/<netstandard>                    (15)
    Microsoft.NETCore.App.Runtime.<rid>/<runtime>            (18)
    Microsoft.AspNetCore.App.Runtime.<rid>/<aspnetcore>      (18)
    runtime.<rid>.Microsoft.DotNet.ILCompiler/<runtime>      (19)
    Microsoft.NETCore.App.Runtime.NativeAOT.<rid>/<runtime>  (20)
  shared/
    Microsoft.NETCore.App/<runtime>            (5)
    Microsoft.AspNetCore.App/<aspnetcore>      (6)
    Microsoft.AspNetCore.All/<aspnetcore>      (6)
    Microsoft.WindowsDesktop.App/<desktop app> (7)
  templates/<templates>                        (17)
/
  etc/dotnet/install_location     (16)
  usr/share/man/man1/dotnet.1.gz  (9)
  usr/bin/
    dotnet               (10)
    dnx                  (23)
```

`dotnet-host` is shared between different SDK version. In AOSC OS, it is intentionally omitted for non LTS version, all
SDK will use latest LTS dotnet host.

To create bootstrap SDK, use following command:

```sh
docker run --platform linux/amd64 --rm -v .:/dotnet -w /dotnet -e ROOTFS_DIR=/crossrootfs/$arch mcr.microsoft.com/dotnet-buildtools/prereqs:azurelinux-3.0-net11.0-cross-$arch ./build.sh --prep  -sb --os linux --rid linux-$arch --arch $arch
```