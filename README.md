# Data for the EJOR paper on integrated scheduling in cloud manufacturing

This repository provides the benchmark instances and computational results for the European Journal of Operational Research paper:

> A two-stage column-generation-based matheuristic for integrated scheduling in a cloud manufacturing environment

The data are shared to support reproducibility and future comparisons. They include all benchmark instances used in the paper and the result files reported in the computational experiments.

## Repository Contents

| Directory | Content |
| --- | --- |
| `instance/` | The 80 benchmark instances used in the computational experiments. |
| `exact/` | Results obtained by the exact optimization model/solver. |
| `tscgm/` | Results obtained by the TSCGM algorithm. |
| `tscgm_vnsls/` | Results obtained by the proposed TSCGM-VNSLS algorithm. |
| `tsgam_ls/` | Results obtained by the TSGAM-LS benchmark algorithm. |
| `ga/` | Results obtained by the GA benchmark algorithm. |
| `kappa_analysis/` | Additional computational results for the sensitivity analysis on the cost coefficient `kappa`. |

Each main result directory contains one Excel workbook for each benchmark instance. The `README.md` file in each subdirectory describes the corresponding file naming rule, workbook structure, and data fields.

## Benchmark Instances

The repository contains 80 instances, divided into three groups:

| Class | Instance IDs | Number of instances |
| --- | ---: | ---: |
| Small | 1-30 | 30 |
| Medium-size | 31-60 | 30 |
| Large | 61-80 | 20 |

Instance files are stored in `instance/` and follow the naming rule:

```text
instance.no=sX,n=N,m=M, v=V.xls
```

where `X` is the instance serial number, `N` is the number of jobs, `M` is the number of machines, and `V` is the number of vehicles.

## Computational Results

Result files follow the naming rule:

```text
instance.no=X,n=N,m=M, v=V.xlsx
```

where `X` corresponds to instance `sX` in the `instance/` directory. The reported objective value is the total cost used in the paper, including job departure times and vehicle return-time cost.

The main result folders contain results for all 80 benchmark instances. The `kappa_analysis/` folder contains additional results used for sensitivity analysis under different values of `kappa`.

## Citation

If you use this dataset, please cite the associated paper:

```text
A two-stage column-generation-based matheuristic for integrated scheduling in a cloud manufacturing environment.
European Journal of Operational Research.
```

Please update the citation with the final bibliographic information, such as authors, year, volume, issue, pages, and DOI, when available.

## Notes

- The data are provided in Excel format (`.xls` and `.xlsx`).
- The original raw result structure is preserved to make the reported computational results traceable to the paper.
- Detailed descriptions of workbook sheets and data fields are available in the README files inside the subdirectories.
