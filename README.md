![CyberRadar - Tutorials repository](banner.png)

# CyberRadar Tutorials

Content repository for **CyberRadar** tutorials module. Both website and mobile app pull directly from this repository so tutorials can be added, and reviewed without a new app release.




## Structure

* `index.json` — JSON array of strings listing all active tutorial directories/slugs hosted in this repository.
* Subdirectories — Each directory represents a single tutorial and contains:
  * `content.md` — Main Markdown content of the tutorial.
  * `data.json` — Metadata file for the tutorial.

### `data.json` Schema

| Field | Type | Description |
| :--- | :--- | :--- |
| `title` | `string` | Display title of the tutorial |
| `slug` | `string` | URL-friendly identifier (should match the directory name and `index.json` entry) |
| `description` | `string` | Short summary shown in the tutorial list |
| `difficulty` | `number` | Difficulty level: `1` = Easy, `2` = Medium, `3` = Hard |




## Contributing a Tutorial

Want to add or update a tutorial? Open a Pull Request!

> [!CAUTION]
> Due to the nature and target audience of this project, **ALL** tutorials must be written in **POLISH**.

### Requirements

* **Format:** Follow the structure used in existing tutorials.
* **Metadata:** Ensure all fields in `data.json` are filled out properly using the schema above.
* **Index:** Register the new tutorial in `index.json` so it appears in the app and website.




## License

Tutorials are distributed under the **CC BY-NC 4.0** license. For more information, check the [LICENSE](LICENSE) file.