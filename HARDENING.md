<!-- markdownlint-disable -->

# Hardening Report: FirelyTeam--firely-terminal-pipeline/v0.11.4

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **FirelyTeam--firely-terminal-pipeline/v0.11.4** was hardened automatically. 10 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): many steps expand workflow-controlled input env vars without quotes. In most steps the unquoted value is run as a command, e.g. `if $INPUT_DOTNET_VALIDATION_ENABLED || $INPUT_TERMINOLOGY_SERVICE_BFARM_ENABLED; then` ('Check if .NET is installed', 'Check .NET SDK Version', 'Install Firely.Terminal', 'Check Firely Terminal Version', 'Simplifier login', 'Detect FHIR version...', 'Validate FHIR version support', 'Set FHIR specification...', the npm/SUSHI steps, 'Pre-processing FHIR profiles' (`if $CLOSE_SLICING_FOR_VALIDATION`), 'Configure Firely Terminal validator engine', 'Run Quality Control checks' (`elif $INPUT_REPORT_RENDERER_ENABLED`), the Java steps and 'Re-run SUSHI'). If an input holds a command, the shell runs it.

Locations:

- `action.yml:118`

### script-injection (severity: high)

Rule (b) in step 'Simplifier login': `fhir login email=$INPUT_SIMPLIFIER_USERNAME password=$INPUT_SIMPLIFIER_PASSWORD` expands the credential inputs without quotes.

Locations:

- `action.yml:160`

### script-injection (severity: high)

Rule (b) in step 'Install Firely.Terminal': `dotnet tool install --global Firely.Terminal --version $FIRELY_TERMINAL_VERSION` is unquoted. The same problem is in 'Install fsh-sushi': `sudo npm install -g fsh-sushi@$SUSHI_VERSION` and `sudo chown -R $USER ...`.

Locations:

- `action.yml:139`
- `action.yml:582`

### script-injection (severity: high)

Rule (b) in steps 'Generate conformance resources with SUSHI' and 'Re-run SUSHI...': `sushi $INPUT_SUSHI_OPTIONS` is unquoted.

Locations:

- `action.yml:598`
- `action.yml:975`

### script-injection (severity: high)

Rule (b) in step 'Run Quality Control checks': `echo $INPUT_EXPECTED_FAILS | grep ...` and `fhir check $INPUT_PATH_TO_QUALITY_CONTROL_RULES $CHECK_ARGS` are unquoted. CHECK_ARGS contains $INPUT_DOTNET_FAIL_ON, which is checked against an allowlist.

Locations:

- `action.yml:720`

### script-injection (severity: high)

Rule (b) in step 'Download Java Validator': `JAVA_VALIDATOR_DOWNLOAD_LOCATION=$(eval echo "$JAVA_VALIDATOR_DOWNLOAD_LOCATION")` passes an input value through eval, so any `$(...)` or `;` in the input runs. `wget -q $JAVA_VALIDATOR_DOWNLOAD_LOCATION -O validator_cli.jar` is also unquoted. 'Remove package cache' has `rm -rf $fhirCacheLocation` unquoted as well.

Locations:

- `action.yml:800`

### script-injection (severity: high)

Rule (b) in steps 'Validate all conformance resources...' and 'Validate all example resources...': `for p in $INPUT_PATH_TO_CONFORMANCE_RESOURCES`, `for p in $PATH_TO_EXAMPLES`, `echo $INPUT_EXPECTED_FAILS | grep`, and `java -jar validator_cli.jar $GITHUB_WORKSPACE/$p*.xml ... -version $FHIR_VERSION $INPUT_JAVA_VALIDATION_OPTIONS $UNESCPAED_IG_DEPENDENCIES ...` all expand workflow-controlled data without quotes.

Locations:

- `action.yml:860`
- `action.yml:930`

### github-env-injection (severity: high)

Step 'Determine FHIR package cache key' writes input-derived values to $GITHUB_OUTPUT without the `printf '%s' ... | tr -d '\n\r'` step: `echo "key=fhir-packages-${RUNNER_OS}-ft${installedFirelyTerminalVersion:-$FIRELY_TERMINAL_VERSION}-zts${INPUT_TERMINOLOGY_SERVICE_BFARM_ENABLED}-..." >> "$GITHUB_OUTPUT"`. FIRELY_TERMINAL_VERSION and INPUT_TERMINOLOGY_SERVICE_BFARM_ENABLED come from inputs, so a newline in either one adds extra output entries.

Locations:

- `action.yml:398`

### unpinned-uses (severity: high)

action.yml points to a version tag, not a commit SHA: `uses: actions/upload-artifact@v7` (step 'Upload Quality Control report').

Locations:

- `action.yml:758`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 8613aaa..e45a7d3 100644
--- a/action.yml
+++ b/action.yml
@@ -94,6 +94,23 @@ inputs:
 runs:
   using: "composite"
   steps:
   
     # --------------------------------------------------------------------------------------------------- #
     #                                        FIRELY TERMINAL RESTORE                                      #
@@ -103,7 +120,7 @@ runs:
     
     - name: Check if .NET is installed
       run: |
-        if $INPUT_DOTNET_VALIDATION_ENABLED || $INPUT_TERMINOLOGY_SERVICE_BFARM_ENABLED; then
+        if [[ "$INPUT_DOTNET_VALIDATION_ENABLED" == "true" ]] || [[ "$INPUT_TERMINOLOGY_SERVICE_BFARM_ENABLED" == "true" ]]; then
           if ! command -v dotnet &> /dev/null
           then
               echo "dotnet could not be found. Please see actions/setup-dotnet to set it up before running this action."
@@ -118,7 +135,7 @@ runs:
     # Test Firely SDK version
     - name: Check .NET SDK Version
       run: |
-        if $INPUT_DOTNET_VALIDATION_ENABLED; then
+        if [[ "$INPUT_DOTNET_VALIDATION_ENABLED" == "true" ]]; then
           CHECK_DOTNET_VERSION=$(dotnet --version)
           echo "DOTNET_VERSION: $CHECK_DOTNET_VERSION"
         fi
@@ -129,10 +146,10 @@ runs:
     # Install Firely.Terminal
     - name: Install Firely.Terminal
       run: |
-        if $INPUT_DOTNET_VALIDATION_ENABLED || $INPUT_TERMINOLOGY_SERVICE_BFARM_ENABLED; then
+        if [[ "$INPUT_DOTNET_VALIDATION_ENABLED" == "true" ]] || [[ "$INPUT_TERMINOLOGY_SERVICE_BFARM_ENABLED" == "true" ]]; then
           if ! command -v fhir &> /dev/null
           then
-            dotnet tool install --global Firely.Terminal --version $FIRELY_TERMINAL_VERSION > /dev/null
+            dotnet tool install --global Firely.Terminal --version "$FIRELY_TERMINAL_VERSION" > /dev/null
           fi
         fi
       shell: bash
@@ -144,7 +161,7 @@ runs:
     # Test Firely.Terminal install
     - name: Check Firely Terminal Version
       run: |
-        if $INPUT_DOTNET_VALIDATION_ENABLED; then
+        if [[ "$INPUT_DOTNET_VALIDATION_ENABLED" == "true" ]]; then
           CHECK_FIRELY_TERMINAL_VERSION=$(fhir -v | tr '\n' ' ') # Print everything in a single line
           echo "FIRELY_TERMINAL_VERSION: $CHECK_FIRELY_TERMINAL_VERSION"
         fi
@@ -155,8 +172,8 @@ runs:
     # Simplifier Login
     - name: Simplifier login
       run: |
-        if $INPUT_DOTNET_VALIDATION_ENABLED; then
-          fhir login email=$INPUT_SIMPLIFIER_USERNAME password=$INPUT_SIMPLIFIER_PASSWORD
+        if [[ "$INPUT_DOTNET_VALIDATION_ENABLED" == "true" ]]; then
+          fhir login "email=$INPUT_SIMPLIFIER_USERNAME" "password=$INPUT_SIMPLIFIER_PASSWORD"
         fi
       shell: bash
       env:
@@ -181,7 +198,7 @@ runs:
     # Determine FHIR version source and dependency handling strategy
     - name: Detect FHIR version and determine dependency source
       run: |
-        if $INPUT_DOTNET_VALIDATION_ENABLED || $INPUT_JAVA_VALIDATION_ENABLED; then
+        if [[ "$INPUT_DOTNET_VALIDATION_ENABLED" == "true" ]] || [[ "$INPUT_JAVA_VALIDATION_ENABLED" == "true" ]]; then
           
           # Check which files are available
           packageJsonExists=false
@@ -196,7 +213,7 @@ runs:
           useSushiConfig=false
           needSushiConversion=false
           
-          if $INPUT_SUSHI_USE_CONFIG_DEPENDENCIES; then
+          if [[ "$INPUT_SUSHI_USE_CONFIG_DEPENDENCIES" == "true" ]]; then
             # Explicitly configured to use SUSHI config as source-of-truth for dependencies
             if [ "$sushiConfigExists" = true ]; then
               useSushiConfig=true
@@ -215,7 +232,7 @@ runs:
             usePackageJson=true
             needSushiConversion=false
             echo "Strategy: Using existing package.json"
-          elif $INPUT_SUSHI_ENABLED && [ "$sushiConfigExists" = true ]; then
+          elif [[ "$INPUT_SUSHI_ENABLED" == "true" ]] && [ "$sushiConfigExists" = true ]; then
             # Auto-convert sushi-config.yaml to package.json (smart detection)
             useSushiConfig=true
  
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, unpinned-uses, prior-fix

**Notes:**

I fixed every finding in action.yml. Nothing was run, so these changes are untested.

- **Boolean inputs:** every `if $INPUT_X` (and the `elif`, `&&` and `||` forms) is now `[[ "$X" == "true" ]]`, so an input's value is never run as a command.
- **Single values now quoted:** `fhir login`, the Firely.Terminal `--version`, `fsh-sushi@$SUSHI_VERSION`, `chown $USER`, `rm -rf $fhirCacheLocation` and `-version $FHIR_VERSION`.
- **List inputs:** SUSHI_OPTIONS, JAVA_VALIDATION_OPTIONS, PATH_TO_CONFORMANCE_RESOURCES, PATH_TO_EXAMPLES and the IG dependency list are each assigned unquoted into a bash array and passed as `"${arr[@]}"`. This splits on whitespace and expands wildcards exactly as upstream's unquoted use did. In the java calls only the file pattern is left unquoted (`"$GITHUB_WORKSPACE/$p"*.xml`), so the wildcard still matches files.
- **Quality Control step:** the `fhir check` arguments are now a bash array. PATH_TO_QUALITY_CONTROL_RULES is optional, so it is passed as `${VAR:+"$VAR"}` and drops out when empty. EXPECTED_FAILS is checked with `printf '%s\n' ... | grep -w`.
- **Java validator download:** I removed the `eval echo`. The `$JAVA_VALIDATOR_VERSION` (or `${JAVA_VALIDATOR_VERSION}`) placeholder in the download URL is now replaced by plain text substitution, and wget gets the URL quoted. A URL that relies on any other shell expansion will no longer be expanded.
- **Cache key step:** the path and key values have newlines stripped (`printf '%s' | tr -d '\n\r'`) before they go to $GITHUB_OUTPUT. I added `|| true` to the two command captures because upstream ran them inside `echo`, so a failure there did not stop the step before either.
- **Pinned action:** `actions/upload-artifact@v7` is now pinned to `cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7`.
- **Previous harden:** its changes to the same steps are re-applied as part of the above.

### Iteration 2

**Fixes applied:** github-env-injection

**Notes:**

In action.yml 'Detect FHIR version and determine dependency source', fhirVersion is now sanitized via safeFhirVersion=$(printf '%s' "$fhirVersion" | tr -d '\n\r') before writing FHIR_VERSION to $GITHUB_ENV. Other GITHUB_ENV/OUTPUT writes are booleans, fixed values, or already sanitized; $REPORT was not traced but appears to be a fixed path.

