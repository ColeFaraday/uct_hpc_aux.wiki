# Mathematica on UCT HPC

This guide covers everything you need to know about running Mathematica jobs on the UCT HPC cluster, including parallel processing, licensing considerations, and troubleshooting.

## Licensing Overview

UCT has specific Mathematica licensing limitations:
- **15 process licenses**: Main Mathematica processes
- **168 subprocess licenses**: Parallel kernels and sub-processes

**Important**: License conflicts can occur when multiple users run jobs simultaneously. Always check license availability before starting large parallel jobs.

## Basic Mathematica Job Setup

### SLURM Script Template

Create a file named `mathematica_job.sh`:

```bash
#!/bin/bash
# Job name (descriptive name for your job):
#SBATCH --job-name=my_mathematica_job
# Account (change to your department):
#SBATCH --account=physics
# Partition:
#SBATCH --partition=ada
# Request one node:
#SBATCH --ntasks=1
# Number of CPU cores (match with Mathematica kernel count, max 40):
#SBATCH --cpus-per-task=8
# Wall clock limit (maximum runtime):
#SBATCH --time=48:00:00
# Email notifications:
#SBATCH --mail-user=your_email@uct.ac.za
#SBATCH --mail-type=BEGIN,END,FAIL

# Load Mathematica module
module load software/mathematica-14.0

echo "Job started: $(date)"
echo "Running on node: $(hostname)"
echo "Job ID: $SLURM_JOB_ID"

# Run your Mathematica script
math -script ./your_computation.m

echo "Job completed: $(date)"
```

### Mathematica Script Template

Create a file named `your_computation.m`:

```mathematica
(* License and system information *)
Print["=== Mathematica Job Started ==="];
Print["Date: ", DateString[]];
Print["Version: ", $Version];
Print["Machine: ", $MachineName];

(* Check license availability *)
Print["Available process licenses: ", 
  $MaxLicenseProcesses - $LicenseProcesses];
Print["Available subprocess licenses: ", 
  $MaxLicenseSubprocesses - $LicenseSubprocesses];

(* Configure parallel processing *)
Print["Configuring parallel kernels..."];
Unprotect[$ProcessorCount];
$ProcessorCount = 8; (* Match with --cpus-per-task *)
Parallel`Settings`$MathLinkTimeout = 600.;

(* Start parallel kernels *)
Print["Starting parallel kernels..."];
LaunchKernels[];
Print["Kernels started: ", ParallelEvaluate[$MachineName]];
Print["Number of kernels: ", Length@Kernels[]];

(* Your computation here *)
Print["Starting computation..."];

(* Example: Parallel computation *)
result = ParallelTable[
  Module[{factors},
    factors = FactorInteger[i];
    {i, Length[factors], factors}
  ],
  {i, 10000, 11000}
];

Print["Computation completed"];
Print["Results calculated for ", Length[result], " numbers"];

(* Save results *)
Export["/scratch/your_student_number/results.csv", result];
Print["Results saved to scratch directory"];

Print["=== Mathematica Job Completed ==="];
```

## Parallel Processing Setup

### Kernel Configuration

The key to efficient parallel processing is matching SLURM resources with Mathematica settings:

```mathematica
(* Method 1: Automatic kernel detection *)
Unprotect[$ProcessorCount];
$ProcessorCount = Environment["SLURM_CPUS_PER_TASK"];
LaunchKernels[];

(* Method 2: Manual specification *)
Unprotect[$ProcessorCount];
$ProcessorCount = 8; (* Must match --cpus-per-task *)
LaunchKernels[];
```

## Troubleshooting Common Issues

### "Failed to start kernels" Error

**Symptoms**: Parallel kernels fail to initialize
```
LaunchKernels::nolaunch: Failed to start kernels.
```

**Causes and Solutions**:

1. **License exhaustion**:
   - Wait 20-30 minutes between job submissions
	 		- You can run `sleep 1200; sbatch job.sh` for instance
   - Reduce number of parallel kernels


### License Server Authentication Errors

**Symptoms**: "Cannot find a valid password" errors

**Notes**: This typically indicates MathLM license server issues that require administrator intervention. Contact UCT HPC or the maths department who controls the MathLM license server.

### Memory Issues

**Symptoms**: Job killed due to memory usage

**Solutions**:
```bash
# Request more memory in SLURM script
#SBATCH --mem=32G

# Or request specific memory per CPU
#SBATCH --mem-per-cpu=4G
```

In Mathematica:
```mathematica
(* Monitor memory usage *)
Print["Memory in use: ", MemoryInUse[]];
Print["Memory available: ", MemoryAvailable[]];

(* Clear variables periodically. Memory management in Mathematica can be quite finnicky *)
ClearAll[largeVariable];
```

## Performance Optimization

### Efficient Parallel Computing

```mathematica
(* Good: Large chunks per kernel *)
ParallelTable[expensiveFunction[i], {i, 1, 1000}]

(* Better: Distribute work evenly *)
chunks = Partition[Range[1000], Ceiling[1000/Length[Kernels[]]]];
results = ParallelMap[Map[expensiveFunction, #] &, chunks];
Flatten[results]

(* Best: Use built-in distribution *)
DistributeDefinitions[expensiveFunction];
ParallelTable[expensiveFunction[i], {i, 1, 1000}]
```

### Resource Monitoring

```mathematica
(* Check kernel status *)
ParallelEvaluate[{$MachineName, $ProcessID, MemoryInUse[]}]

(* Time your computations *)
AbsoluteTiming[
  result = ParallelTable[computation[i], {i, 1, 1000}];
]
```

## Example Job Scripts

### Simple Parallel Computation

Complete example for a basic parallel job:

**File: `parallel_example.sh`**
```bash
#!/bin/bash
#SBATCH --job-name=parallel_math
#SBATCH --account=physics
#SBATCH --partition=ada
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --time=02:00:00
#SBATCH --mail-user=your_email@uct.ac.za
#SBATCH --mail-type=ALL

module load software/mathematica-14.0
math -script ./parallel_computation.m
```

**File: `parallel_computation.m`**
```mathematica
(* Setup *)
Print["Starting parallel computation at ", DateString[]];
Unprotect[$ProcessorCount]; $ProcessorCount = 4;
LaunchKernels[];

(* Computation *)
result = ParallelTable[
  Total[Prime[Range[1000*i, 1000*(i+1)]]], 
  {i, 0, 99}
];

(* Save results *)
Export["/scratch/your_student_number/prime_sums.csv", result];
Print["Computation completed at ", DateString[]];
```

---

← Back to [[Home]] | Next: [[SLURM Job Management]] →
