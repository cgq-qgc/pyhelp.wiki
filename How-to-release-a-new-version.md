- Bump version in `appveyor.yml`, `__init__.py`, and `recipe\meta.yaml`
- Wait for AppVeyor to build the `pip` and `conda` packages successfully.
- Download the `pip` and `conda` packages from AppVeyor artifacts.
- Publish the new release in GitHub.
- Publish to Anaconda with `anaconda.exe upload --user cgq-qgc pyhelp-0.1.1-py36h39e3cac_0.tar.bz2`
- Publish to PyPi with :
  - `twine upload pyhelp-0.1.1.tar.gz`
  - `twine upload pyhelp-0.1.1.dev0-cp36-cp36m-win_amd64.whl`
- Bump version back to `dev0` in `appveyor.yml`, `__init__.py`, and `recipe\meta.yaml`

