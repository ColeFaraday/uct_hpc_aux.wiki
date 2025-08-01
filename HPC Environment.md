# HPC Environment Overview

Understanding the UCT HPC cluster architecture and environment is essential for effective usage.

## Cluster Architecture

### Head Node (Login Node)
The head node (`hex.uct.ac.za`) is your entry point to the cluster:

- **Purpose**: File management, job submission, and light editing tasks
- **Hostname**: `hex.uct.ac.za`
- **Specifications**: Shared among all users
- **Important**: Never run computational tasks directly on the head node

**What you can do on the head node:**
- Edit files with text editors (`nano`, `vim`), so long as they are not too large
- Manage files and directories
- Submit jobs to the queue
- Monitor job status
- Transfer files to/from the cluster

**What you should NOT do on the head node:**
- Run computationally intensive programs
- Execute parallel processing tasks
- Perform long-running operations
- Induce any meaningful load

### Worker Nodes (Compute Nodes)
Worker nodes are where your computational jobs actually run:

- **Access**: Only through the SLURM job scheduler
- **Resources**: Vary by node type (CPU cores, RAM, GPUs)
- **Isolation**: Your job runs independently of other users' jobs

## Storage Systems

### Home Directory (`/home/username/`)
- **Quota**: 20GB per user
- **Purpose**: Personal files, scripts, configuration
- **Backup**: Yes, backed up regularly
- **Access**: Available from all nodes
- **Path**: `/home/your_student_number/`

**Best practices for home directory:**
- Store scripts and configuration files
- Keep source code and small datasets
- Avoid large temporary files

### Scratch Directory (`/scratch/username/`)
- **Quota**: 100GB (expandable to 500GB on request)
- **Purpose**: Temporary data, large datasets, job outputs
- **Backup**: No backup - data may be purged
- **Access**: Available from all nodes
- **Path**: `/scratch/your_student_number/`

**Best practices for scratch directory:**
- Store large datasets and intermediate results
- Use for job input/output files
- Regularly backup important results to your local machine
- Clean up old files to avoid quota issues

### Checking Storage Usage

```bash
# Check disk usage in current directory
du -sh .

# Check your quotas
quota -u

# Check overall filesystem usage
df -h

# Find large files
find . -type f -size +100M -ls
```

## Software Environment

### Module System
UCT HPC uses environment modules to manage software:

```bash
# List available modules
module avail

# Load a specific module
module load software/mathematica-14.0

# List currently loaded modules
module list

# Unload a module
module unload software/mathematica-14.0

# Unload all modules
module purge
```

### Common Software Modules
- `software/mathematica-14.0`: Mathematica computational software
- `languages/python-3.x`: Python interpreters
- `compilers/gcc`: GNU Compiler Collection
- `libraries/openmpi`: Message Passing Interface

## Job Scheduling with SLURM

### Understanding SLURM
SLURM (Simple Linux Utility for Resource Management) manages job scheduling:

- **Fair sharing**: Resources distributed equitably among users
- **Queuing**: Jobs wait in queue until resources are available
- **Prioritization**: Based on factors like wait time and resource requirements

### Job States
- **PENDING (PD)**: Job is waiting for resources
- **RUNNING (R)**: Job is currently executing
- **COMPLETED (CD)**: Job finished successfully
- **FAILED (F)**: Job terminated due to error
- **CANCELLED (CA)**: Job was cancelled by user or system

### Basic SLURM Commands
```bash
# Submit a job
sbatch script.sh

# Check job queue
squeue

# Check your jobs specifically
squeue -u your_username

# Cancel a job
scancel job_id

# Get job information
scontrol show job job_id

# Check node information
sinfo
```

## Network and Connectivity

### Internal Network
- Compute nodes can communicate with each other
- All nodes share the same filesystems
- Internet access available for software downloads

### External Access
- SSH access only through head node
- File transfer via `scp`, `rsync`, or `sftp`
- Web-based interfaces not typically available

## Resource Limits

### Per-User Limits
- **Running jobs**: Limited number of simultaneous jobs
- **CPU hours**: Monthly allocation varies by account type
- **Storage**: As described in storage section

### Per-Job Limits
- **Wall time**: Maximum 7 days for most partitions
- **Memory**: Varies by node type
- **CPU cores**: Up to 40 cores per node on ada partition

## Best Practices for Environment Usage

### Efficient Resource Usage
1. **Right-size your jobs**: Don't request more resources than needed
2. **Use appropriate partitions**: Match your needs to available resources
3. **Monitor resource consumption**: Check if your jobs use allocated resources

### Data Management
1. **Organize your files**: Use clear directory structures
2. **Regular cleanup**: Remove old temporary files
3. **Backup important data**: Don't rely solely on cluster storage

### Collaborative Usage
1. **Be considerate**: Don't monopolize resources
2. **Follow policies**: Adhere to cluster usage guidelines
3. **Report issues**: Contact support for persistent problems

## Environment Variables

Useful environment variables on the cluster:

```bash
# Your username
echo $USER

# Your home directory
echo $HOME

# Scratch directory (if set up)
echo $SCRATCH

# Number of CPU cores allocated to your job
echo $SLURM_CPUS_PER_TASK

# Job ID
echo $SLURM_JOB_ID
```

## Next Steps

Now that you understand the HPC environment:

1. **Learn job management**: See [[SLURM Job Management]] for detailed job submission
2. **Explore software**: Check [[Mathematica on HPC]] if using Mathematica
3. **Review commands**: Reference [[Command Reference]] for daily operations

---

← Back to [[Home]] | Next: [[SLURM Job Management]] →
