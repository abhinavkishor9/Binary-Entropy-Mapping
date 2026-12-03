# Binary-Entropy-Mapping
## Overview
### 1. Introduction

Binary Entropy Mapping is a static-analysis technique used to measure the randomness or unpredictability of byte values within a file.

During malware and forensic investigations, a binary artifact may contain different types of data within the same file, including executable code, textual configuration, repeated padding, compressed content, encrypted data, or embedded objects.

Examining the entire file as a single object may conceal important differences between its internal regions.

Entropy mapping helps an analyst investigate these differences by calculating the Shannon entropy of successive byte ranges and associating each measurement with a file offset.

### 2. What Is Entropy?

Entropy measures the uncertainty associated with a distribution of values.

For binary data, the analyst examines the frequency of each possible byte value, ranging from `0x00` through `0xFF`.

There are 256 possible byte values.

The Shannon entropy formula is:

\[
H(X)=-\sum_{i=1}^{n}p(x_i)\log_2p(x_i)
\]

Where:

- `H(X)` represents the calculated entropy.
- `p(x_i)` represents the probability of a particular byte value.
- `n` represents the number of distinct byte values observed.

For byte-level analysis, the theoretical range is:

\[
0 \leq H(X) \leq 8
\]

The maximum of 8 bits per byte occurs when all 256 byte values have equal probability.

### 3. Understanding Low and High Entropy

#### Low Entropy

Low entropy indicates that the byte distribution is concentrated among a small number of values.

Examples include:

- Repeated characters.
- Zero-filled regions.
- Repetitive padding.
- Highly structured byte patterns.

A section containing only the byte `0x41` has an entropy of:

\[
H(X)=0
\]

There is no uncertainty because every byte has the same value.

A section containing two equally frequent byte values, such as alternating `0x00` and `0xFF`, has:

\[
H(X)=1
\]

#### Moderate Entropy

Moderate entropy may occur in structured textual or mixed-content data.

Examples include:

- Configuration files.
- Source code.
- Structured records.
- Text containing varied characters.

The exact entropy depends on the distribution of byte values.

#### High Entropy

High entropy indicates a relatively broad and balanced distribution of byte values.

It may occur in:

- Encrypted data.
- Compressed data.
- Packed executable sections.
- Pseudo-random data.
- Other binary content with high byte variation.

High entropy is not proof of encryption, compression, packing, or malicious activity.

### 4. What Is Binary Entropy Mapping?

Instead of calculating entropy once for an entire file, the analyst divides the file into smaller windows and calculates entropy for each window independently.

For example, with a window size of 256 bytes:

| Window | Start offset | End-exclusive offset |
|---|---:|---:|
| 1 | 0 | 256 |
| 2 | 256 | 512 |
| 3 | 512 | 768 |
| 4 | 768 | 1024 |
| 5 | 1024 | 1280 |

Each window receives its own entropy measurement.

The result is an entropy map that associates a statistical measurement with a specific portion of the file.

This makes it possible to identify local differences that may be hidden by a whole-file entropy score.

### 5. Why Window Size Matters

Window size determines the granularity of the analysis.

### Smaller Windows

Smaller windows provide more localized measurements.

Advantages:

- Better visibility into small changes.
- More precise identification of localized regions.
- Greater detail around transitions.

Limitations:

- Measurements may fluctuate more.
- Smaller samples can produce less stable estimates.
- More windows must be processed.

#### Larger Windows

Larger windows summarize a greater amount of data.

Advantages:

- More stable byte-frequency estimates.
- Fewer measurements.
- Easier high-level comparison.

Limitations:

- Small embedded regions may be concealed.
- Distinct sections may be combined into one measurement.
- Local transitions may become less obvious.

The appropriate window size depends on the file, its expected structure, and the objective of the investigation.

### 6. Entropy Classification

An analyst may group measurements into low-, moderate-, and high-entropy categories to prioritize further investigation.

For Lab 40, the following thresholds were selected:

| Classification | Threshold |
|---|---|
| LOW | Below 3.0 bits/byte |
| MODERATE | 3.0 to below 7.0 bits/byte |
| HIGH | 7.0 bits/byte or above |

These are exercise-specific heuristics. They are not universal forensic standards.

An analyst should examine the distribution, file format, section boundaries, and other evidence before interpreting a region.

### 7. High-Entropy Region Identification

An entropy mapper can combine consecutive high-entropy windows into a larger region.

For example, if the following windows are classified as high entropy:

| Start offset | End-exclusive offset | Classification |
|---:|---:|---|
| 2304 | 2560 | HIGH |
| 2560 | 2816 | HIGH |
| 2816 | 3072 | HIGH |
| 3072 | 3328 | HIGH |

They can be grouped into one continuous region:

- Start offset: 2304.
- End-exclusive offset: 3328.
- Size: 1024 bytes.

The end-exclusive offset represents the first byte after the region.

The region size is calculated as:

\[
\text{Region size}=\text{End-exclusive offset}-\text{Start offset}
\]

This makes offset-based correlation with file sections and other forensic artifacts easier.

### 8. Why Is Entropy Useful in Malware Analysis?

Entropy measurements may help identify regions requiring additional examination.

For example, an analyst may find:

- A low-entropy executable header.
- A structured import or resource section.
- A high-entropy region that might contain compressed or encrypted content.
- An embedded object with a different byte distribution.

This information can help prioritize subsequent actions, such as:

- File-signature identification.
- PE section examination.
- Archive inspection.
- Embedded-object carving.
- Configuration extraction.
- Comparison with known file structures.

Entropy should be combined with other analysis methods rather than used independently.

### 9. Tools Used

| Tool | Purpose |
|---|---|
| Python 3 | Implements the entropy calculation and mapping |
| `collections.Counter` | Counts occurrences of byte values |
| `math` | Provides logarithmic calculations |
| `csv` | Generates per-window measurement output |
| `pathlib` | Handles input and output paths |
| `random` | Generates reproducible training data |
| `file` | Identifies the file format |
| `xxd` | Inspects raw hexadecimal bytes |
| `strings` | Extracts printable character sequences |
| `sha256sum` | Calculates file hashes |
| `cmp` | Compares original and working copies |

The entropy calculation can be implemented using Python's standard library without installing third-party packages.

### 10. Whole-File vs Window-Based Analysis

#### Whole-File Analysis

Calculates a single entropy value using every byte in the file.

It provides an overall measurement but does not show where different byte distributions occur.

#### Window-Based Analysis

Calculates entropy separately for successive byte ranges.

It provides:

- Individual window measurements.
- File offsets.
- Entropy classifications.
- Visual mapping.
- High-entropy region summaries.

Using both approaches provides a more useful view of the artifact.

### 11. Important Analytical Limitations

Entropy is a statistical property, not a file-type identifier or malware verdict.

Avoid these assumptions:

| Assumption | Correct interpretation |
|---|---|
| High entropy means encryption | High entropy means the observed byte distribution is relatively broad |
| High entropy proves packing | Packing requires additional structural evidence |
| High entropy means malware | Benign compressed, encrypted, or pseudo-random content may also have high entropy |
| Low entropy means harmless data | Structured or repetitive malicious content can have low entropy |
| One entropy threshold works for every file | Thresholds depend on the analysis context and window size |
| Whole-file entropy identifies the suspicious region | Window-based analysis is needed to localize variations |

Other considerations include:

- Small windows may produce unstable entropy estimates.
- Large windows may conceal smaller high-entropy regions.
- A window may contain more than one logical file section.
- Threshold selection can affect the classification.
- Printable strings can occur within otherwise high-entropy data.
- High entropy alone cannot distinguish encrypted from compressed content.

### 12. Lab 40 Application

The Lab 40 fixture was deliberately created with six sections:

1. Structured header.
2. Repeated byte data.
3. Textual configuration-style data.
4. Deterministic pseudo-random data.
5. Repeating binary pattern.
6. Structured trailer.

The file was analyzed using a 256-byte window size.

The resulting entropy map was compared with the known synthetic layout to understand how different byte distributions affect the measurements.

The pseudo-random section was identified as the high-entropy region. It was deterministic training data, not ciphertext.

### 13. Key Takeaway

Binary Entropy Mapping helps analysts identify where byte distributions change within a file.

It is useful for locating regions that may deserve additional static investigation, especially when an artifact contains mixed content.

However, entropy alone cannot establish whether a region is encrypted, compressed, packed, executable, or malicious.

**Entropy mapping is a triage technique that guides further investigation, not a standalone malware detection method.**

Lab 40 is a hands-on Digital Forensics and Incident Response (DFIR) exercise focused on identifying regions of differing byte distributions within a binary file using Shannon entropy.

The lab uses a synthetic binary fixture containing a structured header, repeated bytes, textual data, deterministic pseudo-random data, a repeating binary pattern, and a trailer.

A Python script calculates whole-file entropy and then divides the file into non-overlapping 256-byte windows. Each window receives an entropy measurement and a classification of low, moderate, or high. Consecutive high-entropy windows are combined into regions and mapped to their corresponding file offsets.

The objective is to understand how entropy mapping can help prioritize regions for further static analysis.

## Lab Objectives
### Primary Objective

Develop the ability to examine binary files statistically by calculating Shannon entropy across the complete artifact and mapping entropy variations to individual file offsets.

The exercise focuses on understanding byte distributions, identifying regions that differ from their surroundings, and interpreting statistical results without making unsupported security conclusions.

### Technical Objectives

#### 1. Understand Binary Entropy

- Explain Shannon entropy in the context of byte-level analysis.
- Understand the relationship between byte frequencies and entropy.
- Recognize the theoretical range of binary entropy from 0 to 8 bits per byte.
- Understand why repeated byte values produce low entropy.

#### 2. Generate and Examine Binary Data

- Create a reproducible synthetic binary fixture.
- Understand the purpose of different byte-distribution sections.
- Examine file signatures, printable strings, and raw hexadecimal content.
- Identify the distinction between structured and pseudo-random data.

#### 3. Preserve and Validate Evidence

- Preserve the generated fixture as an original evidence copy.
- Create a separate working copy.
- Calculate SHA-256 hashes.
- Verify file identity through direct comparison.
- Record file metadata and known section boundaries.

#### 4. Perform Entropy Calculations

- Calculate whole-file Shannon entropy.
- Divide binary data into non-overlapping windows.
- Calculate the entropy of each window independently.
- Understand how window size affects measurement granularity.
- Compare individual measurements with the whole-file result.

#### 5. Identify and Map Entropy Regions

- Apply defined classification thresholds.
- Categorize windows by entropy level.
- Associate measurements with starting and ending offsets.
- Combine consecutive high-entropy windows into continuous regions.
- Calculate region size and average entropy.
- Correlate identified regions with the known fixture layout.

#### 6. Develop Analytical Judgment

- Distinguish high entropy from confirmed encryption.
- Understand why compressed, encrypted, and pseudo-random data may exhibit similar statistical characteristics.
- Recognize the limitations of entropy thresholds.
- Avoid treating statistical anomalies as proof of malicious activity.
- Identify when additional file-format or structural analysis is required.

#### 7. Produce Investigation Evidence

- Generate per-window entropy measurements.
- Produce a readable entropy map.
- Document high-entropy regions.
- Record observations and interpretations.
- Maintain an investigation file inventory.
- Prepare a final evidence-based assessment.

### Expected Deliverables

The completed investigation should include:

- Synthetic fixture generator.
- Preserved original and working copy.
- SHA-256 hash comparison.
- File metadata.
- Known fixture layout reference.
- Whole-file entropy result.
- Window-based entropy CSV.
- Readable entropy map.
- High-entropy region summary.
- Analyst observations.
- Final triage report.

### Completion Criteria

The exercise is complete when the analyst can:

1. Explain how the entropy calculation works.
2. Reproduce the synthetic fixture.
3. Verify the integrity of the working copy.
4. Calculate entropy across the complete file.
5. Generate window-based entropy measurements.
6. Identify the high-entropy region using its offsets.
7. Compare the result with the known fixture structure.
8. Explain why high entropy does not prove encryption or maliciousness.

### Expected Learning Outcome

The analyst should be able to use entropy measurements as a supporting technique during binary triage, identify regions requiring additional examination, and communicate the limitations of statistical findings accurately.

## Lab Scenario
### Scenario

An analyst receives an unfamiliar binary artifact during a malware-analysis investigation. The file appears to contain multiple types of data, but its internal structure is not immediately obvious from its filename or initial inspection.

The analyst suspects that certain regions may have different byte distributions from the rest of the file. Rather than relying exclusively on printable strings or file signatures, the analyst decides to examine the artifact's statistical properties.

The initial task is to calculate the overall Shannon entropy of the file. However, because a single measurement combines all internal sections, the analyst proceeds to divide the artifact into fixed-size windows and calculate entropy separately for each range.

For this training exercise, the analyst creates a synthetic binary fixture containing structured metadata, repeated bytes, textual content, deterministic pseudo-random data, a repeating binary pattern, and a trailer.

### Investigation Requirements

The analyst must:

1. Examine the binary fixture and record its basic properties.
2. Preserve the original and verify a separate working copy.
3. Calculate the whole-file entropy.
4. Perform entropy calculations using fixed-size byte windows.
5. Classify each window using the selected exercise thresholds.
6. Identify consecutive high-entropy windows and calculate their combined boundaries.
7. Compare the resulting region with the known fixture layout.
8. Document the findings and explain the limitations of the analysis.

### Analytical Challenge

The primary challenge is determining what a high-entropy measurement actually establishes.

A region with a high entropy value may contain compressed data, encrypted data, pseudo-random data, or other content with a relatively uniform byte distribution.

The analyst must therefore avoid treating a high-entropy result as proof of encryption, packing, or malicious activity.

The investigation should distinguish the statistical observation from the interpretation and identify what additional evidence would be necessary in a real case.

### Expected Outcome

The investigation should produce an entropy map showing the byte-distribution characteristics of the synthetic binary file.

The analyst should be able to identify the high-entropy region by its exact starting offset, end-exclusive offset, size, and average entropy.

The final report should correlate the result with the known fixture layout and explain why the high-entropy region represents deterministic pseudo-random training data rather than confirmed ciphertext.

### Lab Constraints

The exercise uses a synthetic binary fixture generated locally with Python 3.12.3.

The pseudo-random section uses a fixed seed to make the fixture reproducible. It is not generated using a cryptographic random-number generator.

No malware, executable payload, or real encrypted configuration is used. No malware execution or network activity is performed.

## Lab Environment

| Component | Details |
|---|---|
| Operating system | Ubuntu 24.04.5 LTS on WSL |
| Python | 3.12.3 |
| Analysis type | Static binary entropy mapping |
| Artifact | `Lab40-EntropyFixture.bin` |
| Artifact format | Generic binary data |
| Artifact size | 7,680 bytes |
| Entropy algorithm | Shannon entropy |
| Window size | 256 bytes |
| Python dependencies | Standard library only |
| Malware execution | Not performed |
| Network activity | Not performed |

## Synthetic Fixture Design

The 7,680-byte fixture was generated using Python 3.12.3.

It contains six sections with deliberately different byte distributions.

| Section | Start offset | End-exclusive offset | Size |
|---|---:|---:|---:|
| Header | 0 | 256 | 256 bytes |
| Repeated data | 256 | 1280 | 1,024 bytes |
| Textual data | 1280 | 2304 | 1,024 bytes |
| Pseudo-random data | 2304 | 6400 | 4,096 bytes |
| Binary pattern | 6400 | 7424 | 1,024 bytes |
| Trailer | 7424 | 7680 | 256 bytes |

The pseudo-random section was generated using a fixed Python random seed (`4040`) to make the training fixture reproducible. It is deterministic training data, not cryptographic ciphertext.

## Analysis Method

### 1. File Identification and Preservation

The generated artifact was identified using `file`, inspected with `xxd` and `strings`, and preserved in `samples-original/`.

A separate working copy was created in `working-copy/`.

### 2. Hash Verification

The original and working copy produced the same SHA-256 hash:

```text
b4f54bdfd66054fdafffb144c6ef5e30c2e385c3ce586ac66550f53864db8cc4
```

The `cmp` command returned exit status `0`, confirming that the two files were identical during verification.

### 3. Whole-File Entropy

The initial calculation measured the entropy of the complete 7,680-byte file.

Observed whole-file entropy:

```text
6.7219 bits/byte
```

### 4. Window-Based Entropy Mapping

The file was divided into non-overlapping windows of 256 bytes.

Shannon entropy was calculated separately for each window.

The exercise used these classification thresholds:

| Classification | Threshold |
|---|---|
| LOW | Below 3.0 bits/byte |
| MODERATE | 3.0 to below 7.0 bits/byte |
| HIGH | 7.0 bits/byte or above |

These thresholds are lab-specific heuristics, not universal forensic standards.

## Actual Results

The entropy mapper processed 30 windows.

| Classification | Number of windows |
|---|---:|
| LOW | 10 |
| MODERATE | 4 |
| HIGH | 16 |
| **Total** | **30** |

The analysis identified one consecutive high-entropy region.

| Property | Observed result |
|---|---:|
| Start offset | 2304 |
| End-exclusive offset | 6400 |
| Size | 4,096 bytes |
| Number of windows | 16 |
| Average entropy | 7.1848 bits/byte |

This region corresponds exactly to the deterministic pseudo-random section defined in the fixture layout.

The other sections displayed the expected characteristics:

- Header: low entropy.
- Repeated data: zero entropy.
- Textual data: moderate entropy.
- Binary pattern: 1.0 bit/byte.
- Trailer: low entropy.

## Evidence and Analysis Outputs

| File | Purpose |
|---|---|
| `analysis/generate_fixture.py` | Generates the synthetic binary fixture |
| `analysis/entropy_mapper.py` | Calculates and maps entropy |
| `analysis/entropy-map.csv` | Per-window entropy measurements |
| `analysis/entropy-map.txt` | Readable text-based entropy map |
| `analysis/high-entropy-regions.txt` | Consolidated high-entropy region summary |
| `analysis/analyst-observations.txt` | Observations, interpretation, and limitations |
| `metadata/fixture-layout-reference.txt` | Known synthetic section boundaries |
| `metadata/file-metadata.txt` | Carrier file metadata |
| `evidence/carrier-hash-comparison.txt` | Original and working-copy hash comparison |
| `reports/triage-summary.txt` | Final analytical assessment |

## Key Findings

1. The synthetic carrier contains six sections with deliberately different byte distributions.
2. The complete file has an entropy of 6.7219 bits/byte.
3. Window-based analysis produced 30 measurements.
4. Sixteen windows were classified as high entropy.
5. The high-entropy region spans offsets 2304 through 6399.
6. Its end-exclusive offset is 6400, and its size is 4,096 bytes.
7. The identified region matches the known pseudo-random section.
8. The original and working-copy SHA-256 hashes match.

## Analytical Limitations

High entropy does not independently prove that a region is:

- Encrypted.
- Compressed.
- Packed.
- Executable.
- Malicious.

The high-entropy section in this exercise is deterministic pseudo-random training data. It is not ciphertext.

The selected thresholds and 256-byte window size are exercise-specific. Different window sizes or classification thresholds may produce different results.

The entropy map is a triage aid. Any suspicious region in a real investigation requires further examination using file signatures, structural parsing, metadata, and other relevant forensic evidence.

