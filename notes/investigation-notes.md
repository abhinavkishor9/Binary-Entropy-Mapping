# Lab 40 — Investigation Notes
## Binary Entropy Mapping

## 1. Investigation Overview

This investigation examined a synthetic binary fixture using Shannon entropy calculations and fixed-window mapping.

The objective was to measure the byte distribution across the complete artifact, identify regions with differing entropy characteristics, and correlate high-entropy regions with the known layout of the synthetic fixture.

**Investigation date:** 3 December 2026  
**Environment:** Ubuntu 24.04.5 LTS on WSL  
**Python version:** 3.12.3  
**Analysis type:** Static binary entropy mapping

### Investigation Scope

- Synthetic binary fixture generation.
- File identification and metadata collection.
- Original and working-copy preservation.
- SHA-256 integrity verification.
- Whole-file Shannon entropy calculation.
- Fixed-window entropy calculation.
- Entropy classification and region identification.
- Offset correlation with the known fixture layout.
- Evidence and findings documentation.

No malware execution or network communication was performed.

## 2. Evidence Identification

| Property | Observed value |
|---|---|
| Artifact | `Lab40-EntropyFixture.bin` |
| Intake location | `sample-intake/` |
| Preserved copy | `samples-original/` |
| Analysis copy | `working-copy/` |
| File identification | Generic binary data |
| File size | 7,680 bytes |
| Window size | 256 bytes |
| Number of windows | 30 |
| Generator | Python 3.12.3 |

The `file` utility identified the artifact as:

```text
sample-intake/Lab40-EntropyFixture.bin: data
```

The generic identification is consistent with the custom mixed-content training fixture. No standard executable or archive format was identified by this check.

## 3. Synthetic Fixture Construction

The fixture was generated using:

```text
analysis/generate_fixture.py
```

The Python generator created six sections with different byte distributions.

| Section | Start | End-exclusive | Size |
|---|---:|---:|---:|
| Header | 0 | 256 | 256 bytes |
| Repeated data | 256 | 1280 | 1,024 bytes |
| Textual data | 1280 | 2304 | 1,024 bytes |
| Pseudo-random data | 2304 | 6400 | 4,096 bytes |
| Binary pattern | 6400 | 7424 | 1,024 bytes |
| Trailer | 7424 | 7680 | 256 bytes |

### Fixture characteristics

**Header**

A 16-byte marker, `LAB40-ENTROPY-v1`, was padded with spaces to produce a 256-byte section.

**Repeated data**

The section contains 1,024 repetitions of the byte value `0x41`, representing the character `A`.

**Textual data**

The section contains repeated configuration-style text describing the synthetic training fixture.

**Pseudo-random data**

The section contains 4,096 bytes generated with Python's deterministic random generator using seed `4040`.

This section is reproducible pseudo-random training data, not cryptographic ciphertext.

**Binary pattern**

The section contains the repeating byte pair `0x00 0xFF`, repeated 512 times.

**Trailer**

The section contains the marker `LAB40-END-v1`, padded with the byte value `0x5A` to a total size of 256 bytes.

### Assessment

The known layout provides a reference for evaluating whether the entropy mapping correctly identifies the regions with different byte distributions.

## 4. File Identification and Metadata

The fixture was examined using `file`, `xxd`, `strings`, and `stat`.

### File identification

```text
data
```

### File size

```text
7680 bytes
```

### Filesystem metadata

| Property | Observed value |
|---|---|
| Size | 7,680 bytes |
| File type | Regular file |
| Permissions | `0644` |
| Owner | `abhinav` |
| Group | `abhinav` |
| Access time | 2026-12-03 02:18:54.186883748 +0000 |
| Modification time | 2026-12-03 02:18:48.356687083 +0000 |
| Change time | 2026-12-03 02:18:48.356687083 +0000 |
| Birth time | 2026-12-03 02:18:48.350899852 +0000 |

These values are filesystem timestamps reported by WSL. They describe the recorded file metadata and should not be treated as evidence of any other system's creation time.

## 5. Initial Static Inspection

The first 96 bytes were inspected using `xxd`.

The header marker was visible:

```text
LAB40-ENTROPY-v1
```

The remaining header bytes contained space padding.

The `strings` output revealed:

- The header marker.
- Repeated `A` characters.
- Configuration-style text.
- Printable fragments from the pseudo-random section.
- The trailer marker and its repeated padding.

### Interpretation

The initial inspection provided an indication of the fixture's mixed-content structure.

However, printable strings alone were not sufficient to characterize all binary sections. Entropy measurement was used to examine byte distributions across the entire file.

## 6. Evidence Preservation and Hash Verification

The generated carrier was copied into:

```text
samples-original/Lab40-EntropyFixture.bin
```

A working copy was created at:

```text
working-copy/Lab40-EntropyFixture.bin
```

### SHA-256

Both files produced:

```text
b4f54bdfd66054fdafffb144c6ef5e30c2e385c3ce586ac66550f53864db8cc4
```

The `cmp` command returned exit status `0`.

**Assessment:** The original and working copies were identical at the time of comparison.

Evidence was saved in:

```text
evidence/carrier-hash-comparison.txt
```

## 7. Whole-File Entropy Analysis

The initial entropy calculation examined the complete 7,680-byte fixture.

Observed result:

| Property | Value |
|---|---:|
| File size | 7,680 bytes |
| Whole-file entropy | 6.7219 bits/byte |

### Interpretation

The overall entropy value reflects the combined byte distribution of all six sections.

The file contains both low-entropy and high-entropy content. Therefore, a whole-file measurement does not describe the characteristics of each internal region independently.

This justified the use of fixed-window entropy mapping.

## 8. Window-Based Entropy Analysis

The complete fixture was divided into non-overlapping windows of 256 bytes.

The Python script calculated Shannon entropy independently for every window.

### Classification thresholds

| Classification | Threshold |
|---|---|
| LOW | Below 3.0 bits/byte |
| MODERATE | 3.0 to below 7.0 bits/byte |
| HIGH | 7.0 bits/byte or above |

These thresholds were selected for this training exercise. They are not universal forensic standards.

### Results

The analysis processed 30 windows.

| Classification | Window count |
|---|---:|
| LOW | 10 |
| MODERATE | 4 |
| HIGH | 16 |
| **Total** | **30** |

### Representative measurements

| Window offset | Entropy | Classification |
|---:|---:|---|
| 0 | 0.5795 | LOW |
| 256 | 0.0000 | LOW |
| 512 | 0.0000 | LOW |
| 1280 | 4.3923 | MODERATE |
| 1536 | 4.4329 | MODERATE |
| 1792 | 4.3795 | MODERATE |
| 2048 | 4.4035 | MODERATE |
| 2304 | 7.1657 | HIGH |
| 3328 | 7.2896 | HIGH |
| 4096 | 7.2396 | HIGH |
| 5888 | 7.1594 | HIGH |
| 6144 | 7.1754 | HIGH |
| 6400 | 1.0000 | LOW |
| 7168 | 1.0000 | LOW |
| 7424 | 0.4332 | LOW |

The reported measurements show the expected differences among repeated, textual, pseudo-random, and structured regions.

## 9. High-Entropy Region Identification

Consecutive windows classified as high entropy were combined into a single region.

The analysis identified one high-entropy region.

| Property | Result |
|---|---:|
| Region start offset | 2304 |
| End-exclusive offset | 6400 |
| Last byte offset | 6399 |
| Region size | 4,096 bytes |
| Window count | 16 |
| Average entropy | 7.1848 bits/byte |

### Region correlation

The known fixture layout records the pseudo-random section as:

```text
Start offset: 2304
End-exclusive offset: 6400
Size: 4096 bytes
```

The identified high-entropy region matches these boundaries exactly.

**Assessment:** The entropy mapping correctly identified the deterministic pseudo-random section of the synthetic fixture.

The region is not ciphertext. Its high entropy is explained by the pseudo-random byte distribution used to construct the training artifact.

## 10. Generated Analysis Outputs

### Analysis

| File | Purpose |
|---|---|
| `analysis/generate_fixture.py` | Generates the synthetic binary fixture |
| `analysis/entropy_mapper.py` | Calculates and maps entropy |
| `analysis/entropy-map.csv` | Individual window measurements |
| `analysis/entropy-map.txt` | Readable entropy map with visual bars |
| `analysis/high-entropy-regions.txt` | Consolidated high-entropy region summary |
| `analysis/analyst-observations.txt` | Analyst observations, interpretation, and limitations |

### Metadata

| File | Purpose |
|---|---|
| `metadata/file-metadata.txt` | Filesystem metadata |
| `metadata/fixture-layout-reference.txt` | Known synthetic section boundaries |

### Evidence

| File | Purpose |
|---|---|
| `evidence/carrier-hash-comparison.txt` | Original and working-copy hash comparison |
| `evidence/file-inventory.txt` | Generated investigation file inventory |

### Reporting

| File | Purpose |
|---|---|
| `reports/triage-summary.txt` | Final analytical assessment |

## 11. Evidence-Based Assessment

| Question | Assessment |
|---|---|
| Was the fixture identified as binary data? | Yes |
| Was the file size 7,680 bytes? | Yes |
| Did original and working-copy hashes match? | Yes |
| Was whole-file entropy calculated? | Yes |
| Were all 30 windows processed? | Yes |
| Was a high-entropy region identified? | Yes |
| Did the high-entropy region match the known pseudo-random section? | Yes |
| Was the region confirmed as ciphertext? | No |
| Was malware identified? | No |
| Was malicious behavior established? | No |
| Was malware executed? | No |
| Was network activity performed? | No |

## 12. Analytical Limitations

The investigation used a synthetic binary fixture with a known internal layout.

The pseudo-random section was generated using Python's deterministic `random.Random(4040).randbytes()` method. It is training data, not cryptographic ciphertext.

High entropy alone cannot establish:

- Encryption.
- Compression.
- Packing.
- Executable content.
- Malware presence.
- Malicious intent.

The chosen 256-byte window size influences the granularity of the map. Different window sizes may produce different local measurements and region boundaries.

The low, moderate, and high classifications are exercise-specific heuristics. They should not be treated as universal indicators.

A real investigation would require additional analysis of file signatures, structural boundaries, executable sections, embedded objects, and other supporting evidence.

## 13. Conclusion

Lab 40 successfully demonstrated whole-file and window-based Shannon entropy analysis on a synthetic binary fixture.

The complete file produced an entropy measurement of 6.7219 bits/byte. Window-based analysis produced 30 measurements, including 10 low-, 4 moderate-, and 16 high-entropy windows.

The identified high-entropy region extended from offset 2304 to end-exclusive offset 6400, covering 4,096 bytes. Its average entropy was 7.1848 bits/byte.

The region matched the known deterministic pseudo-random section of the fixture.

The exercise demonstrates how entropy mapping can help locate regions that deserve further static examination. It does not independently establish encryption, packing, or malicious activity.
