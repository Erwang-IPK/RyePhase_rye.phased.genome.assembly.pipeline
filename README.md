# RyePhase_rye.phased.genome.assembly.pipeline
1. **Haplotype-specific contig partitioning using HiFi and Hi-C/LinkPrep data**

2. **Hi-C read mapping to the merged H1+H2 contig groups**

3. **Scaffolding using YaHS**

4. **Manual assembly curation using Juicebox (JBAT)**

5. **Generation of Hi-C contact maps (.hic files)**

6. **Assembly visualization and curation using Juicebox**
   - Minimap2-based dot plot alignment against the reference genome

7. **Post-curation processing and AGP file generation**

8. **Genome structural analysis and annotation**
   - Minimap2-based dot plot alignment
   - Telomere identification using Tidk
   - Centromere identification
   - STR annotation

9. **Hi-C contact map visualization using HapHiC**

10. **Evaluation of phased genome assemblies**
