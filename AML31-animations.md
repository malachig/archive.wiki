### AML31 primary tumor vs relapse SciClone plot

Each frame in this animation represents an increasing amount of read depth.  Each plot was created by starting with a BAM of all AML31 data combined, down sampling it to some level (from ~5X haploid coverage to ~1600X), sorting this BAM, indexing, marking duplicates, obtaining read counts for ~4000 somatic variant sites previously identified as valuable to clonality analysis and finally running SciClone to identify sub-clones.  The resulting PDF from SciClone is convert to PNG, labeled using GD, and a series of these are merged into a single .gif file show below.

![Test image](https://github.com/malachig/archive/wiki/Images/tumor-relapse.gif)