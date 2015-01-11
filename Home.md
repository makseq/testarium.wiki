# What is Testarium?
Testarium is a research tool to perform experiments and store results as in the repository (git or mercurial). It implements scientific template of experiments and uses numpy, colorama, flask, d3, jquery-ui and angular to provide powerful shell and beautiful presentation of your experimental data and scores.

It can be helpful for science researchers and their bosses to monitor the work progress and to optimize parameters.

# Setup
$ pip install testarium

# Quick start
_project/config/config.json_
`{`
	`"my.param" : 0.5`
`}`

_project/example.py_
`import testarium`
`import random, json`

`@testarium.experiment.set_run`
`def MyRun(cfg):`
	`# read commit config file `
	`c = json.loads(open(cfg, 'r').read())`
	`# get commit directory to store experimental data`
	`dir = c['testarium.commitDirectory'] `
	
	`# read some param from config`
	`p = c['my.param'] `
	
	`# open file and write some data`
	`data = open(dir + '/data.dat', 'w')`
	`data.write(str(random.random() * p)) `
	`return 0`

`@testarium.experiment.set_score`
`def MyScore(commit_dir):`
	`# read experiment data `
	`data = float(open(commit_dir + '/data.dat').read())`
	`# prepare description about the experiment`
	`desc = { 'score': data * 2.0 }`
	`return desc`

`if __name__ == '__main__':`
	`testarium.testarium.best_score_is_max()`
	`testarium.main()`

# Run
$ python example.py run
t> New commit: 20141220.162326
t> 20141220.162326 > branch: default > score: 1.06 > time: 0.0