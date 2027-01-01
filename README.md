# IP Subnet Calculator

IP Subnet Calculator is a Windows desktop application for exploring classful IPv4 networks, calculating subnet information, and generating an HTML subnet report.

## Features

- Enter IPv4 addresses in four octets.
- Display the address class and network type.
- Convert IP and subnet-mask octets to binary.
- Adjust the subnet prefix with a slider or CIDR dropdown.
- Calculate subnet bits, host bits, subnet count, block size, and usable hosts.
- Generate and preview a detailed subnet table.
- Open the generated HTML report or export it to another location.
- Preserve panel-collapse preferences in Windows Registry under `HKEY_CURRENT_USER\SOFTWARE\Suncoders\IPSubnet`.

## Requirements

- Windows 10 or later
- .NET 10 SDK
- Visual Studio 2026 or a compatible MSBuild environment
- Microsoft Edge WebView2 Runtime
- Windows SDK 10.0.26100 or compatible tooling for MSIX packaging

The application project targets `net10.0-windows7.0` and uses Windows Forms.

## Build and Run

Restore and build the desktop application:

```powershell
dotnet restore IPSubnet.sln --runtime win-x64
dotnet build IPSubnet\IPSubnet.csproj --configuration Debug --runtime win-x64
dotnet run --project IPSubnet\IPSubnet.csproj
```

In Visual Studio:

1. Open `IPSubnet.sln`.
2. Select the `IPSubnet` project and an `x64` or `Any CPU` configuration.
3. Press **F5** to build and run.

## Usage

1. Enter an IPv4 address.
2. Use the subnet-mask controls or CIDR selector to choose a prefix.
3. Review the IP class, public/private/loopback type, binary values, and subnet totals.
4. Select **Show Sub Networks** to calculate the network list.
5. Use **Report** to open the generated HTML file or **Export** to save a copy.

Generated reports are stored temporarily in:

```text
<User Profile>\Downloads\IPSubnet\subnets.html
```

## Repository Layout

| Path | Purpose |
|---|---|
| `IPSubnet/` | Windows Forms application source |
| `IPSubnet/ClassFull.cs` | Main calculator form and subnet calculations |
| `IPSubnet/ReportForm.cs` | Subnet report generation and WebView2 preview |
| `IPSubnet/IpAddressFormat.cs` | IPv4 address and binary representation model |
| `IPSubnet/SubnetMaskFormat.cs` | Subnet-mask, wildcard, block-size, and bit model |
| `IPSubnetPack/` | Windows Application Packaging/MSIX project |
| `.github/workflows/deploy.yml` | Microsoft Store build and publish workflow |
| `msstore.json` | Microsoft Store publication identifiers |

See [Project Documentation](docs/project-documentation.md) for architecture and development details.

## Microsoft Store Packaging

The `IPSubnetPack` project packages `IPSubnet` as an MSIX application. The packaged application is configured as `Sunjit41.IPSubnet` in `IPSubnetPack/Package.appxmanifest`.

The publish workflow:

- runs on `windows-latest`;
- uses .NET SDK 10;
- restores and builds the solution for `win-x64`;
- creates an Store-upload package; and
- publishes with the Microsoft Store CLI.

Publishing requires repository secrets for Azure AD client authentication:

- `AZURE_AD_CLIENT_ID`
- `AZURE_AD_TENANT_ID`
- `AZURE_AD_SECRET`
- `SELLER_ID`

Do not commit authentication secrets or certificates to the repository.

## License

This repository is source-available for personal educational, learning, and evaluation use. Redistribution, publication, sublicensing, sale, rental, and commercial use are restricted. See [LICENSE.md](LICENSE.md) for the complete terms.
