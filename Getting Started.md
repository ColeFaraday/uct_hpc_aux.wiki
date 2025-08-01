# Getting Started with UCT HPC

This guide covers the initial setup required to access and use the UCT HPC cluster. The UCT HPC cluster uses the [SLURM system](https://en.wikipedia.org/wiki/Slurm_Workload_Manager) and so many of these features likely carry over to other clusters using this system.

## Prerequisites

- Valid UCT student number and password
- Contacted the UCT HPC team 
- Basic familiarity with command-line interfaces
- Access to a terminal (macOS Terminal, Windows PowerShell/WSL, or Linux terminal)

## Initial Setup Steps

### 1. Install UCT VPN

The UCT HPC cluster is only accessible from within the UCT network or via VPN.

1. **Download Cisco Secure Client**
   - Visit [UCT ICTS VPN Setup Guide](https://icts.uct.ac.za/services-working-remotely-virtual-private-network/install-anyconnect)
   - Download and install the appropriate version for your operating system

2. **Configure VPN Connection**
   - Open Cisco Secure Client (AnyConnect)
   - Enter server address: `vpn.uct.ac.za`
   - Click "Connect"
   - Enter your UCT credentials when prompted

### 2. First Connection to HPC

Once connected to the UCT VPN:

```bash
ssh your_student_number@hex.uct.ac.za
```

Replace `your_student_number` with your actual UCT student number.

**What happens next:**
- You'll be prompted for your UCT password
- Upon successful authentication, you'll be logged into the HPC head node
- Your working directory will be your home folder (`/home/your_student_number/`)

### 3. Verify Your Environment

Run these commands to familiarize yourself with the system:

```bash
# Check your current location
pwd

# List files in your home directory
ls -la

# Check available disk space
df -h

# View your storage quotas
myquota
```

### 4. Understanding Your Storage

You have access to two main storage areas:

- **Home Directory** (`/home/your_student_number/`): 10GB quota (currently)
  - Use for scripts, configuration files, and small data files
  - Backed up regularly
  
- **Scratch Directory** (`/scratch/your_student_number/`): 100GB default quota
  - Use for temporary data and large files
  - **Not backed up** - data may be deleted after extended periods of inactivity

### 5. Create Your First Test Script

Create a simple test to verify everything is working:

```bash
# Create a test directory
mkdir ~/test_job

# Navigate to the directory
cd ~/test_job

# Create a simple test script
nano test.sh
```

Add this content to `test.sh`:

```bash
#!/bin/bash
#SBATCH --job-name=test_job
#SBATCH --account=physics  # Change to your department
#SBATCH --partition=ada
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=1
#SBATCH --time=00:05:00
#SBATCH --mail-user=your_email
#SBATCH --mail-type=ALL

echo "Hello from UCT HPC!"
echo "Current date and time: $(date)"
echo "Current user: $(whoami)"
echo "Current directory: $(pwd)"
echo "Available modules:"
module avail
```

### 6. Submit Your First Job

```bash
# Submit the job
sbatch test.sh

# Check job status
qstat
```

## Next Steps

Once you've successfully completed the initial setup:

1. **Learn about the HPC environment**: Read [[HPC Environment]] to understand the cluster architecture
2. **Explore job management**: Check out [[SLURM Job Management]] for detailed information about running jobs
3. **Software-specific guides**: If you're using Mathematica, see [[Mathematica on HPC]]

## Getting Help

- **UCT HPC Documentation**: [https://ucthpc.uct.ac.za/](https://ucthpc.uct.ac.za/)
- **ICTS Support**: For VPN and network issues

← Back to [[Home]]
