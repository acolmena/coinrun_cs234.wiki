# Experiments

# Running Experiments
Under a Docker container, we can run baseline experiments with the following command: 
`mpiexec -np 2 python -m coinrun.train_agent \
  --run-id baseline_short \
  --test \
  --num-envs 8 \
  --num-levels 64 \
  --set-seed 1 \
  --l2 0.0 \
  --total-timesteps 102400`

* We can run the grokking experiment with the following command: 
`mpiexec -np 2 python -m coinrun.train_agent \`
  `--run-id grok_short \`
  `--grok \`
  `--num-envs 8 \`
  `--num-levels 64 \`
  `--set-seed 1 \`
  `--total-timesteps 102400`