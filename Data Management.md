# Data Management

Comprehensive guide for managing data on the UCT HPC cluster, including storage, transfer, and backup strategies.

## Storage Overview

### Storage Areas

#### Home Directory (`/home/username/`)
- **Quota**: 20GB per user
- **Purpose**: Scripts, configuration files, small datasets
- **Backup**: Yes, regularly backed up by system administrators
- **Access**: Available from all cluster nodes
- **Performance**: Moderate, shared across many users

**Best uses:**
- Source code and scripts
- Configuration files
- Small reference datasets
- Documentation

#### Scratch Directory (`/scratch/username/`)
- **Quota**: 100GB default (expandable to 500GB on request)
- **Purpose**: Large datasets, temporary files, job outputs
- **Backup**: No automatic backup
- **Access**: Available from all cluster nodes
- **Performance**: High-performance parallel filesystem

**Best uses:**
- Large input datasets
- Job output files
- Temporary computational data
- Intermediate results


**NB**: this should be backed up on a regular basis (i.e. after all successful outputs)

### Checking Storage Usage

```bash
# Check your disk quotas
myquota

# Check disk usage in current directory
du -sh .

# Check usage of specific directory
du -sh /scratch/username/

# Check filesystem usage
df -h

# Find largest files/directories
du -ah /scratch/username/ | sort -rh | head -20

# Find files larger than specific size
find /scratch/username/ -type f -size +1G -ls
```

## File Organization Strategies

## Data Transfer

### Transferring Data to HPC

#### From Local Machine to HPC

```bash
# Single file
scp local_file.txt username@hex.uct.ac.za:/scratch/username/

# Multiple files
scp file1.txt file2.txt username@hex.uct.ac.za:/scratch/username/

# Entire directory
scp -r local_directory/ username@hex.uct.ac.za:/scratch/username/

# With compression during transfer
rsync -avhPz local_directory/ username@hex.uct.ac.za:/scratch/username/
```

#### Large Dataset Transfer

For large datasets, use `rsync` with progress monitoring:

```bash
# Efficient transfer with progress
rsync -avhP --partial local_data/ username@hex.uct.ac.za:/scratch/username/data/

# Resume interrupted transfer
rsync -avhP --partial --append local_data/ username@hex.uct.ac.za:/scratch/username/data/

# Transfer with bandwidth limit (useful for slow connections)
rsync -avhP --bwlimit=1000 local_data/ username@hex.uct.ac.za:/scratch/username/data/
```

### Transferring Data from HPC

#### HPC to Local Machine

```bash
# Run these commands on your local machine

# Single file
scp username@hex.uct.ac.za:/scratch/username/results.csv /local/path/

# Directory with results
scp -r username@hex.uct.ac.za:/scratch/username/project/output/ /local/results/

# Synchronize directories
rsync -avhP username@hex.uct.ac.za:/scratch/username/project/ /local/backup/
```

#### Selective Transfer

Transfer only specific files while preserving directory structure:

```bash
# Transfer only CSV files
rsync -avhP --include='*.csv' --exclude='*' username@hex.uct.ac.za:/scratch/username/project/ /local/data/

# Transfer files matching pattern
rsync -avhP --include='**/results/*' --exclude='*' username@hex.uct.ac.za:/scratch/username/ /local/results/
```

## Compression and Archiving

### Creating Archives

#### For Long-term Storage
```bash
# Create compressed tar archive
tar -czvf project_backup_$(date +%Y%m%d).tar.gz project_directory/

# Create with bzip2 compression (better compression, slower)
tar -cjvf project_backup_$(date +%Y%m%d).tar.bz2 project_directory/

# Create zip archive
zip -r project_backup_$(date +%Y%m%d).zip project_directory/
```

#### For Selective Archiving
```bash
# Archive only specific file types
tar -czvf results_only.tar.gz --include='*.csv' --include='*.txt' project/

# Archive with exclusions
tar -czvf project_clean.tar.gz --exclude='*.tmp' --exclude='intermediate/*' project/

# Zip with pattern matching
zip -r analysis_results.zip project/ -i '*/output/*' -i '*/results/*'
```

### Extracting Archives

```bash
# Extract tar archives
tar -xzvf archive.tar.gz
tar -xjvf archive.tar.bz2

# Extract to specific directory
tar -xzvf archive.tar.gz -C /target/directory/

# Extract specific files
tar -xzvf archive.tar.gz file1.txt dir/file2.txt

# Extract zip files
unzip archive.zip
unzip archive.zip -d /target/directory/
```

### Archive Management

```bash
# List archive contents without extracting
tar -tzvf archive.tar.gz
unzip -l archive.zip

# Test archive integrity
tar -tzvf archive.tar.gz >/dev/null
unzip -t archive.zip

# Add files to existing archive
tar -rzvf existing_archive.tar.gz new_files/
```

---

← Back to [[Home]] | Next: [[Troubleshooting]] →
