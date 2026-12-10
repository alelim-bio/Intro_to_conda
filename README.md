# Introduction to conda for bioinformatics

How to install conda, set it up for bioinformatics software, keep environments reproducible, and use them in SLURM jobs on an HPC cluster.

- [Install](#install)
- [Channels](#channels)
- [Environments](#environments)
- [Reproducibility](#reproducibility)
- [Using conda in SLURM jobs](#using-conda-in-slurm-jobs)
- [HPC housekeeping](#hpc-housekeeping)
- [pixi: per-project environments with a lockfile](#pixi-per-project-environments-with-a-lockfile)
- [Further reading](#further-reading)

## Install

Use [Miniforge](https://github.com/conda-forge/miniforge). It is a minimal installer whose only default channel is conda-forge, and it includes `mamba`.

```bash
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash "Miniforge3-$(uname)-$(uname -m).sh" -b -p "$HOME/miniforge3"
"$HOME/miniforge3/bin/conda" init bash
```

Open a new shell afterwards. On a cluster with a small home quota, install to project storage instead of `$HOME` (change `-p`).

**Why not Anaconda or Miniconda?** Both default to Anaconda's `defaults` channel. Anaconda's terms of service require a paid licence for organisations with 200 or more employees using that channel, and Anaconda has applied this to universities and research institutes. conda-forge and Bioconda are community channels and are not covered. Check your institution's policy before using `defaults`.

## Channels

Bioconda packages are built against conda-forge, so set the channels once in this order, with strict priority (the configuration the [Bioconda docs](https://bioconda.github.io/) give):

```bash
conda config --add channels bioconda
conda config --add channels conda-forge
conda config --set channel_priority strict
conda config --show channels   # conda-forge first, then bioconda
```

Mixing in `defaults` causes most of the "unsatisfiable" solves and broken shared libraries people hit with bioinformatics tools.

## Environments

Leave `base` alone and create one environment per project or tool set:

```bash
conda create -n qc fastqc multiqc
conda activate qc
conda install seqkit          # add to the active environment
conda deactivate
conda env list
conda env remove -n qc
```

Since conda 23.10 the solver is libmamba by default, so `conda` and `mamba` solve at similar speed; `mamba` remains available as a drop-in command.

Prefer an `environment.yml` checked into the project over installing packages one by one:

```yaml
name: rnaseq
channels:
  - conda-forge
  - bioconda
dependencies:
  - python=3.12
  - salmon
  - fastqc
  - multiqc
  - pandas
```

```bash
conda env create -f environment.yml
conda env update -f environment.yml --prune   # after editing the file
```

## Reproducibility

There are two kinds of export, and they answer different questions.

```bash
# What I asked for: portable across Linux and macOS, re-solved on install
conda env export --from-history > environment.yml

# Exactly what is installed, with build strings: reproducible on the same OS only
conda env export > environment.lock.yml
```

A plain `conda env export` from Linux usually fails to install on a Mac, because builds like `libgcc-ng` do not exist there. For exact, cross-platform locks use [conda-lock](https://github.com/conda/conda-lock) or [pixi](#pixi-per-project-environments-with-a-lockfile), and keep the lock file with the analysis.

## Using conda in SLURM jobs

Create the environment once, on a login node or in an interactive job, not inside every batch job. Then activate it in the job script:

```bash
#!/bin/bash
#SBATCH --job-name=salmon_quant
#SBATCH --cpus-per-task=8
#SBATCH --mem=16G
#SBATCH --time=02:00:00
#SBATCH --output=%x_%j.out

set -euo pipefail

# Batch scripts run in a non-interactive shell that does not read ~/.bashrc,
# so `conda activate` is undefined until the shell hook is loaded.
eval "$("$HOME/miniforge3/bin/conda" shell.bash hook)"
conda activate rnaseq

salmon quant -i index/ -l A -1 R1.fastq.gz -2 R2.fastq.gz \
    -p "${SLURM_CPUS_PER_TASK}" -o quant/sample1
```

If your cluster provides conda as a module, replace the `eval` line with the `module load` command your site documents, followed by `eval "$(conda shell.bash hook)"`.

For a single command, `conda run -n rnaseq salmon ...` avoids activation altogether.

## HPC housekeeping

The package cache and environments grow quickly, and home directories on clusters are small. Point both at project storage:

```bash
conda config --add pkgs_dirs /path/to/project/conda/pkgs
conda config --add envs_dirs /path/to/project/conda/envs
conda clean --all        # remove cached tarballs and unused packages
```

## pixi: per-project environments with a lockfile

[pixi](https://pixi.sh) uses the same conda-forge and Bioconda packages but keeps the environment inside the project directory and writes a lock file on every change, which makes the reproducibility step automatic:

```bash
pixi init --channel conda-forge --channel bioconda
pixi add samtools python=3.12
pixi run samtools --version
```

Commit `pixi.toml` and `pixi.lock`; a collaborator runs `pixi install` and gets the identical environment on Linux, macOS or Windows.

## Further reading

- [conda user guide](https://docs.conda.io/projects/conda/en/latest/user-guide/index.html) and [cheat sheet](https://docs.conda.io/projects/conda/en/latest/user-guide/cheatsheet.html)
- [Bioconda](https://bioconda.github.io/)
- [conda-forge documentation](https://conda-forge.org/docs/)
- [pixi documentation](https://pixi.sh)
