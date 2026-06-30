# AIMS7: A Database of Degree-Seven Polynomials and Galois Groups

AIMS7 is a database of height-bounded irreducible degree-seven polynomials over the rational numbers, together with their computed Galois groups.

The database contains 1,686,353 rows.

Each row corresponds to one irreducible polynomial of degree seven and records its associated Galois group over Q.

## Description

The polynomials have the form

f(x) = a_7 x^7 + a_6 x^6 + ... + a_1 x + a_0 in Z[x].

The database was constructed from a height-bounded enumeration of irreducible degree-seven polynomials. It is part of the research work of Jurgen Mezinaj on databases of polynomials, Galois groups, arithmetic invariants, and computational applications.

The organization of the data follows the general philosophy of online mathematical databases such as the LMFDB, where arithmetic objects are stored together with exact invariants and labels so that they can be searched, compared, and used in further computational experiments.

## Data Files

The database is split into five CSV files because GitHub browser upload does not allow files larger than 25MB.

The files are:

- data/AIMS7_part001.csv
- data/AIMS7_part002.csv
- data/AIMS7_part003.csv
- data/AIMS7_part004.csv
- data/AIMS7_part005.csv

Each file has the same header. Together, these five files form the full AIMS7 Galois group database.

## Loading the Database in Python

Use the following Python code:

    import pandas as pd
    from pathlib import Path

    files = sorted(Path("data").glob("AIMS7_part*.csv"))
    df = pd.concat((pd.read_csv(f) for f in files), ignore_index=True)

    print(df.shape)
    print(df.head())

## Citation

If you use this database, please cite:

Jurgen Mezinaj, "From polynomials to databases: arithmetic structures in Galois theory," Albanian Journal of Mathematics, 19(1), 3--35, 2025.

DOI: https://doi.org/10.51286/albjm/1764087998

Please also cite the LMFDB as a related online mathematical database:

The LMFDB Collaboration, "The L-functions and Modular Forms Database."

https://www.lmfdb.org

For degree-seven number fields in LMFDB, see:

https://www.lmfdb.org/NumberField/?degree=7

## BibTeX

@article{Mezinaj2025PolynomialsDatabases,
  author  = {Mezinaj, Jurgen},
  title   = {From polynomials to databases: arithmetic structures in Galois theory},
  journal = {Albanian Journal of Mathematics},
  volume  = {19},
  number  = {1},
  pages   = {3--35},
  year    = {2025},
  doi     = {10.51286/albjm/1764087998},
  url     = {https://doi.org/10.51286/albjm/1764087998}
}

@misc{LMFDB,
  author = {{The LMFDB Collaboration}},
  title  = {The L-functions and Modular Forms Database},
  url    = {https://www.lmfdb.org},
  note   = {Degree-seven number fields: https://www.lmfdb.org/NumberField/?degree=7}
}

## Author

Jurgen Mezinaj  
Department of Mathematics and Statistics  
Oakland University
