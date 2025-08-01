# SLURM Job Management

This guide covers the SLURM (Simple Linux Utility for Resource Management) batch system used on UCT HPC for job scheduling and resource management.

## Understanding SLURM

SLURM is the job scheduler that manages computational resources on the UCT HPC cluster. It ensures fair sharing of resources among users and handles job queuing, execution, and monitoring.

### Key Concepts

- **Job**: A computational task submitted to the cluster
- **Partition**: A group of compute nodes with similar characteristics
- **Node**: A physical computer in the cluster
- **Task**: A process that can be part of a job
- **Resource**: CPU cores, memory, time allocation, etc.

## Job Submission Basics

### Basic SLURM Script Structure

Every SLURM job script follows this general structure:

```bash
#!/bin/bash
# SLURM directives (lines starting with #SBATCH)
#SBATCH --directive=value

# Environment setup
module load software/package

# Your commands
echo "Job started"
your_program
echo "Job completed"
```

### Essential SLURM Directives

#### Resource Allocation
```bash
# Job name (appears in queue listings)
#SBATCH --job-name=my_job

# Account/department
#SBATCH --account=physics

# Partition (queue)
#SBATCH --partition=ada

# Number of nodes
#SBATCH --nodes=1

# Tasks per node (usually 1 for single-node jobs)
#SBATCH --ntasks=1

# CPU cores per task
#SBATCH --cpus-per-task=8

# Memory allocation
#SBATCH --mem=16G
# OR memory per CPU
#SBATCH --mem-per-cpu=2G

# Maximum runtime
#SBATCH --time=24:00:00
```

#### Notification Settings
```bash
# Email address for notifications
#SBATCH --mail-user=your_email@uct.ac.za

# When to send emails
#SBATCH --mail-type=BEGIN,END,FAIL
# Options: BEGIN, END, FAIL, ALL, NONE
```

#### Output and Error Files
```bash
# Standard output file
#SBATCH --output=job_%j.out

# Standard error file  
#SBATCH --error=job_%j.err

# Combined output and error
#SBATCH --output=job_%j.log
```

## Time Format Specifications

SLURM accepts various time formats:

```bash
# Minutes only
#SBATCH --time=30        # 30 minutes

# Hours and minutes  
#SBATCH --time=2:30      # 2 hours, 30 minutes

# Hours, minutes, and seconds
#SBATCH --time=2:30:45   # 2 hours, 30 minutes, 45 seconds

# Days and hours
#SBATCH --time=1-12      # 1 day, 12 hours

# Full format
#SBATCH --time=1-12:30:45  # 1 day, 12 hours, 30 minutes, 45 seconds
```

## Job Submission Commands

### Submit a Job
```bash
# Submit job script
sbatch job_script.sh

# Submit with additional options
sbatch --time=2:00:00 --cpus-per-task=4 job_script.sh

# Submit interactive job
salloc --time=1:00:00 --cpus-per-task=2

# Submit with immediate execution (if resources available)
sbatch --immediate job_script.sh
```

### Job Monitoring Commands

```bash
# View job queue
squeue

# View your jobs only
squeue -u your_username

# View specific job
squeue -j job_id

# Detailed job information
scontrol show job job_id

# Job accounting information
sacct -j job_id

# Real-time resource usage (while job is running)
sstat -j job_id
```

### Job Control Commands

```bash
# Cancel a job
scancel job_id

# Cancel all your jobs
scancel -u your_username

# Hold a job (prevent it from starting)
scontrol hold job_id

# Release a held job
scontrol release job_id

# Modify a pending job
scontrol update jobid=job_id timelimit=2:00:00
```

## Interactive Jobs

For debugging or interactive work:

```bash
sintx # with all normal SBATCH options
```

## Environment Variables in Jobs

SLURM sets many useful environment variables:

```bash
# In your job script
echo "Job ID: $SLURM_JOB_ID"
echo "Job name: $SLURM_JOB_NAME"
echo "Node list: $SLURM_JOB_NODELIST"
echo "CPUs per task: $SLURM_CPUS_PER_TASK"
echo "Memory per node: $SLURM_MEM_PER_NODE"
echo "Array task ID: $SLURM_ARRAY_TASK_ID"
echo "Working directory: $SLURM_SUBMIT_DIR"
```

## Job Dependencies

Run jobs in sequence or based on conditions:

```bash
# Job B runs after Job A completes successfully
job_a=$(sbatch job_a.sh | awk '{print $4}')
sbatch --dependency=afterok:$job_a job_b.sh

# Job C runs after both A and B complete
sbatch --dependency=afterok:$job_a:$job_b job_c.sh

# Job D runs after A completes (regardless of success/failure)
sbatch --dependency=after:$job_a job_d.sh
```

## Example Job Scripts

### Simple Sequential Job
```bash
#!/bin/bash
#SBATCH --job-name=simple_job
#SBATCH --account=physics
#SBATCH --partition=ada
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --mem=4G
#SBATCH --time=1:00:00
#SBATCH --mail-user=your_email@uct.ac.za
#SBATCH --mail-type=END,FAIL

echo "Job started at $(date)"
echo "Running on $(hostname)"

# Your computations here
python my_script.py

echo "Job completed at $(date)"
```

### Parallel Job with OpenMP
```bash
#!/bin/bash
#SBATCH --job-name=parallel_job
#SBATCH --account=physics
#SBATCH --partition=ada
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
#SBATCH --mem=32G
#SBATCH --time=6:00:00

# Set OpenMP thread count
export OMP_NUM_THREADS=$SLURM_CPUS_PER_TASK

echo "Using $OMP_NUM_THREADS threads"

# Run parallel program
./my_parallel_program
```

## Troubleshooting Common Issues

### Job Pending for Long Time
```bash
# Check why job is pending
squeue -j job_id --start

# Check partition availability
sinfo -p partition_name

# Consider requesting fewer resources
```

### Job Killed Due to Memory
```bash
# Check memory usage in completed job
sacct -j job_id --format=JobID,MaxRSS,ReqMem

# Request more memory in next submission
#SBATCH --mem=32G
```

### Job Timeout
```bash
# Check how long job actually ran
sacct -j job_id --format=JobID,Elapsed,Timelimit

# Request more time or optimize code
#SBATCH --time=48:00:00
```

### File Permission Errors
```bash
# Make script executable
chmod +x job_script.sh

# Check file ownership
ls -la job_script.sh
```

---

← Back to [[Home]] | Next: [[Command Reference]] →
