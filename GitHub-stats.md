Create an analysis like this

## [Grainyhead stats](https://github.com/gouttegd/grainyhead) from 2022-12-31 to 2022-01-01

| Event                | Total | Internal | External | Ext. (%) |
| -------------------- | ----- | -------- | -------- | -------- |
| Issues opened        |  2376 |     2083 |      293 |    12.33 |
| Issues closed        |   659 |      655 |        4 |     0.61 |
| Pull requests opened |    29 |       27 |        2 |     6.90 |
| Pull requests closed |    26 |       26 |        0 |     0.00 |
| Pull requests merged |    22 |       22 |        0 |     0.00 |
| Comments             |  1375 |     1094 |      281 |    20.44 |
| Commits              |   274 |      272 |        2 |     0.73 |
| Contributors         |    84 |        8 |       76 |    90.48 |
| Releases             |     5 |          |          |          |


Example
```
pip install --upgrade pip
python -m pip install -U --force-reinstall grainyhead
grainyhead -s mondo metrics --from=2022-01-01 --to=2022-12-31 --team monarch-ontology-team > grainyhead-2022.json
```