# Command Reference

Quick reference for essential commands used on the UCT HPC cluster.

## Job Management Commands

### Job Submission
```bash
# Submit a batch job
sbatch script.sh

# Submit interactive job
sintx # accepts all the same options as SBATCH inside script.sh
```

### Job Monitoring
```bash
# View job queue
squeue

# View your jobs only
qstat

# View specific job details
scontrol show job job_id

# Check job accounting info
sacct -j job_id

# Monitor running job resources
sstat -j job_id

# Show estimated start time for pending job
squeue -j job_id --start
```

### Job Control
```bash
# Cancel a job
scancel job_id

# Cancel all your jobs
scancel -u username

# Hold a job (prevent starting)
scontrol hold job_id

# Release a held job
scontrol release job_id
```

## File Operations

### Basic File Commands
```bash
# List files and directories
ls                      # Basic listing
ls -la                  # Detailed listing with permissions
ls -lh                  # Human-readable file sizes
ls -lt                  # Sort by modification time

# Navigate directories
cd /path/to/directory   # Change directory
pwd                     # Print working directory
cd ~                    # Go to home directory
cd -                    # Go to previous directory

# Create and remove
mkdir dirname           # Create directory
mkdir -p path/to/dir    # Create nested directories
rmdir dirname           # Remove empty directory
rm filename             # Remove file
rm -r dirname           # Remove directory and contents
rm -i filename          # Interactive removal (asks confirmation)
```

### File Viewing and Editing

Be careful when viewing and editing files on the head node. If they are too large, you should either use `head` or `tail` or start an interactive job with `sintx`.

```bash
# View file contents
cat filename            # Display entire file
less filename           # Page through file
head filename           # Show first 10 lines
head -n 20 filename     # Show first 20 lines
tail filename           # Show last 10 lines
tail -n 20 filename     # Show last 20 lines
tail -f filename        # Follow file (for logs)

# Edit files
nano filename           # Simple text editor
vim filename            # Advanced text editor
```

### File Copying and Moving
```bash
# Copy files
cp source destination           # Copy file
cp -r source destination       # Copy directory recursively
cp -i source destination       # Interactive copy

# Move/rename files
mv source destination           # Move or rename
mv file1 file2 file3 directory # Move multiple files

# Create links
ln -s source_file link_name     # Create symbolic link
ln source_file link_name        # Create hard link
```

### File Permissions
```bash
# Change permissions
chmod +x filename       # Make executable
chmod 755 filename      # rwxr-xr-x permissions
chmod u+x filename      # Add execute for user

# View permissions
ls -la filename
stat filename
```

## System Information

### Cluster Information
```bash
# Node and partition info
sinfo                   # Show partition and node states
sinfo -N                # Show individual nodes
scontrol show node      # Detailed node information
scontrol show partition # Partition details

# System status
uptime                  # System uptime and load
who                     # Who is logged in
w                       # Who is doing what
```

### Resource Monitoring
```bash
# Access specific compute node
sintx -w nodename

# Monitor processes (on compute node)
top                     # Dynamic process viewer
htop                    # Enhanced process viewer
ps aux                  # List all processes
ps -u username          # List user's processes

# Memory and disk usage
free -h                 # Memory usage
df -h                   # Disk usage
du -sh directory        # Directory size
quota -u                # Check your quotas
```

## Environment and Modules

### Module System
```bash
# List available modules
module avail

# Search for specific module
module avail mathematica

# Load a module
module load software/mathematica-14.0

# List loaded modules
module list

# Unload a module
module unload software/mathematica-14.0

# Unload all modules
module purge

# Show module information
module show software/mathematica-14.0
```

### Environment Variables
```bash
# View environment variables
env                     # All environment variables
echo $HOME              # Your home directory
echo $USER              # Your username
echo $PATH              # Command search path

# Set environment variables
export VARIABLE=value
export OMP_NUM_THREADS=8
```

## Data Transfer

### Local to HPC
```bash
# Copy files to HPC
scp local_file username@hex.uct.ac.za:/remote/path/
scp -r local_directory username@hex.uct.ac.za:/remote/path/

# Synchronize directories
rsync -avhP local_directory/ username@hex.uct.ac.za:/remote/path/
```

`rsync` is useful to sync full folders because it:
- Can be resumed if the connection breaks (with the `-P` or `--partial` flags)
- Can compress files during transfer (with the `-z` flag)
- Maintains the full directory structure
- Can copy symbolic links with `-l` or `-a`

### HPC to Local
```bash
# Copy files from HPC (run on local machine)
scp username@hex.uct.ac.za:/remote/file /local/path/
scp -r username@hex.uct.ac.za:/remote/directory/ /local/path/

# Synchronize from HPC
rsync -avhP username@hex.uct.ac.za:/remote/path/ /local/directory/
```

### HPC Internal Transfers
```bash
# Copy within HPC
cp /home/username/file /scratch/username/
rsync -avhP /scratch/username/data/ /home/username/backup/
```

## Archive and Compression

### Creating Archives
```bash
# Create tar archive
tar -cvf archive.tar files/

# Create compressed archive
tar -czvf archive.tar.gz files/     # gzip compression
tar -cjvf archive.tar.bz2 files/    # bzip2 compression

# Create zip archive
zip -r archive.zip files/

# Create archive with specific pattern
zip -r archive.zip directory -i '*/pattern/*'
```

### Extracting Archives
```bash
# Extract tar archives
tar -xvf archive.tar
tar -xzvf archive.tar.gz
tar -xjvf archive.tar.bz2

# Extract zip archives
unzip archive.zip
unzip archive.zip -d destination/

# List archive contents
tar -tvf archive.tar
unzip -l archive.zip
```

## Search Commands

### Finding Files
```bash
# Find files by name
find . -name "*.txt"
find /path -name "filename"
find . -type f -name "pattern"      # Files only
find . -type d -name "pattern"      # Directories only

# Find files by size
find . -size +100M                  # Larger than 100MB
find . -size -1G                    # Smaller than 1GB

# Find files by date
find . -mtime -7                    # Modified in last 7 days
find . -mtime +30                   # Modified more than 30 days ago
```

### Text Search
```bash
# Search within files
grep "pattern" filename
grep -r "pattern" directory/        # Recursive search
grep -i "pattern" filename          # Case insensitive
grep -n "pattern" filename          # Show line numbers
grep -v "pattern" filename          # Invert match

# Search command history
history | grep "command"
```

## Log Files and Debugging

### Common Log Locations

```bash
# SLURM job outputs
ls slurm-*.out          # Job output files
tail -f slurm-123456.out # Follow job output
```

---

← Back to [[Home]] | Next: [[Data Management]] →
