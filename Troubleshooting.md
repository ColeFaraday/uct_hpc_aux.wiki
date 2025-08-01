# Troubleshooting

Common issues encountered on the UCT HPC cluster and their solutions.

## Job-Related Issues

### Jobs Stuck in Pending State

#### Symptoms
- Job remains in `PENDING` (PD) state for extended periods
- `squeue` shows job waiting in queue

#### Diagnosis
```bash
# Check why job is pending
squeue -j job_id --start

# Check partition availability
sinfo -p partition_name

# View detailed job information
scontrol show job job_id
```

#### Common Causes and Solutions

**Resource Unavailability**
- **Cause**: Requesting more resources than available
- **Solution**: Reduce resource requirements or wait for nodes to become free

**Account/Partition Issues**
- **Cause**: Wrong account or partition specified
- **Solution**: Check available partitions and correct account
```bash
# Check your default account
sacctmgr show user $USER

# List available partitions
sinfo
```

**Time Limit Issues**
- **Cause**: Requesting more time than partition allows
- **Solution**: Reduce time request or use different partition

### Jobs Terminated Unexpectedly

#### Memory Issues

**Symptoms**: Job killed with "Out of Memory" error

**Diagnosis**:
```bash
# Check memory usage of completed job
sacct -j job_id --format=JobID,MaxRSS,ReqMem,State

# Check node memory specifications
scontrol show node node_name
```

**Solutions**:
- Increase memory request: `#SBATCH --mem=32G`
- Use memory-per-CPU: `#SBATCH --mem-per-cpu=4G`
- Optimize code to use less memory
- Use `bigmem` partition for high-memory jobs

#### Time Limit Exceeded

**Symptoms**: Job cancelled due to time limit

**Diagnosis**:
```bash
# Check actual runtime vs. limit
sacct -j job_id --format=JobID,Elapsed,Timelimit,State
```

**Solutions**:
- Increase time limit: `#SBATCH --time=48:00:00`
- Optimize code for better performance
- Implement checkpointing for long jobs
- Break large jobs into smaller chunks

### Permission and Access Issues

#### SSH Connection Problems

**Symptoms**: Cannot connect to HPC

**Common Causes**:
1. **VPN not connected**
   - Solution: Connect to UCT VPN first
   ```bash
   # Check VPN status (varies by client)
   # Ensure vpn.uct.ac.za is connected
   ```

2. **Wrong credentials**
   - Solution: Verify student number and password
   - Try password reset through UCT systems

3. **Account locked/expired**
   - Solution: Contact UCT IT support

#### File Permission Errors

**Symptoms**: Cannot read/write/execute files

**Diagnosis**:
```bash
# Check file permissions
ls -la problematic_file

# Check directory permissions
ls -ld directory_name
```

**Solutions**:
```bash
# Make file executable
chmod +x script.sh

# Fix common permission patterns
chmod 644 data_file.txt      # rw-r--r--
chmod 755 script.sh          # rwxr-xr-x
chmod 700 private_dir/       # rwx------

# Fix ownership (if you own the file)
chown $USER:$USER filename
```

## Mathematica-Specific Issues

### Kernel Startup Failures

#### "Failed to start kernels" Error

**Symptoms**:
```
LaunchKernels::nolaunch: Failed to start kernels.
```

**Diagnosis**:
```mathematica
(* Check license availability *)
Print["Process licenses available: ", 
  $MaxLicenseProcesses - $LicenseProcesses];
Print["Subprocess licenses available: ", 
  $MaxLicenseSubprocesses - $LicenseSubprocesses];
```

**Solutions**:

1. **Wait between jobs**
   - Wait 20-30 minutes between job submissions
   - Previous kernels may not have been properly released

2. **Check for old job files**
   ```bash
   # Try to move old SLURM output files
   mv slurm* old_slurm/
   # If this fails, wait before submitting next job
   ```

3. **Reduce parallel kernels**
   ```mathematica
   (* Use fewer kernels *)
   Unprotect[$ProcessorCount];
   $ProcessorCount = 2;  (* Instead of 8 *)
   ```

4. **Check subprocess availability**
   - UCT has 120 subprocess licenses
   - Other users may be consuming subprocess licenses

#### License Server Authentication

**Symptoms**: "Cannot find a valid password" errors

**Diagnosis**: This typically indicates MathLM license server issues

**Solutions**:
- This is usually a system-level problem
- Contact UCT HPC support
- Wait for system administrators to resolve
- Try again during off-peak hours

### Parallel Processing Issues

#### Kernels Not Utilizing All CPUs

**Diagnosis**:
```bash
# Access the compute node your job is running on
sintx -w node_name

# Check CPU usage
htop
# Or
top
```

**Solutions**:
1. **Match SLURM and Mathematica settings**
   ```bash
   # In SLURM script
   #SBATCH --cpus-per-task=8
   ```
   ```mathematica
   (* In Mathematica script *)
   $ProcessorCount = 8;  (* Must match *)
   ```

2. **Verify kernel distribution**
   ```mathematica
   (* Check where kernels are running *)
   ParallelEvaluate[{$MachineName, $ProcessID}]
   ```

3. **Use appropriate parallel functions**
   ```mathematica
   (* Good for large computations *)
   ParallelTable[computation[i], {i, 1, 1000}]
   
   (* Not ideal for small tasks *)
   ParallelMap[simpleFunction, smallList]
   ```

## Storage and Data Issues

### Quota Exceeded Errors

#### Symptoms
- Cannot create new files
- Jobs fail with disk space errors
- "Disk quota exceeded" messages

#### Diagnosis
```bash
# Check your quotas
quota -u

# Check disk usage
du -sh /home/$USER/
du -sh /scratch/$USER/

# Find large files
find /scratch/$USER/ -type f -size +100M -ls | sort -k7 -rn
```

Sometimes large output can lead to the slurm output files being very large in the home directory.

#### Solutions

1. **Clean up unnecessary files**
   ```bash
   # Remove old temporary files
   find /scratch/$USER/ -name "*.tmp" -mtime +7 -delete
   
   # Remove old log files
   find /scratch/$USER/ -name "*.log" -mtime +30 -delete
   
   # Clean up old SLURM output files
   find . -name "slurm-*.out" -mtime +14 -delete
   ```

2. **Compress large files**
   ```bash
   # Compress large text files
   gzip large_file.txt
   
   # Archive old projects
   tar -czf old_project.tar.gz old_project/
   rm -rf old_project/
   ```

3. **Move data to appropriate storage**
   ```bash
   # Move large datasets to scratch
   mv /home/$USER/large_dataset/ /scratch/$USER/
   
   # Create symbolic link if needed
   ln -s /scratch/$USER/large_dataset/ /home/$USER/large_dataset
   ```

### File Transfer Problems

#### Slow Transfer Speeds

**Diagnosis**: Monitor transfer progress and speed

**Solutions**:
1. **Use compression**
   ```bash
   rsync -avhPz local_data/ username@hex.uct.ac.za:/scratch/username/
   ```

2. **Transfer during off-peak hours**
   - Early morning or late evening typically have less network congestion

#### Interrupted Transfers

**Solutions**:
```bash
# Resume with rsync (recommended)
rsync -avhP --partial source/ destination/

# For very large files, use checksum verification. Significantly slows down rsync
rsync -avhP --partial --checksum source/ destination/
```

## Performance Issues

### Slow Job Execution

#### CPU Underutilization

**Diagnosis**:
```bash
# Check CPU usage on compute node
sintx -w node_name
htop
```

**Solutions**:
1. **Ensure parallel code is properly configured**
2. **Check if code is actually parallelizable**
3. **Verify resource allocation matches code requirements**

#### Memory Bottlenecks

**Diagnosis**:
```bash
# Monitor memory usage
free -h

# Check swap usage
swapon -s
```

`qstat` also shows the memory usage per job.

**Solutions**:
1. **Request more memory**
2. **Optimize memory usage in code**
3. **Process data in smaller chunks**

---

← Back to [[Home]] | Next: [[HPC Best Practices]] →
