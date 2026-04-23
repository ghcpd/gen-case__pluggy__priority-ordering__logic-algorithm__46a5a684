# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest testing/test_hookcaller.py::test_adding_nonwrappers_tryfirst testing/test_hookcaller.py::test_adding_wrappers_complex testing/test_hookcaller.py::test_adding_wrappers_ordering_tryfirst testing/test_hookcaller.py::test_call_extra_hook_order testing/test_pluginmanager.py::test_register_while_calling[False] testing/test_pluginmanager.py::test_register_while_calling[True] -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.
