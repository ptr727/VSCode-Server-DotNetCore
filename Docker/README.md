# VSCode Server with .NET Pre-Installed

This is a Docker image of VSCode Server with the .NET LTS and STS SDKs pre-installed.

The image layers the .NET SDKs onto the [LinuxServer.io Code-Server][lsio-code-server-link] image, which packages [Coder Code-Server][code-server-link].

## Docker Tags

- `latest`: Latest `main` branch build (`linux/amd64` and `linux/arm64`).
- `develop`: Latest `develop` branch build (`linux/amd64` only).
- `X.Y.Z`: Specific `SemVer2` release from `main` (`linux/amd64` and `linux/arm64`).
- `X.Y.Z-g<sha>`: Specific `SemVer2` prerelease from `develop` (`linux/amd64` only).

The `latest` image is rebuilt weekly and on demand from `main`. The `develop` image is published on demand.

## Links

- Source, issues, and CI/CD: [GitHub][github-link]
- Usage, installation, configuration, and support: [GitHub README][github-readme-link]
- Base image documentation: [LinuxServer.io Code-Server][lsio-code-server-link]
- Versioned releases: [GitHub Releases][releases-link]
- Container images: [Docker Hub][docker-hub-link]

## License

Licensed under the [MIT License][license-link].

![GitHub License][license-shield]

<!-- Shields -->

[license-shield]: https://img.shields.io/github/license/ptr727/VSCode-Server-DotNetCore

<!-- Distribution -->

[docker-hub-link]: https://hub.docker.com/r/ptr727/vscode-server-dotnetcore
[github-link]: https://github.com/ptr727/VSCode-Server-DotNetCore
[github-readme-link]: https://github.com/ptr727/VSCode-Server-DotNetCore#readme
[license-link]: https://github.com/ptr727/VSCode-Server-DotNetCore/blob/main/LICENSE
[releases-link]: https://github.com/ptr727/VSCode-Server-DotNetCore/releases

<!-- External -->

[code-server-link]: https://github.com/coder/code-server
[lsio-code-server-link]: https://github.com/linuxserver/docker-code-server
