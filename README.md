# Binary Entropy Mapping
## Overview

Lab 40 is a hands-on Digital Forensics and Incident Response (DFIR) exercise focused on identifying regions of differing byte distributions within a binary file using Shannon entropy.

The lab uses a synthetic binary fixture containing a structured header, repeated bytes, textual data, deterministic pseudo-random data, a repeating binary pattern, and a trailer.

A Python script calculates whole-file entropy and then divides the file into non-overlapping 256-byte windows. Each window receives an entropy measurement and a classification of low, moderate, or high. Consecutive high-entropy windows are combined into regions and mapped to their corresponding file offsets.

The objective is to understand how entropy mapping can help prioritize regions for further static analysis.

## Objectives

- Understand Shannon entropy and its application to binary files.
- Generate and examine a synthetic mixed-content binary fixture.
- Preserve the original and verify a working copy.
- Calculate whole-file entropy.
- Calculate entropy across fixed-size byte windows.
- Map entropy values to file offsets.
- Identify and summarize high-entropy regions.
- Correlate entropy results with the known synthetic fixture layout.
- Document findings without treating high entropy as proof of encryption or maliciousness.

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

## Conclusion

Lab 40 demonstrated how Shannon entropy can be applied to binary files at both whole-file and fixed-window levels.

The analysis successfully identified a high-entropy region and correlated its exact offsets with the known pseudo-random section of the synthetic fixture.

The exercise reinforces an important malware-analysis principle: entropy helps identify regions that deserve further attention, but it does not independently establish encryption, packing, or malicious activity.

## Skills Demonstrated

- Binary file triage
- Shannon entropy calculation
- Byte-frequency analysis
- Fixed-window analysis
- Offset-based region mapping
- Python-based forensic scripting
- SHA-256 integrity verification
- Hexadecimal inspection
- Static string analysis
- Evidence documentation
- Analytical limitations and cautious interpretation

## Safety and Scope

This exercise uses a synthetic binary training fixture.

No malware was executed, no payload was launched, and no network activity was performed.
