# Welcome to the GATK4-Power wiki!

## Summary of GTK4 Pipeline Performance on Power9 
The evolutional Next Generation Sequencing (NGS) technology prompts researchers and scientists to seek highly optimized computing solutions to handle an immense volume of NGS sequence data.  These include hardware and software tools to analyze and manage data.  GATK4 is an open source toolkit frequently used by most genomic research and clinical analyses. The HPDA (High Performance Data and Analytics) solution based on IBM OpenPOWER™ and Spectrum™ Computing dramatically accelerates the analysis workloads. Our benchmark results of 50x WGS germline pipeline show more than 10x speed up through optimization and the analysis from sequence alignment to variant filtering can be completed in 9 hours on a 40-core Power9 system.
[[https://github.com/ruzhuchen/NGS/blob/master/images/p9_performance.png]]

**Figure-1: GATK 4.1.0.0 Tuning and Optimization on Power9**

## IBM HCLS High Performance Data and Analytics (HPDA) Solution Architecture 
IBM high performance data and analytics (HPDA) solution architecture for healthcare and life sciences (Figure-1) is designed to provide solutions for genomics analysis, which requires high performance data manipulation, high throughput computing to handle data-centric workloads. The fundamental components of HPDA include Power9, an OpenPOWER™ offering, IBM Spectrum™ LSF for resource and workload management, IBM Spectrum™ Scale and IBM Elastic Storage Server (ESS) for data storage and management.
[[https://github.com/ruzhuchen/NGS/blob/master/images/hcls_hpda.png]]

The HPDA solution leverages the power of high-performance computing and data storage for next generation sequencing data analysis, by providing
* **_High performance and scalability_**: Power9 system built for data-centric, memory intensive workloads, including state-of-the-art I/O subsystem. The AC922 and LC922 models running with little endian Linux operation system that can be configured with 4 SMTs/core, GPUs and IBM GPFS to accelerate and scale up application performance.
* **_Interoperability and manageability_**: IBM Spectrum™ LSF, Spectrum™ Discovery and Spectrum™ Scale help data management, discovery, provenance and data sharing locally or in cloud environment.
* **_Usability and complexity avoidance_**: with IBM Cloud Private (ICP) and IBM Spectrum™ Storage suite, it provides easy-to-use orchestration environment and application portability for various users.
* **_Security and governance_**: IBM Power system and IBM Spectrum™ Computing handle complexity data security and policies.


