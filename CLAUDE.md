# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Service Fabric CLI (sfctl) is a command-line tool for managing Azure Service Fabric clusters. It's a Python-based CLI built on the Knack framework that wraps the Azure Service Fabric REST API.

**Current version:** 11.2.1
**Python compatibility:** Python 3.8, 3.9, 3.10
**Package configuration:** [src/setup.py](src/setup.py) (entry point: `sfctl=sfctl:launch`)

## Development Commands

### Setup
```bash
# Install in development mode from src directory
cd src
pip install -e .

# Install test dependencies
pip install -r ../requirements.txt
```

### Testing
```bash
# Run all tests with coverage
nose2 -v --with-coverage --coverage sfctl

# Run tests from root directory
./scripts/verify.sh test

# Run a specific test file
nose2 -v sfctl.tests.app_test

# Test configuration is in nose2.cfg (test-file-pattern=*test*.py, start-dir=src)
```

### Linting
```bash
# Lint everything (CLI + checkers)
./scripts/verify.sh lint

# Lint only CLI code
pylint ./src/sfctl --msg-template='{path}({line}): [{msg_id}{obj}] {msg}' --load-plugins=checkers

# Lint configuration is in pylintrc
# Custom pylint checkers are in src/checkers/ (loaded via --load-plugins=checkers)
```

### Local verification (test + lint)
```bash
./scripts/verify.sh local
```

## Architecture

### Entry Point & Command Flow
1. **[__init__.py](src/sfctl/__init__.py)**: Exports `launch` function for console script entry point
2. **[entry.py](src/sfctl/entry.py)**: `launch()` function is the main entry point
   - Defined in [src/setup.py](src/setup.py) console_scripts as `sfctl=sfctl:launch`
3. Creates `VersionedCLI` instance extending Knack's CLI framework
4. Uses custom `SFInvoker` class to handle command execution
5. After each command, checks cluster version compatibility unless it's a help command

### Command Structure
Commands follow a two-tier architecture:

1. **Standard Commands** ([commands.py](src/sfctl/commands.py)):
   - Direct mappings to Azure Service Fabric SDK methods
   - Defined using `CommandGroup` with path format: `azure.servicefabric#ServiceFabricClientAPIs.{method_name}`
   - Examples: `sfctl cluster health`, `sfctl node list`, `sfctl application info`

2. **Custom Commands** ([commands.py](src/sfctl/commands.py) + custom_*.py files):
   - Complex operations requiring additional logic
   - Defined with paths like `sfctl.custom_app#{}`, `sfctl.custom_cluster#{}`, etc.
   - Examples: application upload, cluster select, service creation
   - Implementation files: [custom_app.py](src/sfctl/custom_app.py), [custom_cluster.py](src/sfctl/custom_cluster.py), [custom_service.py](src/sfctl/custom_service.py), etc.

### Authentication & API Client
- **[apiclient.py](src/sfctl/apiclient.py)**: Factory function `create()` builds `ServiceFabricClientAPIs` instances
- **[auth.py](src/sfctl/auth.py)**: Handles two authentication types:
  - `ClientCertAuthentication`: Certificate-based (PEM or cert+key)
  - `AdalAuthentication`: Azure Active Directory
- **[config.py](src/sfctl/config.py)**: Stores connection settings in `~/.sfctl/` directory
  - Cluster endpoint, security type, certificates, AAD tokens
  - Telemetry preferences

### Help System
- Main help text: [helps/main.py](src/sfctl/helps/main.py)
- Command-specific help: [helps/](src/sfctl/helps/) directory (app.py, cluster.py, node.py, etc.)
- All help modules are imported in [commands.py](src/sfctl/commands.py) to populate global help dict

### Configuration & State
- **Config directory**: `~/.sfctl/` (SF_CLI_CONFIG_DIR)
- **[state.py](src/sfctl/state.py)**: Persistent state management across commands
- **[telemetry.py](src/sfctl/telemetry.py)**: Application Insights telemetry (user can opt-out via settings)

### Custom Parameters
- **[params.py](src/sfctl/params.py)**: Defines custom argument handling for commands
  - `json_encoded()` function accepts JSON strings or file paths (prefix with `@`)
  - Excluded from auto-generation: `self, raw, custom_headers, operation_config, content_version, kwargs, client`

## Key Implementation Details

### Application Upload ([custom_app.py](src/sfctl/custom_app.py))
- Uses parallel processing with `joblib.Parallel` for multi-file uploads
- Progress tracking via `tqdm`
- Custom `tqdm_joblib` context manager patches joblib for progress reporting

### Cluster Selection ([custom_cluster.py](src/sfctl/custom_cluster.py))
- `select` command stores endpoint and auth config
- `check_cluster_version()` validates CLI/cluster compatibility every 24 hours
- No client needed (runs before connection established)

### Error Handling
- [custom_exceptions.py](src/sfctl/custom_exceptions.py): Custom exception types
- `SFInvoker.execute()` catches specific errors (e.g., EventStore service not installed)

### Version Checking
- CLI version from package metadata via `get_cli_version_from_pkg()`
- Version compatibility check interval: 24 hours (SF_CLI_VERSION_CHECK_INTERVAL)

## Testing Strategy

### Test Files Structure
- All tests in [src/sfctl/tests/](src/sfctl/tests/)
- Naming: `*_test.py` pattern
- Key test types:
  - `request_generation_test.py`: Validates API request generation
  - `command_processing_test.py`: Command parsing and execution
  - `help_text_test.py`: Help text validation
  - `live_scenario_test.py`: Integration tests (requires live cluster)

### Test Resources
- `sample_yaml/`: YAML files for mesh resource tests
- `sample_json/`: JSON test fixtures
- `sample_nested_folders/`: Test fixtures for file operations
- `mock_server.py`: HTTP mock server for unit tests
- `helpers.py`: Shared test utilities

### VCR for HTTP Testing
- Uses `vcrpy` library to record/replay HTTP interactions
- Allows testing API calls without live cluster

## Command Categories

The CLI groups commands into these main categories:
- **cluster**: Cluster management and health
- **node**: Node operations
- **application**: Application lifecycle
- **service**: Service management
- **partition/replica**: Partition and replica operations
- **compose**: Docker Compose deployments
- **chaos**: Chaos testing orchestration
- **events**: EventStore queries
- **store**: Image store operations
- **property**: Naming service properties
- **rpm**: Repair manager tasks
- **container**: Container operations
- **is**: Infrastructure service commands
- **settings**: CLI configuration

## Notes on Debugging

When reporting issues, users should include:
- Verbose output: Add `--debug` flag to any command
- sfctl version: `pip show sfctl`
- Cluster runtime version
