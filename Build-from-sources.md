<!-- frontmatter client=Desktop -->
<!-- META products: [CE] -->
<!-- START doctoc -->
#### Table of contents
- [Prerequisites](#prerequisites)
- [Build steps](#build-steps)
- [Dependencies](#dependencies)
<!-- END doctoc -->


## Prerequisites

Before proceeding with building DBeaver, ensure that your system meets the following prerequisites:

* **Java 25**: DBeaver currently uses [OpenJDK 25](https://adoptium.net/) as the default Java Development Kit.
   Make sure you have JDK 25 or a newer version installed.

> **Important**: OpenJDK is an open-source version of Java. This means you do not need to purchase a separate Java
license to use DBeaver.

* **Git**: Needed for cloning the DBeaver repository. If you do not have Git installed, visit
   the [official Git website](https://git-scm.com/) for download and installation instructions.
* **Internet Access**: Required for downloading dependencies and other necessary components during the build process.

## Build steps

1. Clone DBeaver and its build dependencies into the same folder:
   ```sh
   git clone https://github.com/dbeaver/dbeaver.git
   git clone https://github.com/dbeaver/dbeaver-common.git
   git clone https://github.com/dbeaver/datadam-api.git
   ```
2. To build the project, use the appropriate script for your operating system:

    On Windows, run:
      ```bat
      .\dbeaver\tools\build.cmd
      ```    
    On Linux or macOS, run:
      ```sh
      ./dbeaver/tools/build.sh
      ```

After the build process completes, the binaries can be found in the `product/community/target/products` directory.

The scripts build all six platforms. To build only macOS on Apple Silicon, run this command from the folder containing the repositories:

```sh
./dbeaver-common/mvnw -f dbeaver/product/aggregate clean package -Pproduct-dbeaver-ce,build-macos-aarch64
```

Choose one `build-<os>-<arch>` profile per target: `windows`, `macos`, or `linux`, with `x86_64` or `aarch64`. Separate profiles with commas, or use `all-platforms` for all six. An application build requires both a product and a platform. The Eclipse update site (`product-dbeaver-eclipse-ce`) can be built independently.

## Dependencies

DBeaver has the following external Java dependencies:
- `https://download.eclipse.org/releases/${eclipse-version}` - Eclipse P2 repository
- https://repo.dbeaver.net/p2/ce/ - Additional dependencies from Maven (https://github.com/dbeaver/dbeaver-deps-ce) 
- https://github.com/dbeaver/dbeaver-common - common libraries for all dbeaver products (cloudbeaver, tools, etc)