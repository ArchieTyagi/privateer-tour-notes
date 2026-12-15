# Read your results

pvtr run is like an inspector. it checks your repo against a checklist.
when you run it, it checks each rule and tells you which ones passed and which ones failed.

each line starts with a word:

[INFO] = passed, the rule is met
Example: "Repository is public"  your repo is public, so the rule passed.

[ERROR] = failed, the rule is NOT met
Example: "No security contact found"  your repo has no SECURITY.md, so the rule failed.
(if pvtr can't figure out the answer at all, called Unknown, it also shows ERROR.)

[WARN] = needs review, pvtr can't decide by itself, so a human has to check it manually
Example: "Manual review required"  pvtr found something it can't judge for sure, so you look at it yourself.

Not Applicable = nothing is printed. the rule doesn't apply to your chosen level (like maturity-1), so pvtr skips showing it.