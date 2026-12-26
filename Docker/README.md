# VSCode-Server-DotNetCore

This is a Docker image of VSCode Server with the .NET LTS and STS SDKs pre-installed.

See the [GitHub README][readme-link] for installation, usage, and support, and the [LinuxServer.io Code-Server][lsio-code-server-link] documentation for container configuration.

## Image Tags

- `latest`: the current release, built from `main`, for `linux/amd64` and `linux/arm64`.
- `X.Y.Z`: a specific release, built from `main`, for `linux/amd64` and `linux/arm64`.
- `develop`: the current pre-release, built from `develop`, for `linux/amd64` and `linux/arm64`.
- `X.Y.Z-g<sha>`: a specific pre-release, built from `develop`, for `linux/amd64` and `linux/arm64`.

A tag published in 2026 or earlier may be `linux/amd64` alone.

The `latest` image is rebuilt weekly. See [GitHub Releases][releases-link] for the versions.

## License

Licensed under the [MIT License][license-link].

<!-- Repo -->

[license-link]: https://github.com/ptr727/VSCode-Server-DotNetCore/blob/main/LICENSE
[readme-link]: https://github.com/ptr727/VSCode-Server-DotNetCore#readme
[releases-link]: https://github.com/ptr727/VSCode-Server-DotNetCore/releases

<!-- External -->

[lsio-code-server-link]: https://github.com/linuxserver/docker-code-server
