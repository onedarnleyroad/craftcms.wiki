On March 10, 2022, [DDEV](https://ddev.com/) version [v1.19.0](https://github.com/drud/ddev/releases/tag/v1.19.0) brought [Colima](https://github.com/abiosoft/colima) support. [It's supposed to be a lot faster](https://ddev.com/ddev-local/docker-desktop-and-colima-benchmarking-on-macos/).

This is an abbreviated guide of the steps involved in running Colima alongside Docker Desktop for Mac. Since Colima relies on the CLI for usage, as does DDEV of course, running this setup requires the rinse-and-repeat of a few recipes of commands.

## Starting Colima for the first time

When starting Colima for the first time, you'll want to specify the default settings for when Colima starts. Feel free to tweak these to your liking; this configuration allocates storage & memory amounts far greater than [DDEV's recommendations](https://ddev.readthedocs.io/en/latest/users/install/docker-installation/#colima):

```
colima start --cpu 4 --memory 8 --disk 320 --dns=1.1.1.1
```

[NOTE: disk size cannot be changed after the VM is created](https://github.com/abiosoft/colima#customizing-the-vm). If you need to change Colima's size, you must first delete it:

```
colina delete
```

## Running Colima on a DDEV project for the first time

It is recommended to use Mutagen when running Colima; to run Mutagen with a Craft website, [you can configure the `upload_dir`](https://ddev.readthedocs.io/en/latest/users/install/performance/#mutagen-and-user-generated-uploads) setting to point to _up to one_ of Craft's locally-stored volumes. As of the time of this writing (December 2022), it is not possible to set `upload_dir` to multiple paths. [See Github issue](https://github.com/drud/ddev/issues/4190#issuecomment-1347633438).

Edit `.ddev/config.yaml` and change `upload_dir` to point to any local Craft volume filesystems for the project, e.g.:

```
upload_dir: web/volumes
```

\* See also: https://github.com/drud/ddev/issues/4190#issuecomment-1347633438

## Switching from Docker Desktop for Mac to Colima

Begin by getting a snapshot of the database:

```
ddev snapshot
```

Power off DDEV before changing contexts:

```
ddev poweroff
```

Start Colima, which by default changes docker's context automatically to itself:

```
colima start
```

And finally restore the database:

```
ddev snapshot restore --latest
```

## Switching from Colima to Docker Desktop for Mac

Begin by getting a snapshot of the database:

```
ddev snapshot
```

Power off DDEV before changing contexts:

```
ddev poweroff
```

Shut down Colima, which by default changes cocker's context automatically back to `default` (aka Docker):

```
colima stop
```

## Miscellaneous Commands

Determining which context docker is running:

```
docker context show
```

Switching to Docker Desktop for Mac:

```
docker context use default
```

Switch to Colima:

```
docker context use colima
```

Globally disabling mutagen:

```
ddev mutagen reset && ddev config global --mutagen-enabled=false
```

Globally enabling mutagen:

```
ddev config global --mutagen-enabled
```


## Required Reading

* [DDEV Docker Installation instructions for MacOS](https://ddev.readthedocs.io/en/stable/users/install/docker-installation/#macos)
* [Replacing Docker Desktop for Mac with Colima for use with DDEV - first impressions](https://www.drupaleasy.com/blogs/ultimike/2022/05/replacing-docker-desktop-mac-colima-use-ddev-first-impressions)

## Additional Resources

* [More about Mutagen](https://ddev.readthedocs.io/en/latest/users/install/performance/#filesystem-performance)
* [What to Do When Docker on the Mac Runs Out of Space](https://rmoff.net/2019/01/09/what-to-do-when-docker-on-the-mac-runs-out-of-space/)
