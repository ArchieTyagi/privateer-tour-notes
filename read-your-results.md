# Read your results

pvtr run is like an inspector. it checks your repo against a checklist and tells you which rules passed and which failed.

## first: turn on info logs

by default pvtr only prints failures. passes and warnings are hidden, because the default loglevel is `error` (the example config says `default: info`, but that comment is wrong). so if everything passes, you just see a blank screen. that happened to me.

run it like this:

```
pvtr run -c example-config.yml -l info
```

## each line

each line has a time, a level tag, the requirement id, and a message. a real one from my plugin:

```
2026-12-16T20:10:47.335+0530 [INFO]  GEMARA.CTL02.AR01: every .oasdiff-allow entry has a comment above it (this step does not run breaking-check itself)
```

the level tag tells you the result:

- `[INFO]` = passed, the rule is met
- `[WARN]` = needs review, pvtr can't decide by itself, so a human has to check it
- `[ERROR]` = failed, the rule is NOT met. if pvtr can't figure out the answer at all (Unknown), it also shows ERROR
- nothing printed = Not Applicable or Not Run. Not Applicable means the rule doesn't apply to your chosen level (like maturity-1). Not Run means the plugin has no step for that rule yet

## the summary line

```
> myservice1_GEMARA.ONBOARDING.CTL: 1 Passed, 0 Warnings, 0 Failed, 0 Not Applicable, 4 Possible
```

Possible = how many controls the catalog has. here 1 + 0 + 0 + 0 = 1, but there are 4. the other 3 (CTL01, CTL03, CTL04) were Not Run, because my plugin only has a step for CTL02. the screen never names them, you only find them by doing the math.

## check the results file

the file has every rule, including the ones the screen skips:

```
grep -n "entry-id\|result:" evaluation_results/myservice1/myservice1.yaml
```

if a rule showed nothing on screen, this is where you see if it was Not Applicable or Not Run.

(checked against privateer-sdk v1.37.0, pluginkit/evaluation_suite.go lines 105-116 and 138)
