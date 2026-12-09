<!-- markdownlint-disable -->

# Hardening Report: FirelyTeam--firely-terminal-pipeline/v0.11.7

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **FirelyTeam--firely-terminal-pipeline/v0.11.7** was hardened automatically. 12 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has a composite step whose uses: ref is a tag, not a 40-character commit SHA: `uses: actions/upload-artifact@v7`. Every other uses: in the file is pinned to a SHA.

Locations:

- `action.yml:752`

### script-injection (severity: high)

Rule (b), with eval: the 'Download Java Validator' step runs `JAVA_VALIDATOR_DOWNLOAD_LOCATION=$(eval echo "$JAVA_VALIDATOR_DOWNLOAD_LOCATION")`, and that variable comes straight from inputs.JAVA_VALIDATOR_DOWNLOAD_LOCATION. eval makes the shell re-parse the input, so any $(...), backticks or ';' in it will run. The next line then uses it unquoted: `wget -q $JAVA_VALIDATOR_DOWNLOAD_LOCATION -O validator_cli.jar`. The step also runs `if $INPUT_JAVA_VALIDATION_ENABLED; then` unquoted.

Locations:

- `action.yml:794`
- `action.yml:797`

### script-injection (severity: high)

Rule (b): 'Install Firely.Terminal' expands inputs unquoted: `dotnet tool install --global Firely.Terminal --version $FIRELY_TERMINAL_VERSION`. It also runs `if $INPUT_DOTNET_VALIDATION_ENABLED || $INPUT_TERMINOLOGY_SERVICE_BFARM_ENABLED; then`, which executes the raw input value as a command.

Locations:

- `action.yml:132`
- `action.yml:135`

### script-injection (severity: high)

Rule (b): 'Simplifier login' expands the credential inputs unquoted: `fhir login email=$INPUT_SIMPLIFIER_USERNAME password=$INPUT_SIMPLIFIER_PASSWORD`. It also runs `if $INPUT_DOTNET_VALIDATION_ENABLED; then` unquoted.

Locations:

- `action.yml:158`
- `action.yml:159`

### script-injection (severity: high)

Rule (b): 'Install fsh-sushi' expands an input unquoted: `sudo npm install -g fsh-sushi@$SUSHI_VERSION`, and also runs `if $INPUT_SUSHI_ENABLED; then` unquoted.

Locations:

- `action.yml:572`
- `action.yml:574`

### script-injection (severity: high)

Rule (b): 'Generate conformance resources with SUSHI' runs `sushi $INPUT_SUSHI_OPTIONS` (from inputs.SUSHI_OPTIONS) unquoted, and also `if $INPUT_SUSHI_ENABLED; then`.

Locations:

- `action.yml:592`
- `action.yml:593`

### script-injection (severity: high)

Rule (b): 'Re-run SUSHI ...' runs `if $CLOSE_SLICING_FOR_VALIDATION && $INPUT_SUSHI_ENABLED; then` and `sushi $INPUT_SUSHI_OPTIONS`, with the input values unquoted.

Locations:

- `action.yml:954`
- `action.yml:956`

### script-injection (severity: high)

Rule (b): 'Run Quality Control checks' expands inputs unquoted: `if echo $INPUT_EXPECTED_FAILS | grep -w -q VALIDATION_CONFORMANCE_DOTNET`, `fhir check $INPUT_PATH_TO_QUALITY_CONTROL_RULES $CHECK_ARGS` and `elif $INPUT_REPORT_RENDERER_ENABLED; then`. It also runs `if $INPUT_DOTNET_VALIDATION_ENABLED; then` unquoted.

Locations:

- `action.yml:687`
- `action.yml:709`
- `action.yml:715`
- `action.yml:725`

### script-injection (severity: high)

Rule (b): 'Validate all conformance resources in scope of the repository' expands inputs unquoted: `for p in $INPUT_PATH_TO_CONFORMANCE_RESOURCES`, `if echo $INPUT_EXPECTED_FAILS | grep ...`, `java -jar validator_cli.jar $GITHUB_WORKSPACE/$p*.xml ... -version $FHIR_VERSION $INPUT_JAVA_VALIDATION_OPTIONS ...` and `if $INPUT_JAVA_VALIDATION_ENABLED; then`.

Locations:

- `action.yml:815`
- `action.yml:839`
- `action.yml:854`
- `action.yml:857`

### script-injection (severity: high)

Rule (b): 'Validate all example resources in scope of the repository' expands inputs unquoted: `for p in $INPUT_PATH_TO_CONFORMANCE_RESOURCES`, `for p in $PATH_TO_EXAMPLES`, `if echo $INPUT_EXPECTED_FAILS | grep ...`, `java -jar validator_cli.jar ... -version $FHIR_VERSION $INPUT_JAVA_VALIDATION_OPTIONS ...` and `if $INPUT_JAVA_VALIDATION_ENABLED; then`.

Locations:

- `action.yml:890`
- `action.yml:908`
- `action.yml:913`
- `action.yml:923`
- `action.yml:926`

### script-injection (severity: high)

Rule (b): several other steps run a boolean-flag input as an unquoted command (e.g. `if $INPUT_DOTNET_VALIDATION_ENABLED; then`, `if $INPUT_SUSHI_USE_CONFIG_DEPENDENCIES; then`, `if $CLOSE_SLICING_FOR_VALIDATION; then`, `if $INPUT_JAVA_SNAPSHOT_ENABLED; then`). Whatever the input holds is executed as shell code. Affected steps: Check if .NET is installed, Check .NET SDK Version, Check Firely Terminal Version, Detect FHIR version, Validate FHIR version support, Set FHIR specification, Check if npm is installed, Check npm Version, Check SUSHI version, Pre-processing FHIR profiles, Configure Firely Terminal validator engine, Remove package cache (which also runs `rm -rf $fhirCacheLocation` unquoted) and Check if Java is installed. Compare them as strings instead, e.g. `[[ "$INPUT_X" == "true" ]]`.

Locations:

- `action.yml:106`
- `action.yml:121`
- `action.yml:147`
- `action.yml:184`
- `action.yml:199`
- `action.yml:301`
- `action.yml:407`
- `action.yml:549`
- `action.yml:562`
- `action.yml:583`
- `action.yml:606`
- `action.yml:661`
- `action.yml:767`
- `action.yml:769`
- `action.yml:777`

### github-env-injection (severity: high)

'Determine FHIR package cache key' writes `echo "key=fhir-packages-${RUNNER_OS}-ft${installedFirelyTerminalVersion:-$FIRELY_TERMINAL_VERSION}-zts${INPUT_TERMINOLOGY_SERVICE_BFARM_ENABLED}-..." >> "$GITHUB_OUTPUT"`. FIRELY_TERMINAL_VERSION and INPUT_TERMINOLOGY_SERVICE_BFARM_ENABLED come from inputs.*, and no `printf '%s' ... | tr -d '\n\r'` step strips newlines before the write. A newline in either input could add extra outputs.

Locations:

- `action.yml:390`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, script-injection, github-env-injection

**Notes:**

Pinned actions/upload-artifact@v7 to cf430e030ddbb5b0abf93d22962f4752f3646cd9. Replaced every `if $INPUT_X; then` (and `||`/`&&` combos, elif) with `[[ "$X" == "true" ]]` string comparisons. Quoted the single-value inputs: dotnet tool --version, fsh-sushi@version, fhir login email=/password=, and rm -rf on the cache path. PATH_TO_QUALITY_CONTROL_RULES is now passed as ${VAR:+"$VAR"}. CHECK_ARGS/NO_FAIL_ARGS are now bash arrays. EXPECTED_FAILS is checked with printf '%s\n' "$X" | grep -w. The eval on JAVA_VALIDATOR_DOWNLOAD_LOCATION is gone: the literal $JAVA_VALIDATOR_VERSION / ${JAVA_VALIDATOR_VERSION} placeholder is substituted with bash parameter replacement and the URL is passed to wget quoted. List inputs (SUSHI_OPTIONS, JAVA_VALIDATION_OPTIONS, PATH_TO_CONFORMANCE_RESOURCES, PATH_TO_EXAMPLES) go into unquoted array assignments, so they split and glob the same way as upstream, and are then expanded as "${arr[@]}". The -ig parameter lists are now arrays, and the file globs are written "$GITHUB_WORKSPACE/$p"*.xml. In the cache key step, the version and ZTS flag have newlines and carriage returns stripped (tr -d '\n\r') before the write to GITHUB_OUTPUT.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In action.yml, the step 'Detect FHIR version and determine dependency source' now strips newlines from the FHIR version before writing it to GITHUB_ENV. It runs safeFhirVersion=$(printf '%s' "$fhirVersion" | tr -d '\n\r') and writes FHIR_VERSION=$safeFhirVersion. The version is read from package.json or sushi-config.yaml, so this stops a newline in those files from adding extra GITHUB_ENV entries. Nothing else changed. I checked the other GITHUB_ENV/GITHUB_OUTPUT writes: they write fixed text, values the script itself sets to true/false, or values that are already cleaned.

