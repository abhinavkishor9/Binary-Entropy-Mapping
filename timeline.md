# Lab 40 — Investigation Timeline
## Binary Entropy Mapping

**Investigation date:** 3 December 2026  
**Environment:** Ubuntu 24.04.5 LTS on WSL  
**Python version:** 3.12.3  
**Analysis type:** Static binary entropy mapping

This timeline records the chronological sequence of activities performed during the investigation.

## Phase 1 — Workspace Preparation

**Activity:** Created the Lab 40 directory structure.

Directories established:

- `sample-intake`
- `samples-original`
- `working-copy`
- `metadata`
- `analysis`
- `evidence`
- `reports`
- `logs`

**Result:** The workspace was created successfully under:

```text
/home/abhinav/malware-yara-labs/lab40
```

## Phase 2 — Environment Verification

**Activity:** Verified Python and supporting analysis utilities.

Observed versions:

| Tool | Version |
|---|---|
| Python | 3.12.3 |
| file | 5.45 |
| sha256sum | GNU coreutils 9.4 |
| strings | GNU Binutils 2.42 |

**Result:** The environment was ready for fixture generation and entropy analysis. No additional Python packages were required.

## Phase 3 — Synthetic Fixture Generation

**Activity:** Created the fixture-generation script.

File:

```text
analysis/generate_fixture.py
```

The script generated a 7,680-byte binary artifact with six sections:

- Structured header: 256 bytes.
- Repeated data: 1,024 bytes.
- Textual data: 1,024 bytes.
- Deterministic pseudo-random data: 4,096 bytes.
- Repeating binary pattern: 1,024 bytes.
- Structured trailer: 256 bytes.

The pseudo-random section used a fixed seed of `4040`.

**Result:** The fixture was generated successfully.

The known section boundaries were recorded in:

```text
metadata/fixture-layout-reference.txt
```

## Phase 4 — Initial Static Inspection

**Activity:** Examined the generated artifact using `file`, `ls`, `xxd`, and `strings`.

**Observed results:**

- File identification: generic binary data.
- File size: 7,680 bytes.
- Header marker: `LAB40-ENTROPY-v1`.
- Trailer marker: `LAB40-END-v1`.
- Repeated bytes and configuration-style text were visible in the strings output.

**Result:** The initial inspection showed that the file contained multiple types of data rather than one uniform content region.

## Phase 5 — Evidence Preservation

**Activity:** Preserved the generated fixture and created a working copy.

Files created:

```text
samples-original/Lab40-EntropyFixture.bin
working-copy/Lab40-EntropyFixture.bin
```

**SHA-256:**

```text
b4f54bdfd66054fdafffb144c6ef5e30c2e385c3ce586ac66550f53864db8cc4
```

Both copies produced the same hash.

The `cmp` command returned exit status `0`.

**Result:** Original and working copies were identical during verification.

## Phase 6 — Metadata Collection

**Activity:** Examined the preserved original using `stat`.

Evidence generated:

```text
metadata/file-metadata.txt
```

**Result:** The artifact's size, ownership, permissions, and filesystem timestamps were recorded.

## Phase 7 — Initial Whole-File Entropy Calculation

**Activity:** Created and ran an initial Python script to calculate Shannon entropy across the complete file.

**Observed result:**

```text
File size: 7680 bytes
Whole-file entropy: 6.7219 bits/byte
```

**Result:** A whole-file entropy measurement was obtained.

The initial calculation provided an overall measurement but did not distinguish the characteristics of individual internal sections.

## Phase 8 — Window-Based Entropy Mapper

**Activity:** Expanded the Python script to perform window-based analysis.

Script:

```text
analysis/entropy_mapper.py
```

Parameters:

- Window size: 256 bytes.
- Classification method: LOW, MODERATE, and HIGH.
- Entropy calculation: Shannon entropy.

Thresholds:

| Classification | Threshold |
|---|---|
| LOW | Below 3.0 |
| MODERATE | 3.0 to below 7.0 |
| HIGH | 7.0 or above |

**Result:** The script processed 30 windows.

## Phase 9 — Entropy Map Generation

**Activity:** Generated the individual window measurements.

Files created:

```text
analysis/entropy-map.csv
analysis/entropy-map.txt
```

Observed classification counts:

| Classification | Windows |
|---|---:|
| LOW | 10 |
| MODERATE | 4 |
| HIGH | 16 |

**Result:** The file's local entropy characteristics were mapped against their starting offsets.

## Phase 10 — High-Entropy Region Identification

**Activity:** Combined consecutive high-entropy windows into regions.

File:

```text
analysis/high-entropy-regions.txt
```

Observed region:

| Property | Result |
|---|---:|
| Start offset | 2304 |
| End-exclusive offset | 6400 |
| Size | 4,096 bytes |
| Window count | 16 |
| Average entropy | 7.1848 bits/byte |

**Result:** One consecutive high-entropy region was identified.

## Phase 11 — Correlation with Known Fixture Layout

**Activity:** Compared the entropy region against:

```text
metadata/fixture-layout-reference.txt
```

The reference placed the deterministic pseudo-random section between offsets 2304 and 6400.

The entropy mapper identified the same boundaries.

**Result:** The high-entropy region matched the known pseudo-random section exactly.

The region is deterministic training data, not ciphertext.

## Phase 12 — Analyst Observations

**Activity:** Created the investigation observation record.

File:

```text
analysis/analyst-observations.txt
```

The observations were separated into:

- Directly observed results.
- Interpretation.
- Analytical limitations.

**Result:** The record documented the high-entropy region and the limitations of entropy-based inference.

## Phase 13 — Evidence Inventory

**Activity:** Generated an inventory of the investigation files.

File:

```text
evidence/file-inventory.txt
```

The command excluded the inventory file itself to prevent self-inclusion.

**Result:** The generated inventory was reviewed.

## Phase 14 — Final Triage Report

**Activity:** Created and reviewed the final summary.

File:

```text
reports/triage-summary.txt
```

The report covered:

- Artifact identification.
- Analysis method.
- Entropy classifications.
- High-entropy region.
- Fixture correlation.
- Analytical limitations.
- Final assessment.

**Result:** The triage report was created and displayed successfully.

## Final Investigation Status

| Activity | Status |
|---|---|
| Workspace preparation | Completed |
| Tool verification | Completed |
| Fixture generation | Completed |
| Initial static inspection | Completed |
| Original preservation | Completed |
| Working-copy creation | Completed |
| SHA-256 verification | Successful |
| Metadata collection | Completed |
| Whole-file entropy calculation | Completed |
| Window-based entropy mapping | Completed |
| Entropy CSV generation | Completed |
| Text map generation | Completed |
| High-entropy region identification | Completed |
| Fixture-layout correlation | Completed |
| Analyst observations | Created |
| Evidence inventory | Generated and reviewed |
| Triage report | Created and reviewed |

## Closing Assessment

The investigation successfully demonstrated whole-file and window-based Shannon entropy analysis of a synthetic binary fixture.

The 4,096-byte high-entropy region exactly matched the known deterministic pseudo-random section.

The findings demonstrate that entropy mapping can identify regions with different byte distributions and help prioritize further static analysis.

No encryption, malware, or malicious behavior was established.
