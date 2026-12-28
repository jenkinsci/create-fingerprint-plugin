# Fingerprint Plugin
The Jenkins Fingerprint Plugin allows users to generate fingerprints during a build instead of waiting for the build to complete.

This is particularly useful when files are generated before the end of a build and other Jenkins jobs need to use those files while the upstream build is still running.

## Why use this plugin?
Jenkins uses fingerprints to track files across different builds and projects. Fingerprints help identify which build originally produced a file and which other builds have used it.

Normally, fingerprints may be recorded as part of the build-recording process. However, this can create problems in workflows where downstream jobs are triggered before the upstream build finishes.

The Fingerprint Plugin addresses this by allowing fingerprints to be generated earlier in the build process.

## Use case: Integration with the Join Plugin
Consider an upstream Jenkins job that:
1. Builds an application.
2. Generates an artifact such as **application.jar**.
3. Triggers one or more downstream jobs using the Join Plugin.
4. Continues executing other build steps.

If a downstream job uses the generated artifact before the upstream build finishes, fingerprint ownership may not be associated with the intended upstream build.

By adding the **Fingerprint files** build step after generating the artifact and before triggering downstream jobs, the fingerprint can be recorded earlier.

This helps Jenkins associate the artifact with the correct upstream build.

## Installation
The plugin can be installed through the Jenkins Plugin Manager:
1. Open **Manage Jenkins**.
2. Select **Plugins**.
3. Navigate to the **Available plugins** section.
4. Search for **Fingerprint**.
5. Select the Fingerprint Plugin and install it.

For more information, visit the [Fingerprint Plugin page](https://plugins.jenkins.io/create-fingerprint/).

## Configuration
The plugin provides a build step named **Fingerprint files**.

To configure it:
1. Open your Jenkins Freestyle project.
2. Select **Configure**.
3. Navigate to the **Build Steps** section.
4. Select **Add build step**.
5. Choose **Fingerprint files**.
6. Enter the files or file pattern you want to fingerprint in the **Files to fingerprint** field.
7. Save the configuration.

## Configuring file patterns
The `Files to fingerprint` field accepts file patterns following the include-pattern syntax of Apache Ant FileSet.

Patterns are evaluated relative to the Jenkins workspace.

Examples:

| Pattern | Description |
|---|---|
| `target/application.jar` | Fingerprints a specific file. |
| `target/*.jar` | Matches JAR files directly inside the target directory. |
| `**/*.jar` | Matches JAR files in the workspace and its subdirectories. |
| `target/*.jar, target/*.war` | Matches multiple patterns. |

For more information about supported patterns, see the [Apache Ant FileSet documentation](https://ant.apache.org/manual/Types/fileset.html)

## How it works
The plugin implements a Jenkins build step using the `CreateFingerprint` class.

During execution, it delegates fingerprint creation to Jenkins' built-in `Fingerprinter` implementation.

The configured targets are passed to the Fingerprinter, which performs the fingerprinting operation during the build.

This allows fingerprints to be created at the configured point in the build sequence rather than waiting until the build finishes.

## Compatibility
The project is currently configured to build against Jenkins 2.361.4.

## Changelog

### Version 1.0 - November 18, 2011

- Initial version.

## License
The Fingerprint Plugin is licensed under the MIT License.

Copyright 2011-2012 Marc Sanfacon.

Author: Marc Sanfacon (marc.sanfacon@gmail.com)

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and the permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.