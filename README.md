[![Board Status](https://dev.azure.com/abhjtaz/af82e7f6-1260-4e2e-8640-e60d6cba6cf5/ec3fd391-4c01-4688-a980-5cfb0d896f91/_apis/work/boardbadge/656748fa-5ba2-4d73-bd75-34be75c51d14)](https://dev.azure.com/abhjtaz/af82e7f6-1260-4e2e-8640-e60d6cba6cf5/_boards/board/t/ec3fd391-4c01-4688-a980-5cfb0d896f91/Microsoft.RequirementCategory)
# Scanner Demo

Scanner Demo is a small ASP.NET Core Razor Pages application that introduces three common application security testing approaches: SAST, SCA, and DAST. It provides overview pages with typical findings and examples of tools in each category.

> This project is an informational demo. The listed tools are examples only; the application does not run scans or integrate with those tools.

## Features

- Home page with links to each scanning category.
- **SAST (Static Application Security Testing):** analyzes source code, bytecode, or binaries before deployment. Examples include SonarQube, GitHub CodeQL, Semgrep, and Checkmarx.
- **SCA (Software Composition Analysis):** examines third-party dependencies for known vulnerabilities, license risks, and outdated packages. Examples include Trivy, Snyk, OWASP Dependency-Check, and Dependabot.
- **DAST (Dynamic Application Security Testing):** tests a running application from the outside. Examples include OWASP ZAP, Burp Suite, Nuclei, and Acunetix.
- Responsive page layout using Bootstrap.

## Requirements

- .NET 9 SDK

## Run locally

From the repository root, restore dependencies and start the application:

```powershell
dotnet restore
dotnet run
```

Open the local URL printed by `dotnet run` in your browser. To build without starting the app:

```powershell
dotnet build
```

## Project structure

```text
Pages/
  Index.cshtml          Home page
  Sast.cshtml           SAST overview and sample tools
  Sca.cshtml            SCA overview and sample tools
  Dast.cshtml           DAST overview and sample tools
  Shared/_Layout.cshtml Shared navigation and page layout
wwwroot/                Static assets, stylesheets, and JavaScript
Program.cs              ASP.NET Core application setup
scanner-demo.csproj     Project configuration and target framework
```
