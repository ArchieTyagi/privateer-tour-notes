# Privateer friction log

Things that confused me or slowed me down while learning Privateer, first as a user and then as a plugin author.

- Who: Archi Tyagi (ArchieTyagi)
- When: December 2026
- Setup: macOS, pvtr built from main, github-repo plugin from grc.store

## Scenario 1: as a new user, run a plugin and read the results (Dec 9 to 10)

ENTRY 1: pvtr --help didn't say how to get started
What happened: the help listed commands, but not the order a new user needs (install, init, validate, run)
Status: fixed in my PR pvtr #438 (merged)

ENTRY 2: the plugin name in example-config.yml didn't match after pvtr install
What happened: after pvtr install openssf/github-repo, the example config's plugin: github-repo doesn't match the installed name
Status: tracked in pvtr-github-repo-scanner #552, my PR #557 adds a comment listing the name for all three install paths (pvtr install, --local, Docker)

ENTRY 3: warnings that looked like failures
What happened: a successful plugin install printed 4 catalog warnings that looked like failures, and the run summary said 25 warnings when most were just Not Applicable
Status: I reported both, privateer-sdk #410 (install) and #435 (summary), both fixed in privateer-sdk #464

ENTRY 4: reading the results wasn't obvious
What happened: INFO, WARN and ERROR in the output map to Passed, Needs Review and Failed or Unknown, Not Applicable isn't printed, and the summary counts controls, not requirements
Status: I started a lesson on it, see read-your-results.md

## Scenario 2: as a new plugin author, generate, run and check a plugin (Dec 15)

I generated a plugin from my own Gemara control catalog, implemented one step, built it, installed it with pvtr install --local, ran it, and checked its log with cue vet.

ENTRY 5: plugin-generator-templates has no README
What happened: only README.md.tmpl, which is the README the generated plugin gets, so it's not clear how to use the repo
Status: not reported

ENTRY 6: pvtr --help "Get started" only covers running plugins
What happened: nothing points to pvtr generate-plugin for someone who wants to build one
Status: not reported

ENTRY 7: generate-plugin --source-path doesn't say what file it wants
What happened: the help says "the source file", but it needs a Gemara control catalog. I found that out from pvtr's e2e test
Status: not reported

ENTRY 8: pvtr's e2e test catalog isn't valid Gemara
What happened: test/e2e/testdata/catalog.yaml says gemara-version v1.0.0 but fails cue vet on v1.0.0 and v1.6.0, because it uses family instead of group and has no groups. generate-plugin still accepts it
Status: not reported yet, I want to check it on the latest main first

ENTRY 9: pvtr init writes targets:, the plugin template writes services:
Status: already reported in plugin-generator-templates #69

ENTRY 10: make build prints "fatal: not a git repository"
What happened: a newly generated plugin isn't a git repo, so the Makefile's git call prints "fatal", but the build works (exit code 0)
Status: not reported, small

ENTRY 11: TESTING.md assumes VS Code
Status: not reported, small

ENTRY 12: the overall result was Passed when only 1 of 4 controls ran
What happened: 1 control Passed and 3 were Not Run, and the log's top result said Passed. A newcomer could read that as "everything passed"
Status: not reported, it may be intended

ENTRY 13: the results aren't a plain Gemara log
What happened: the default output is Privateer's wrapper, and output: gemara writes a YAML list of logs, so cue vet fails on both until you take one log out
Status: not reported

ENTRY 14: generated plugins write logs that fail cue vet
What happened: main.go.tmpl sets PluginUri to "github.com/..." without https://, so author.uri fails Gemara's pattern. With https:// added, the log passed cue vet against v1.5.0
Status: reported in plugin-generator-templates #74

ENTRY 15: a run where everything passes prints nothing
What happened: example-config.yml says loglevel "default: info", but the real default is error (sdk config/config.go line 110), so [INFO] passes and even the summary line are hidden. I thought my plugin did not run until I added -l info
Status: reported in plugin-generator-templates #00

ENTRY 16: plain pvtr run in a new plugin folder says no plugins were requested
What happened: without -c, pvtr only looks for config.yml (here and in ~/.privateer), but the generator names the file example-config.yml. When no file is found, pvtr hides that and says no plugins were requested in config "", which sends you to fix your targets instead of your file name
Status: not reported

ENTRY 15: a run where everything passes prints nothing
What happened: example-config.yml says loglevel "default: info", but the real default is error (sdk config/config.go line 110), so [INFO] passes and even the summary line are hidden. I thought my plugin did not run until I added -l info
Status: reported in plugin-generator-templates #75

ENTRY 16: plain pvtr run in a new plugin folder says no plugins were requested
What happened: without -c, pvtr only looks for config.yml (here and in ~/.privateer), but the generator names the file example-config.yml. When no file is found, pvtr hides that and says no plugins were requested in config "", which sends you to fix your targets instead of your file name
Status: not reported

## Ranked by severity

- High: entry 14 (every generated plugin writes invalid Gemara logs), entry 2 (a new user's first run fails), entry 3 (wrong counts in the summary, now fixed)
- Medium: entries 15, 12, 13, 7 and 8 (they mislead or block a new plugin author)
- Low: entries 1, 4, 5, 6, 9, 10, 11 and 16 (small, or already fixed or reported)
