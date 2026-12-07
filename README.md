# Tiny Tapeout Index

This repo contains the index of all the Tiny Tapeouts shuttles since TT02. The main index file is [index/index.json](index/index.json). There is also a per-shuttle index file that contains the list of all the projects that have been taped out on that shuttle:

| Shuttle              | Index File                                 |
| -------------------- | ------------------------------------------ |
| Tiny Tapeout 2       | [index/tt02.json](index/tt02.json)         |
| Tiny Tapeout 3       | [index/tt03.json](index/tt03.json)         |
| Tiny Tapeout 3.5     | [index/tt03p5.json](index/tt03p5.json)     |
| Tiny Tapeout 4       | [index/tt04.json](index/tt04.json)         |
| Tiny Tapeout 5       | [index/tt05.json](index/tt05.json)         |
| Tiny Tapeout 6       | [index/tt06.json](index/tt06.json)         |
| Tiny Tapeout 7       | [index/tt07.json](index/tt07.json)         |
| Tiny Tapeout IHP 0.1 | [index/ttihp0p1.json](index/ttihp0p1.json) |
| Tiny Tapeout 8       | [index/tt08.json](index/tt08.json)         |
| Tiny Tapeout IHP 0.2 | [index/ttihp0p2.json](index/ttihp0p2.json) |
| Tiny Tapeout 9       | [index/tt09.json](index/tt09.json)         |
| Tiny Tapeout IHP 25a | [index/ttihp25a.json](index/ttihp25a.json) |
| Tiny Tapeout IHP 0.3 | [index/ttihp0p3.json](index/ttihp0p3.json) |
| Tiny Tapeout CAD 25a | [index/ttcad25a.json](index/ttcad25a.json) |
| Tiny Tapeout IHP 25b | [index/ttihp25b.json](index/ttihp25b.json) |
| Tiny Tapeout SKY 25a | [index/ttsky25a.json](index/ttsky25a.json) |
| Tiny Tapeout GF 0.1  | [index/ttgf0p1.json](index/ttgf0p1.json)   |
| Tiny Tapeout SKY 25b | [index/ttsky25b.json](index/ttsky25b.json) |
| Tiny Tapeout GF 0.2  | [index/ttgf0p2.json](index/ttgf0p2.json)   |
| Tiny Tapeout IHP 26a | [index/ttihp26a.json](index/ttihp26a.json) |
| Tiny Tapeout IHP 0.4 | [index/ttihp0p4.json](index/ttihp0p4.json) |
| Tiny Tapeout SKY 26a | [index/ttsky26a.json](index/ttsky26a.json) |
| Tiny Tapeout SKY 26b | [index/ttsky26b.json](index/ttsky26b.json) |
| Tiny Tapeout GF 26a  | [index/ttgf26a.json](index/ttgf26a.json)   |
| Tiny Tapeout GF 26b  | [index/ttgf26b.json](index/ttgf26b.json)   |
| Tiny Tapeout GF 0.3  | [index/ttgf0p3.json](index/ttgf0p3.json)   |
| Tiny Tapeout SKY 26c | [index/ttsky26c.json](index/ttsky26c.json) |
| Tiny Tapeout IHP 26b | [indßex/ttihp26b.json](index/ttihp26b.json) |
| Tiny Tapeout SKY 26d | [index/ttsky26d.json](index/ttsky26d.json) |
| Tiny Tapeout SKY 26e | [index/ttsky26e.json](index/ttsky26e.json) |
| Tiny Tapeout BOAT 26 | [index/ttboat26.json](index/ttboat26.json) |
| Tiny Tapeout GF 26c  | [index/ttgf26c.json](index/ttgf26c.json)   |
| Tiny Tapeout GF 26d  | [index/ttgf26d.json](index/ttgf26d.json)   |
| Tiny Tapeout GF 26e  | [index/ttgf26e.json](index/ttgf26e.json)   |
| Tiny Tapeout GF 26f  | [index/ttgf26f.json](index/ttgf26f.json)   |

You can also find the [JSON schema](schemas/shuttle.schema.json) for the shuttle index files.

## API Server

You can access the index files through the API server available at [https://index.tinytapeout.com](https://index.tinytapeout.com).

To access a specific shuttle, just append the shuttle identifier to the URL, followed by `.json`. For example, to access the index file for Tiny Tapeout 4, you can use the following URL: [https://index.tinytapeout.com/tt04.json](https://index.tinytapeout.com/tt04.json).

You can also query specific fields in the index files by using the `fields` query parameter. For example, to get just the repo and address fields for all the projects on Tiny Tapeout 4, you can use the following URL: [https://index.tinytapeout.com/tt04.json?fields=repo,address](https://index.tinytapeout.com/tt04.json?fields=repo,address). The fields should be comma-separated. The "macro" fields is always included in the response.

To get information about a specific project, use one of the following URL patterns:

- `/[shuttle]/[project].json` - Get information about a specific project on a shuttle. For instance: [https://index.tinytapeout.com/tt04/tt_um_chip_rom.json](https://index.tinytapeout.com/tt04/tt_um_chip_rom.json).
- `/[shuttle]/[project]/docs/info.md` - Get the project's documentation in Markdown format. For instance: [https://index.tinytapeout.com/tt04/tt_um_chip_rom/docs/info.md](https://index.tinytapeout.com/tt04/tt_um_chip_rom/docs/info.md).

## Analog Pinouts

Projects list their analog pins in `analog_pins` as internal analog indexes. [index/analog_pinouts.json](index/analog_pinouts.json) maps these indexes to the pin labels on each board (on tt-demo-pcb v3, the ANALOG header letters A-X). Each shuttle in `index/index.json` names its board in the `board` field, which `update_shuttle.py` sets from the PDK.

The API server adds:

- `analog_pinout` to `/[shuttle].json`: the shuttle's board and its `pin_labels`.
- `analog_pin_labels` to `/[shuttle]/[project].json`: the label of each pin in `analog_pins`.

## Updating the Shuttle Index

To add or update a shuttle entry in `index/index.json` from a GitHub Actions run:

```bash
cd scripts
pip install -r requirements.txt
python update_shuttle.py <run_url>
```

Where `<run_url>` is the GitHub Actions run URL (e.g. `https://github.com/TinyTapeout/tinytapeout-ihp-26a/actions/runs/23748510488`).

## Regenerating Project Index Files

To regenerate the per-shuttle project index files, run:

```bash
cd scripts
pip install -r requirements.txt
python update_projects.py <shuttle>
```

Where `<shuttle>` is the identifier of the shuttle (e.g. tt04).

# License

The shuttle index files are licensed under the [CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/) license.
