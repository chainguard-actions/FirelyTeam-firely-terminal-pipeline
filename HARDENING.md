<!-- markdownlint-disable -->

# Hardening Report: FirelyTeam--firely-terminal-pipeline/v0.12.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **FirelyTeam--firely-terminal-pipeline/v0.12.1** was hardened automatically. 12 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml has a uses: reference pinned to a mutable tag instead of a full commit SHA: `uses: actions/upload-artifact@v7`.

Locations:

- `action.yml:751`

### github-env-injection (severity: high)

Step 'Determine FHIR package cache key' writes input-derived values to $GITHUB_OUTPUT without first stripping newlines with `printf '%s' ... | tr -d '\n\r'`: `echo "key=fhir-packages-${RUNNER_OS}-ft${installedFirelyTerminalVersion:-$FIRELY_TERMINAL_VERSION}-zts${INPUT_TERMINOLOGY_SERVICE_BFARM_ENABLED}-..." >> "$GITHUB_OUTPUT"`. FIRELY_TERMINAL_VERSION and INPUT_TERMINOLOGY_SERVICE_BFARM_ENABLED come from inputs.*.

Locations:

- `action.yml:389`

### github-env-injection (severity: high)

Step 'Detect FHIR version and determine dependency source' writes `echo "FHIR_VERSION=$fhirVersion" >> "$GITHUB_ENV"`. fhirVersion is read from repository content (package.json / sushi-config.yaml through jq/yq, including a base64-decoded value), not a literal computed in the script, and nothing strips newlines from it. A multi-line value could inject extra environment variables.

Locations:

- `action.yml:286`

### script-injection (severity: high)

Rule (b): boolean inputs are expanded unquoted and run as commands. `if $INPUT_DOTNET_VALIDATION_ENABLED || $INPUT_TERMINOLOGY_SERVICE_BFARM_ENABLED; then` runs whatever the input contains. The same pattern (`if $INPUT_X; then`) is used for DOTNET_VALIDATION_ENABLED, JAVA_VALIDATION_ENABLED, SUSHI_ENABLED, SUSHI_USE_CONFIG_DEPENDENCIES, CLOSE_SLICING_FOR_VALIDATION, JAVA_SNAPSHOT_ENABLED and REPORT_RENDERER_ENABLED in almost every step. Fix: compare quoted values, e.g. `[[ "$INPUT_X" == "true" ]]`.

Locations:

- `action.yml:106`
- `action.yml:132`
- `action.yml:183`
- `action.yml:300`
- `action.yml:605`
- `action.yml:766`

### script-injection (severity: high)

Rule (b): unquoted expansion of input-derived env vars in the 'Install Firely.Terminal' step: `dotnet tool install --global Firely.Terminal --version $FIRELY_TERMINAL_VERSION`.

Locations:

- `action.yml:135`

### script-injection (severity: high)

Rule (b): unquoted credentials in the 'Simplifier login' step: `fhir login email=$INPUT_SIMPLIFIER_USERNAME password=$INPUT_SIMPLIFIER_PASSWORD`.

Locations:

- `action.yml:159`

### script-injection (severity: high)

Rule (b): unquoted input in the 'Install fsh-sushi' step: `sudo npm install -g fsh-sushi@$SUSHI_VERSION`.

Locations:

- `action.yml:573`

### script-injection (severity: high)

Rule (b): unquoted input in the SUSHI steps: `sushi $INPUT_SUSHI_OPTIONS`. This appears in 'Generate conformance resources with SUSHI' and in 'Re-run SUSHI...'.

Locations:

- `action.yml:592`
- `action.yml:955`

### script-injection (severity: high)

Rule (b): unquoted inputs in the 'Run Quality Control checks' step: `fhir check $INPUT_PATH_TO_QUALITY_CONTROL_RULES $CHECK_ARGS` and `if echo $INPUT_EXPECTED_FAILS | grep ...`. CHECK_ARGS is built from INPUT_DOTNET_FAIL_ON (validated against a case list).

Locations:

- `action.yml:714`

### script-injection (severity: high)

Rule (b): the 'Download Java Validator' step runs input data through eval. `JAVA_VALIDATOR_DOWNLOAD_LOCATION=$(eval echo "$JAVA_VALIDATOR_DOWNLOAD_LOCATION")` evaluates the inputs.JAVA_VALIDATOR_DOWNLOAD_LOCATION value, so any `$(...)`, backticks or `;` in it runs as a command. The result is then expanded unquoted: `wget -q $JAVA_VALIDATOR_DOWNLOAD_LOCATION -O validator_cli.jar`.

Locations:

- `action.yml:793`
- `action.yml:796`

### script-injection (severity: high)

Rule (b): unquoted input-derived variables in the 'Validate all conformance resources' step: `for p in $INPUT_PATH_TO_CONFORMANCE_RESOURCES;` (no shellcheck directive), `echo $INPUT_EXPECTED_FAILS`, and `java -jar validator_cli.jar $GITHUB_WORKSPACE/$p*.xml ... -version $FHIR_VERSION $INPUT_JAVA_VALIDATION_OPTIONS $UNESCPAED_IG_DEPENDENCIES $LOCAL_IG_PARAMETERS`.

Locations:

- `action.yml:838`
- `action.yml:843`
- `action.yml:854`
- `action.yml:856`

### script-injection (severity: high)

Rule (b): unquoted input-derived variables in the 'Validate all example resources' step: `for p in $INPUT_PATH_TO_CONFORMANCE_RESOURCES;`, `for p in $PATH_TO_EXAMPLES;`, `echo $INPUT_EXPECTED_FAILS`, and `java -jar validator_cli.jar ... -version $FHIR_VERSION $INPUT_JAVA_VALIDATION_OPTIONS ...`.

Locations:

- `action.yml:907`
- `action.yml:912`
- `action.yml:923`
- `action.yml:925`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses, github-env-injection, script-injection

**Notes:**

All changes are in action.yml.
- Pinned actions/upload-artifact@v7 to its commit SHA cf430e030ddbb5b0abf93d22962f4752f3646cd9.
- Values written to GITHUB_ENV and GITHUB_OUTPUT now have newlines stripped first: FHIR_VERSION, plus the cache path and cache key. Upstream ran the cache-path and sha256sum commands inside echo, so a failure there never stopped the step; '|| true' keeps that.
- Every true/false input that was run as a command ('if $INPUT_X') is now compared as text with [[ "$X" == "true" ]].
- Single values are now quoted: the Firely Terminal version, the Simplifier login arguments, the fsh-sushi version, and $USER and the cache path in rm -rf.
- The QC rules path is passed as ${VAR:+"$VAR"}, because it is optional.
- The QC CHECK_ARGS and NO_FAIL_ARGS are now bash arrays. The EXPECTED_FAILS checks use printf with a quoted value.
- The eval in 'Download Java Validator' is gone. The $JAVA_VALIDATOR_VERSION / ${JAVA_VALIDATOR_VERSION} placeholder in the URL is now filled in by plain text substitution, and the URL passed to wget is quoted.
- The list inputs (SUSHI_OPTIONS, JAVA_VALIDATION_OPTIONS, PATH_TO_CONFORMANCE_RESOURCES, PATH_TO_EXAMPLES) go into arrays assigned unquoted, with a shellcheck disable comment. They split and expand wildcards exactly as before, and the arrays are then expanded quoted.
- The IG dependencies read from package.json are split into an array with read -a. The local and combined -ig parameters are built as arrays.
- In the java commands the paths are quoted and only the *.xml / *.json wildcard is left unquoted, so it still matches files.

