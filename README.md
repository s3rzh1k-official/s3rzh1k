# SEOGA

Static project page and Cydia repository for legacy iOS devices.

## GitHub Pages

1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch `main` and folder `/ (root)`.
4. Save and wait for the deployment.

Website: https://s3rzh1k-official.github.io/s3rzh1k/

Cydia repository URL:
`https://s3rzh1k-official.github.io/s3rzh1k/repo/Cydia/`

## CoolBooter 1.6

CoolBooter is maintained in its own official repository: https://coolbooter.com/

To install it, add `https://coolbooter.com/` as a source in Cydia and install CoolBooter from there. The project supports selected 32-bit devices, including iPad 3, on compatible jailbroken iOS versions.

The CoolBooter package is not mirrored in this repository. Use the official source so Cydia can retrieve the authentic package and its dependencies.

**Important:** CoolBooter changes device storage layout. Back up important data before installing; a failed installation can require restoring the device.

## Packages

Place only packages that may legally be redistributed in `repo/Cydia/` and regenerate the APT `Packages` index before publishing. The current index is intentionally empty.

## Adding Cydia packages

Upload each redistributable `.deb` file directly into `repo/Cydia/` (not into a subfolder) and commit it to the `main` branch. The GitHub Actions workflow automatically regenerates both `Packages` and `Packages.gz`, commits the updated indexes, and requests a GitHub Pages rebuild.

You can also run **Actions → Update Cydia package index → Run workflow** to rebuild the indexes manually.

After the workflow succeeds and Pages finishes publishing, refresh the source in Cydia/Sileo. Only upload packages you are allowed to redistribute. Do not upload private builds containing secrets or personal data.
