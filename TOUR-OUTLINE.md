# Tour of Privateer: my outline

one idea per step, like Tour of Go. each step has a command, what you should see, and what to do if you don't.
I wrote this from my own runs. the entry numbers point to FRICTION-LOG.md, so each step fixes something that actually confused me.

## part 1: run a plugin (new user)

1. what pvtr is: an inspector that checks your repo against a checklist
2. install pvtr and check your setup with `pvtr doctor`
3. find and install a plugin: `pvtr list --installable`, then `pvtr install`
4. make your config with `pvtr init`: what targets, policy and vars mean (entry 9: `targets` vs `services`)
5. check it before running: `pvtr config validate`
6. run it: `pvtr run -c <file> -l info` (entries 15 and 16)
7. read your results: done, see read-your-results.md
8. get a real Gemara log: `output: gemara`, then check it with `cue vet` (entry 13)

## part 2: write your own plugin (new plugin author)

9. start from a control catalog: what a control and an assessment requirement are
10. generate a plugin: `pvtr generate-plugin -p <catalog>` and the files you get
11. where steps live: `evaluation_plans/`, one requirement mapped to its steps
12. write one step: return a result, a message and a confidence level
13. ask the user for input: `vars` and `RequiredVars`
14. build it, `pvtr install --local`, and run it
15. check your plugin's log with `cue vet` (entry 14)

## status

- step 7 is written (read-your-results.md)
- most steps come from my own runs. pvtr doctor, list --installable and config validate are the ones I still need to try before writing those steps
