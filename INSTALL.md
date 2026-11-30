# Running the personalisation practical on your own machine

You do not need this for the class: the Binder link in the README gives you the
same environment in your browser. Use this if you want to keep the models and the
results on your own machine, or if Binder is down.

This is the same environment as the signalling practical. If you already created
it there, just activate it and skip to step 3.

Allow about 15 minutes and 10 GB of free disk space.

## 1. Get conda

- **Windows**: install WSL first (`wsl --install` in PowerShell as administrator,
  then reboot) and work inside the Ubuntu terminal.
- **Linux and WSL**:

  ```bash
  wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
  bash Miniconda3-latest-Linux-x86_64.sh
  ```

- **macOS**: download the installer for your CPU from
  <https://repo.anaconda.com/miniconda/> and run it with `bash`.

Close and reopen the terminal when it finishes.

## 2. Create the environment

```bash
conda env create -f environment.yml
conda activate CSB
```

The versions are pinned on purpose. Installing the packages by hand without the
pins gives you a newer GINsim with a newer Java, and with Java 17 or later the
bioLQM tools are missing from Python.

## 3. Launch the notebook

```bash
jupyter lab practical_personalisation.ipynb
```

## Problems seen before

| Symptom | Fix |
|---|---|
| Error mentioning `libc6` or `GLIBC` when MaBoSS runs on WSL | `sudo apt install glibc-source` |
| `maboss.load` cannot find the model | Run jupyter from the repository folder, the paths in the notebook are relative |
| Simulations look identical for every cell line | You are probably setting the initial state but not the rates. A mutation needs `$u_node = 0` or `$d_node = 0`, not just an istate |
| `KeyError` on a node name | The profile tables carry node names, not gene names. `models/PKN_genes.txt` maps one to the other |

## The full PROFILE pipeline

Regenerating the profiles from the raw GDSC matrices needs R, RStudio and about
100 MB of data, and is not part of the practical. The README points at the
original repositories if you want to do it.
