# gha-google-bloaty

[![.github/workflows/test.yml](https://github.com/thebrowsercompany/gha-google-bloaty/actions/workflows/test.yml/badge.svg)](https://github.com/thebrowsercompany/gha-google-bloaty/actions/workflows/test.yml)

A GitHub action that builds and runs google bloaty

## Usage

An example workflow that runs this action:

```yml
- name: Run google/bloaty
  uses: thebrowsercompany/gha-google-bloaty@v1
  with:
    bloaty-args: --csv -d inputfiles,segments main.exe
    bloaty-output-file: ${{ github.workspace }}/bloaty-main-exe.csv
```

An example workflow that uses globs to find files:

```yml
- name: Run google/bloaty
  uses: thebrowsercompany/gha-google-bloaty@v1
  with:
    bloaty-args: --csv -d inputfiles,segments main.exe
    bloaty-output-file: ${{ github.workspace }}/bloaty-main-exe.csv
    bloaty-input-files: |
      ${{ github.workspace }}/build/**/*.dll
      ${{ github.workspace }}/out/example.exe
```

An example workflow that runs this action and attempts to cache bloaty
for subsequent runs:

```yml
- name: Run google/bloaty
  uses: thebrowsercompany/gha-google-bloaty@v1
  with:
    bloaty-args: --csv -d inputfiles,segments main.exe
    bloaty-output-file: ${{ github.workspace }}/bloaty-main-exe.csv
    cache-bloaty: 'true'
```

### Inputs

```yml
bloaty-version:
  description: A Git ref specifying the version of bloaty to build.
  default: 'refs/heads/main'
  required: false

bloaty-checkout-dir:
  description: Where to clone and build google/bloaty
  default: ${{ github.workspace }}/.google-bloaty
  required: false

bloaty-args:
  description: The arguments to pass to bloaty. Input filenames must use absolute paths.
  default: ''
  required: true

bloaty-input-files:
  description: A list of input filenames and glob patterns separated by newlines. You cannot set bloaty's -c flag when using this.
  default: ''
  required: false  

bloaty-output-file:
  description: A filename where bloaty output should be written.
  default: 'bloaty-output'
  required: true

bloaty-repository:
  description: The GitHub repository (owner/name) to clone bloaty from.
  default: 'google/bloaty'
  required: false

cache-bloaty:
  description: Cache the bloaty executable for faster builds.
  default: 'false'
  required: false

cache-bloaty-key-prefix:
  description: A prefix for the cache key. The action appends the Bloaty version. Only used if 'cache-bloaty' is true. Defaults to `bloaty`.
  default: ''
  required: false
```
