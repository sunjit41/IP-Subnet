# IP Subnet Project Documentation

## Overview

IP Subnet is a Windows desktop tool built with C#, .NET 10, and Windows Forms. It calculates classful IPv4 subnet information and presents a generated HTML report through Microsoft Edge WebView2.

The solution contains two projects:

- `IPSubnet`: the executable WinForms application.
- `IPSubnetPack`: the Windows Application Packaging project used for MSIX and Microsoft Store distribution.

## Application Architecture

### Entry point

`IPSubnet/Program.cs` initializes Windows Forms and starts `ClassFull`, the main calculator form.

### Address model

`IpAddressFormat` stores the four IP octets and their eight-character binary representations. It also stores the detected address class and default class prefix:

| Class | First octet range | Default prefix |
|---|---:|---:|
| A | 1-126 | /8 |
| Loopback A | 127 | /8 |
| B | 128-191 | /16 |
| C | 192-223 | /24 |

### Subnet-mask model

`SubnetMaskFormat` stores the subnet mask, wildcard mask, binary mask, CIDR bit count, block size, magic number, and interesting byte. Prefix changes determine block size using `32 - CIDR` host bits.

### Main form

`ClassFull`:

- reads and validates IP octet input;
- identifies the address class and common private/loopback/public categories;
- applies the class default mask;
- constrains the CIDR value to the detected class prefix or a longer prefix;
- updates decimal, binary, host-bit, network-bit, subnet, and host totals;
- remembers collapsed panel state in the current Windows user registry;
- opens `ReportForm` for a calculated address.

### Report form

`ReportForm` calculates network, broadcast, first-host, and last-host values for Class A, B, and C addresses. Subnet enumeration runs in a background thread and reports progress to the UI.

The report is written to:

```text
<User Profile>\Downloads\IPSubnet\subnets.html
```

The report can be:

- opened with the system default browser;
- previewed in the embedded WebView2 control; or
- exported through a save dialog.

## Key User Workflows

### IP calculation

1. `ClassFull` receives each octet as the user types.
2. The first octet determines the class and default mask.
3. The subnet track bar and CIDR dropdown set the selected prefix.
4. `SubnetMaskFormat` recalculates its decimal, wildcard, binary, and block-size values.
5. The form displays resulting subnet and host counts.

### Subnet report

1. The user selects **Show Sub Networks**.
2. `ReportForm` calculates the network address with the selected mask.
3. A background worker enumerates subnet ranges according to the address class.
4. HTML is written to the Downloads-based application folder.
5. WebView2 navigates to the local HTML file.

### Panel state

The main form stores three collapse settings in:

```text
HKEY_CURRENT_USER\SOFTWARE\Suncoders\IPSubnet
```

- `Ipmin`
- `Maskmin`
- `Subnetmin`

## Development

### Prerequisites

- Windows
- Visual Studio 2026 or another environment with MSBuild and .NET 10 support
- `.NET 10 SDK`
- WebView2 Runtime

### Restore

```powershell
dotnet restore IPSubnet.sln --runtime win-x64
```

### Debug build

```powershell
dotnet build IPSubnet\IPSubnet.csproj --configuration Debug --runtime win-x64
```

### Run

```powershell
dotnet run --project IPSubnet\IPSubnet.csproj
```

### Release package

The packaging project can build an x64 MSIX bundle:

```powershell
msbuild IPSubnet.sln /p:Configuration=Release /p:Platform=x64 /p:AppxBundle=Always /p:UapAppxPackageBuildMode=StoreUpload /p:AppxPackageSigningEnabled=false /p:RuntimeIdentifier=win-x64
```

The output is intended to be inspected under `IPSubnetPack\AppPackages` and submitted through the Microsoft Store CLI or Partner Center.

## Deployment Workflow

The `.github/workflows/deploy.yml` workflow runs after a push to `main` or through manual dispatch. It:

1. checks out the repository;
2. installs .NET SDK 10 and MSBuild;
3. restores the solution for `win-x64`;
4. installs the Microsoft Store Developer CLI;
5. builds and packages the application; and
6. configures the Microsoft Store Developer CLI with the tenant, seller, client ID, and client secret;
7. locates the generated `.msixupload` or `.msix` package; and
8. invokes `msstore publish`.

The publish step uses:

- `AZURE_AD_CLIENT_ID`
- `AZURE_AD_TENANT_ID`
- `AZURE_AD_SECRET`
- `SELLER_ID`

Store identifiers are present in `msstore.json`. These values identify the Microsoft Store seller and product; they are not authentication secrets.

## Source Layout

```text
IPSubnet/
  Program.cs                 Application entry point
  ClassFull.cs/.Designer.cs  Main calculator form
  ReportForm.cs/.Designer.cs Subnet report form
  IpAddressFormat.cs         IP-address model
  SubnetMaskFormat.cs        Subnet-mask model
  Properties/                Resources and application settings
  Resources/                 Embedded image resources

IPSubnetPack/
  Package.appxmanifest       MSIX identity and capabilities
  IPSubnetPack.wapproj       Packaging project
  Images/                    Store, tile, and splash assets

.github/workflows/
  deploy.yml                 Store build and publish automation
```

## Licensing

The repository is source-available under the custom terms in `LICENSE.md`. Permission is limited to cloning, downloading, and running the project locally for personal educational, learning, and evaluation purposes. Redistribution and commercial use are prohibited.
