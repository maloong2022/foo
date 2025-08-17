# python 工程

## create venv, pyproject.toml and .git

```bash
uv init
```

## config build backend system

add the config into pyproject.toml

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"
```

## use the src layout to manage the project

add `src/foo` directory and add the `__init__.py` to project, and the src/[project name] is the hatchling build system default build directory.

## uv add package

```bash
uv add flask
```

## sync dependency

```bash
uv sync
```

## build package

```bash
uv build
```
