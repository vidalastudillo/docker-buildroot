# docker-buildroot

Shared Docker infrastructure for running [Buildroot][buildroot] builds in an
isolated, reproducible environment — independent of the host OS (macOS or
Linux).

It is designed to support multiple independent
[BR2_EXTERNAL][br2_external] trees simultaneously, each with its own
defconfigs, outputs, and run scripts, while sharing a common Buildroot source,
download cache, and CCache.


## Architecture

```
docker-buildroot/              ← this repo (shared infrastructure)
  Dockerfile                   ← Ubuntu 24.04 build environment
  BUILDROOT_VERSION            ← Buildroot fork and branch (source of truth)
  buildroot/                   ← Buildroot source (cloned via bootstrap.sh, bind-mounted)
  scripts/
    bootstrap.sh               ← clones/updates buildroot/ from BUILDROOT_VERSION
    colima.sh                  ← manages Colima VM on external SSD (macOS)
    run_template.sh            ← template for new BR2_EXTERNAL run scripts
  externals/
    my_project/                ← a BR2_EXTERNAL repo (cloned here)
      run_my_target.sh         ← calls docker from the root of this repo
    another_project/           ← another BR2_EXTERNAL repo
  images/  graphs/           ← build outputs, organized by project/target
```

The Docker named volume `buildroot_workspace` lives inside the Colima VM disk,
which resides on the external SSD via `COLIMA_HOME`. Container I/O to
`/workspace` (CCache, downloads, build intermediates) goes directly to the VM
disk without passing through VirtioFS, keeping heavy build I/O off the
internal SSD and off the host filesystem.


## Quick Setup

> [!IMPORTANT]
> **Read-Only Buildroot**
> The `buildroot/` directory is mounted as **Read-Only** (`:ro`) inside the container. All builds MUST use `O=` and `BR2_DL_DIR` to point to the `/workspace/` volume. If you see a `Read-only file system` error, you are missing these parameters.

### 1. Clone this repo and dependencies

```shell
git clone https://github.com/vidalastudillo/docker-buildroot
cd docker-buildroot
./scripts/bootstrap.sh
git clone https://github.com/<user>/<my_project> ./externals/my_project
echo "/externals/my_project/" >> .git/info/exclude
```

The last line keeps git from offering the external repository for commit. It goes in `.git/info/exclude`, which stays on this machine, and not in `.gitignore`, so a search from this root still reads the external.

See [Buildroot source](#buildroot-source-buildroot_version) for details and the manual alternative.

### 2. Start the infrastructure (macOS)

```shell
./scripts/colima.sh setup
```

Starts the Colima VM on the external SSD and creates the `buildroot_workspace`
named volume inside the VM disk. Run once per machine. See [macOS notes](#macos-notes).

> **Linux users:** ensure Docker is running, then skip to step 3.

### 3. Build the Docker image

```shell
docker buildx build -t va_buildroot .
```

The image name defaults to `va_buildroot` across all run scripts. To use a
different name, set the environment variable before running any script:

```shell
export BUILDROOT_IMAGE=my_custom_image
docker buildx build -t "$BUILDROOT_IMAGE" .
```

The `buildroot_workspace` named volume is shared across all externals and holds:

| Path inside volume | Contents |
|--------------------|----------|
| `/workspace/dl` | Downloaded source archives (shared) |
| `/workspace/ccache` | Compiler cache (shared) |
| `/workspace/outputs/<project>/<target>` | Per-target build tree |


## Usage

Each BR2_EXTERNAL provides its own run script(s). They must be called from
the root of this repo:

```shell
./externals/my_project/run_my_target.sh make my_defconfig
./externals/my_project/run_my_target.sh make menuconfig
./externals/my_project/run_my_target.sh make all
```

Build outputs (`images/`, `graphs/`) are bind-mounted to the host under the
corresponding subdirectory.

The unpacked root filesystem (`target/`) is not bind-mounted. It stays in the
`buildroot_workspace` volume, at `/workspace/outputs/<OUTPUT_NAME>/target`
inside the container. Buildroot builds the image from `target/`, so a wrong
permission there reaches the device. In a folder shared from macOS through
VirtioFS, a file's permissions can change without an error: GNU `sed -i`, which
Buildroot runs on files in `target/` (its `$(SED)` is `sed -i -e`), leaves the
file it edits at mode 0600, and a script or program loses its execute bit. On
the VM disk the permissions are kept. To look into `target/`, open a shell in
the container, as below.

For an interactive shell inside the container:

```shell
./externals/my_project/run_my_target.sh
```


## Creating a new BR2_EXTERNAL run script

Copy the provided template and fill in the configuration section:

```shell
cp scripts/run_template.sh externals/my_project/run_my_target.sh
chmod +x externals/my_project/run_my_target.sh
```

Edit the variables at the top of the script:

| Variable | Description |
|----------|-------------|
| `OUTPUT_NAME` | Subdirectory for outputs, e.g. `pi_swupdate/cm4` |
| `MY_EXTERNAL` | Path to the external tree inside the container |
| `CCACHE_LIMIT` | Maximum CCache size |

The `BUILDROOT_IMAGE` variable is read from the environment, defaulting to
`va_buildroot`.


## Buildroot source (`BUILDROOT_VERSION`)

The Buildroot fork and branch used by this project are defined in `BUILDROOT_VERSION`.

`scripts/bootstrap.sh` reads this file and clones or updates `buildroot/` to
the tip of the configured branch. Using the script is recommended: any
BR2_EXTERNAL or CI pipeline that calls it stays automatically in sync when
`BUILDROOT_VERSION` changes — no manual updates needed across repositories.

The script is optional. To clone manually using the values in `BUILDROOT_VERSION`:

```shell
source BUILDROOT_VERSION && git clone --branch "$BUILDROOT_BRANCH" "$BUILDROOT_REPO" ./buildroot
```

To use a different Buildroot fork or branch, edit `BUILDROOT_VERSION` before
running the script.


## Build secrets

The files a BR2_EXTERNAL tree needs at build time and that no repository may hold (tokens, keys, certificates) live in the private store, outside this repository, whose location each machine names with `VA_PRIVATE_STORE`. The build reads two of its folders: `in/build/`, the build's secrets, and `in/registry/boxes/`, the registry the Creator images carry. `scripts/colima.sh` mounts both read-only into the VM. The run scripts of the `in` tree mount `in/build/` into the container at `/run/secrets/in`, and the Creator's scripts also mount `in/registry/boxes/` at `/run/secrets/in_registry`. What each folder of the store holds is `dev/setup.md` §The private store of the IN repository.


## macOS notes

On macOS with Colima, use the provided `scripts/colima.sh` to host
the Docker VM on an external SSD. This prevents internal SSD wear from the
heavy I/O generated by Buildroot builds.

Docker Desktop does not preserve its VM image path when configured to use an
external volume, so its data always lands on the internal SSD regardless of
configuration. Colima solves this via `COLIMA_HOME`: pointing it to the SSD
causes the Lima VM disk (and everything inside it, including Docker named
volumes) to live on the SSD.

```shell
./scripts/colima.sh setup   # once — creates the VM and workspace volume on the SSD
./scripts/colima.sh up      # daily startup
./scripts/colima.sh stop    # safe shutdown before disconnecting the SSD
./scripts/colima.sh status  # VM status and workspace volume info
```

`colima.sh` sets `COLIMA_HOME` automatically — no manual profile export
required. The `buildroot_workspace` named volume is created by `setup` inside
the VM disk and survives `colima stop/start` and Colima updates. Running
`colima delete` destroys the VM disk and its volumes; re-run `setup` to
restore the infrastructure. The workspace contents (downloads, CCache) are
fully reproducible by rebuilding.

The VM disk (`COLIMA_DISK`) holds Docker images, layers, and named volumes;
build data lives on the SSD through this disk, not through VirtioFS.
`COLIMA_DISK` is the effective size budget shared between Docker images and
the `buildroot_workspace` volume.

The SSD name defaults to `ContainerImage`. Override via environment variable
for persistent configuration (e.g., add to `~/.zprofile`):

```shell
export COLIMA_SSD_NAME="ContainerImage"   # default; change if your SSD has a different name
export COLIMA_CPUS=4                      # default: 4
export COLIMA_MEMORY=10                   # default: 10 (GiB)
export COLIMA_DISK=100                    # default: 100 (GiB)
```


## License

Mozilla Public License 2.0.

Based on original work &copy; 2017 Auke Willem Oosterhoff /
[Advanced Climate Systems][acs].  
&copy; 2022-2026 [VIDAL & ASTUDILLO Ltda][va]. All rights reserved.

[va]: https://www.vidalastudillo.com
[acs]: http://advancedclimate.nl
[buildroot]: https://buildroot.org/
[br2_external]: https://buildroot.org/downloads/manual/manual.html#outside-br-custom
