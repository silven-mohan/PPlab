# PPlab

Python lab exercises. Each folder is named by the date (dd-mm-yyyy) of the lab session, so the index below is in date order.

## How to run

Each script is standalone. Run it with Python 3 from inside its own folder, because the file-handling scripts open text files by relative name:

```sh
cd 16-07-2026
python3 arithops.py
```

## Index

| Folder | Topic | Scripts |
| --- | --- | --- |
| `16-07-2026` | Basics: input, operators, types, if/elif/else | `helloworld.py`, `inputfromuser.py`, `dynamictype.py`, `arithops.py`, `relationalops.py`, `contolstats.py` (largest of three numbers) |
| `23-07-2026` | Loops: Collatz sequence | `collatz.py` (sequence and length for one number), `collatzmax.py` (longest sequence up to an upper bound) |
| `30-07-2026` | Lists and strings | `list.py`, `avgscores.py`, `scores.py`, `evenCount.py`, `indexing.py`, `length.py`, `vowels.py`, `mult.py` (multiplication table) |
| `06-08-2026` | Functions: prime and perfect numbers | `isprime.py` (primality using a list of smaller primes), `isperfect.py`, `perfect.py` (perfect numbers in a range) |
| `13-08-2026` | Functions: argument types and series | `posArgs.py`, `kwrdArgs.py`, `defArgs.py`, `factorial.py`, `xpowern.py`, `epowerx.py`, `sinx.py`, `cosx.py` (series approximations of e^x, sin x and cos x) |
| `20-08-2026` | Variable scopes, sets, tuples | `localscope.py`, `globalscope.py`, `nonlocalscope.py`, `minmax.py`, `setdemo.py`, `tuples.py` |
| `25-08-2026` | Sets, dictionaries and file I/O | `setimpl.py`, `dictimpl.py`, `fileopen.py` (copies `example.txt` to `f2.txt`), `studist.py` (counts students per district from keyboard input), `studfile.py` (same, from `student.txt`), `charfreq.py` (character counts of `wiki.txt`); data files `example.txt`, `f2.txt`, `student.txt`, `wiki.txt` |
| `27-08-2026` | Substitution cipher decryption | `decrypt.py` (decodes `first.txt` using a substitution table and writes `firstdecoded.txt`), `seconddecrypt.py` (partial table applied to `second.txt`), `charfreq.py` (letter frequencies of `second.txt`, used to guess the table) |
| `task-1` | Four primality-check implementations, each timing a run over 2 to 99999 | `checkn.py` (all factors), `checkn2.py` (up to n/2), `checksqrt.py` (up to the square root), `checkusingprimes.py` (square root, using the primes found so far); the timings on the author's machine are in comments at the end of each file |
| `misc` | Extra exercises | `gcd.py` (Euclid's algorithm), `mult_table.py` (table up to 20 for one number), `mult_tablev2.py` (tables for 1 to 20) |

## Notes

- All scripts were checked with `py_compile` and compile on Python 3.
- `.gitignore` excludes Vim swap files, `__pycache__` and editor folders.
