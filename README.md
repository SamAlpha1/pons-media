# Pons Media

A repository for the image assets used by the Pons project.

## Repository layout

The current archive stores PNG files under `pons-media/` using a two-level identifier layout:

```text
pons-media/
  <asset-id>/
    <asset-digest>.png
```

The directory and file names are opaque identifiers. Do not rename or move assets unless every consumer reference has been updated.

## Inventory

The repository currently contains 131 PNG assets. This README intentionally does not embed the images or infer their meaning from opaque filenames.

## Working with assets

- Preserve the existing directory and filename structure.
- Keep original image bytes unchanged when performing an archival copy.
- Before deleting or replacing an asset, search the Pons project for references to its full path.
- Add a short-lived manifest or descriptive metadata alongside a future asset-ingestion change if human-readable discovery is needed.

## Automated integrity checks

GitHub Actions checks that every `.png` path is a regular file with a PNG signature and non-empty payload on pushes and pull requests. This is an inventory-level check, not a full image decoder or proof of authenticity, ownership, or licensing. Legacy asset bytes are preserved unchanged.

## Integrity and privacy

- Treat asset paths as identifiers, not as proof of authenticity or ownership.
- Do not commit credentials, private user data, or images without appropriate rights to store and distribute them.
- If an asset must be replaced, verify the new file and all references before committing.

## License

No license for the image assets is declared by this README. Do not assume the assets are available for unrestricted reuse; confirm the applicable rights before redistribution.
