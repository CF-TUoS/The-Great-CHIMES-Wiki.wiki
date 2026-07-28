## Overview

This is a very condensed summary of the main stages of designing an analogue IC.<br>
The main actions described here are taken from a [Synopsys glossary post](https://www.synopsys.com/glossary/what-is-analog-design.html).

## Key Steps

Step | Action | Description
-- | -- | --
1 | High-Level Specification | Define the requirements for the entire system
2 | Top-Level Design | Break the system down into macro blocks e.g. filters, amplifiers with their own set of requirements
3 | Device-Level Design | Design each macro block using individual components e.g. transistors, resistors
4 | Design Verification | Simulate top-level design with real components and ensure it meets the high-level specification. This includes modeling manufacturing and operational variability to ensure reliable operation.
5 | Physical Layout | Assemble the pre-defined layouts of each macro block on the chosen process node and optimize for low area if possible.
6 | Physical Verification | Check that the layout meets the restrictions set by the chosen process node.
7 | Equivalent Circuit Extraction | Extract equivalent circuit from the physical layout, which includes parasitics etc. from the layout.
8 | LVS Checking | Re-simulate the extracted equivalent circuit and ensure it still meets the high-level specification.
9 | Manufacture | Generate production files for manufacture.

Below is a typical design flowchart taken from a [Cadence community post](https://community.cadence.com/cadence_blogs_8/b/cic/posts/from-concept-to-reality-understanding-the-cadence-analog-ic-design-flow).

<img width="434" height="614" alt="image" src="https://github.com/user-attachments/assets/069a0ceb-f777-49ae-b7a6-1de7f2186cc9" />
