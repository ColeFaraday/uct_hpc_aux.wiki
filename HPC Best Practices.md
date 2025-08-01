# HPC Best Practices

Guidelines for efficient, responsible, and effective use of the UCT HPC cluster.

## Resource Management

### Requesting Appropriate Resources

**CPU Allocation**
- Only request the number of cores your application can effectively use
- Test with smaller core counts first
- Monitor actual CPU utilization with `htop` or `top` (requires `sintx -w SERVERNAME` into the server where your job is running)
- A common issue is thinking that the code runs in parallel but it really doesn't

```bash
# Example: Start small and scale up
#SBATCH --cpus-per-task=2    # Initial test
#SBATCH --cpus-per-task=8    # If parallel scaling is good
#SBATCH --cpus-per-task=16   # Only if justified by testing
```

#### Dependency Chains for Workflows

Dependencies allow you to run something only after something else finishes

```bash
# Submit dependent jobs efficiently
job1=$(sbatch preprocessing.sh | awk '{print $4}')
job2=$(sbatch --dependency=afterok:$job1 analysis.sh | awk '{print $4}')
sbatch --dependency=afterok:$job2 postprocessing.sh
```

---

← Back to [[Home]]
